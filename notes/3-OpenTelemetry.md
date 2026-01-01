
> **Logs are events**  
> **Spans are operations**  
> **Traces are stories**

## Introduction

- Standard open **observability framework**
- Supports **traces + spans**, **metrics**, and **logs**
- Compatible with many *backends* that store span/trace data and give you a UI
- Has Python support
- Works with structured JSON logs
- Can export to many stores (s.a. Jaeger)
- logs can include trace/span IDs to correlate structured logs with trace data


OTel defines **three kinds of telemetry**:

| Signal      | Purpose                               | Example            |
| ----------- | ------------------------------------- | ------------------ |
| **Traces**  | What happened during _this_ operation | request → db → llm |
| **Metrics** | How often / how slow / how many       | latency, QPS       |
| **Logs**    | Discrete events                       | warnings, errors   |

Most people start with **traces**, because that’s where spans live.

## Usage

```python
from loguru import logger
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor, ConsoleSpanExporter

trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)

span_processor = BatchSpanProcessor(ConsoleSpanExporter())       
trace.get_tracer_provider().add_span_processor(span_processor)

def handle_request(user_id: str):
    with tracer.start_as_current_span("handle_request") as span:
        span.set_attribute("user_id", user_id)
        logger.info("Request received")

        with tracer.start_as_current_span("load_user"):
            user = load_user(user_id)

        with tracer.start_as_current_span("call_llm") as span:
            span.set_attribute("model", "gpt-4")
            response = call_llm(user)

        logger.info("Request completed")
        return response
```

### What you get

- Real spans
- Parent/child relationships
- Durations
- Attributes
- Exportable data
    
### What you **don’t** get by default

- No UI unless you add one    
- Logs are _not_ automatically attached to spans
- No batteries included

## Instrumentation Libraries

Again, 

> **Logs are events**  
> **Spans are operations**  
> **Traces are stories**
>
>**Instrumentation libraries tell the story automatically**
>**Observability becomes opt-out instead of opt-in.**

Automatically create spans **around useful operations** without you writing them, such as 
- HTTP requests
- Database queries
- Async tasks
- Background jobs
- Framework hooks (FastAPI, Flask, etc.)

and OTel emits:
- span name
- duration
- attributes (query type, db name, host)
- error info

### FastAPI Instrumentation

- first, install with `pip install opentelemetry-instrumentation-fastapi`
- then,

```python
from fastapi import FastAPI
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

app = FastAPI()
FastAPIInstrumentor.instrument_app(app)
```

Now every request gets:

- a root span
- route name
- HTTP status
- latency
- child spans from downstream libs

You don’t write a single `with span()`

## Difference vs Logfire

To match Logfire behavior, you need to inject trace IDs into logs.

Example:

```python
from opentelemetry.trace import get_current_span  
def log_with_trace(msg):     
	span = get_current_span()     
	ctx = span.get_span_context()     
	logger.bind(
		trace_id=hex(ctx.trace_id),         
		span_id=hex(ctx.span_id),     
		).info(msg)`
```

Now logs and spans can be joined later.
Logfire does this **for you**.

Logfire is **product-first**
OpenTelemetry is **infrastructure-first**

> Logfire is essentially OpenTelemetry + opinions + UX + hosting


## Setup for a Project

Let's set up and instrument a FastAPI app with:
- automatic request spans
- automatic outbound HTTP spans
- custom spans for business logic
- logs correlated with traces
- spans exported somewhere visible (console first, UI-ready later)

First, dependencies

```bash
pip install \
  fastapi uvicorn \
  loguru \
  opentelemetry-api \
  opentelemetry-sdk \
  opentelemetry-instrumentation-fastapi \
  opentelemetry-instrumentation-requests \
  opentelemetry-exporter-otlp
```

Create a file `otel.py`

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import (
    BatchSpanProcessor,
    ConsoleSpanExporter,
)
from opentelemetry.sdk.resources import Resource

def setup_otel():
    resource = Resource.create({
        "service.name": "fastapi-demo",
        "service.version": "0.1.0",
    })

    provider = TracerProvider(resource=resource)
    trace.set_tracer_provider(provider)

    # Export spans to console (for now)
    span_processor = BatchSpanProcessor(ConsoleSpanExporter())
    provider.add_span_processor(span_processor)
```

Create a file `logging.py`
This setup will have logs “know” which span they belong to

```python
from loguru import logger
from opentelemetry.trace import get_current_span
import sys

def setup_logging():
    logger.remove()

    def enrich(record):
        span = get_current_span()
        ctx = span.get_span_context()

        record["extra"]["trace_id"] = (
            hex(ctx.trace_id) if ctx.trace_id else None
        )
        record["extra"]["span_id"] = (
            hex(ctx.span_id) if ctx.span_id else None
        )
        return record

    logger.add(
        sys.stdout,
        level="INFO",
        format=(
            "{time} | {level} | "
            "trace={extra[trace_id]} span={extra[span_id]} | "
            "{message}"
        ),
        filter=enrich,
    )
```

In `main.py`, with this setup
- every request has a root span
- every `requests.*` call creates a child span
- context flows automatically

```python
from fastapi import FastAPI
import requests
import time

from opentelemetry import trace
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor

from loguru import logger

from otel import setup_otel
from logging_config import setup_logging

# ---- setup ----
setup_otel()
setup_logging()

app = FastAPI()

FastAPIInstrumentor.instrument_app(app)
RequestsInstrumentor().instrument()

tracer = trace.get_tracer(__name__)

# ---- usage ----
@app.get("/users/{user_id}")
def get_user(user_id: int):
    logger.info("Request started")

    with tracer.start_as_current_span("load_user") as span:
        span.set_attribute("user.id", user_id)
        time.sleep(0.1)  # pretend DB call
        user = {"id": user_id, "name": "Alice"}

    with tracer.start_as_current_span("call_external_api"):
        r = requests.get("https://httpbin.org/delay/1")
        logger.info("External API status {}", r.status_code)

    with tracer.start_as_current_span("business_logic"):
        time.sleep(0.05)

    logger.info("Request finished")
    return user
```

## Switch to Jaeger

### Run Jaeger with Docker

This gives us
- UI → http://localhost:16686
- OTLP gRPC → `localhost:4317`
- OTLP HTTP → `localhost:4318`

```bash
docker run -d --name jaeger \
  -e COLLECTOR_OTLP_ENABLED=true \
  -p 16686:16686 \
  -p 4317:4317 \
  -p 4318:4318 \
  jaegertracing/all-in-one:1.55
```

### Replace Exporter

```python
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import (
    OTLPSpanExporter,
)

def setup_otel():
    resource = Resource.create({
        "service.name": "fastapi-demo",
        "service.version": "0.1.0",
    })

    provider = TracerProvider(resource=resource)
    trace.set_tracer_provider(provider)

    # Export spans to Jaeger via OTLP
    exporter = OTLPSpanExporter(
        endpoint="http://localhost:4317",
        insecure=True,
    )

    span_processor = BatchSpanProcessor(exporter)
    provider.add_span_processor(span_processor)
```


## Summary

> **Instrumentation libraries give you the skeleton** 
> **Custom spans add meaning**  
> **Logs are commentary inside spans**

