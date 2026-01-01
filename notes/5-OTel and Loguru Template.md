The hello world example of Observability

- a minimal but correct OTel setup
- Loguru + OTel wired together
- spans you write manually
- JSON logs you can analyze later

You should be able to:

- write `logger.info(...)` as usual
- wrap meaningful operations in spans
- automatically get:
    - trace IDs
    - span IDs
    - durations
- swap exporters later without touching business logic

## Dependencies

```bash
pip install \
  loguru \
  opentelemetry-api \
  opentelemetry-sdk \
  opentelemetry-exporter-otlp \
  opentelemetry-instrumentation
```

## Project Structure

```bash
app/
├── observability.py
├── logging_config.py
├── main.py
└── logs/
```

## Configure Logging

```python
# ----- logging_config.py ----- 
from loguru import logger
import sys

def setup_logging():
    logger.remove()

    # Console (human)
    logger.add(
        sys.stderr,
        level="INFO",
        format=(
            "{time:YYYY-MM-DD HH:mm:ss} | "
            "{level} | "
            "{message} | "
            "trace_id={extra[trace_id]} span_id={extra[span_id]}"
        ),
    )

    # File (JSON, machine)
    logger.add(
        "logs/app.jsonl",
        serialize=True,
        rotation="10 MB",
        retention="7 days",
        compression="zip",
        enqueue=True,
        level="DEBUG",
    )
```

Notice: we _expect_ `trace_id` and `span_id` to exist.   We’ll inject them next.

## Tracing Setup

```python
# ----- observability.py -----
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import (
    BatchSpanProcessor,
    ConsoleSpanExporter,
)
from opentelemetry.trace import get_current_span

def setup_tracing():
    provider = TracerProvider()
    trace.set_tracer_provider(provider)

    processor = BatchSpanProcessor(ConsoleSpanExporter())
    provider.add_span_processor(processor)

    return trace.get_tracer(__name__)


def inject_trace_context(logger):
    """
    Attach trace_id / span_id to every log record.
    """
    def patch(record):
        span = get_current_span()
        ctx = span.get_span_context()

        if ctx.is_valid:
            record["extra"]["trace_id"] = format(ctx.trace_id, "032x")
            record["extra"]["span_id"] = format(ctx.span_id, "016x")
        else:
            record["extra"]["trace_id"] = None
            record["extra"]["span_id"] = None

    logger.configure(patcher=patch)
```

This `patcher` is the **key glue**:

- it runs on _every log_
- it pulls trace context from OTel
- it makes logs span-aware

## Example Application Code

```python
from loguru import logger
from observability import setup_tracing, inject_trace_context
from logging_config import setup_logging

import time

def load_data():
    time.sleep(0.2)
    logger.info("Data loaded")
    return [1, 2, 3]

def train_model(data):
    time.sleep(0.4)
    logger.info("Model trained", extra={"rows": len(data)})

def main():
    setup_logging()
    tracer = setup_tracing()
    inject_trace_context(logger)

    with tracer.start_as_current_span("pipeline"):

        with tracer.start_as_current_span("load_data"):
            data = load_data()

        with tracer.start_as_current_span("train_model"):
            train_model(data)

        logger.info("Pipeline completed")

if __name__ == "__main__":
    main()
```

## Sample Output

Console output from logger

```bash
2025-12-31 10:12:01 | INFO | Data loaded | trace_id=4f8c... span_id=91ab...
2025-12-31 10:12:02 | INFO | Model trained | trace_id=4f8c... span_id=ab42...
2025-12-31 10:12:02 | INFO | Pipeline completed | trace_id=4f8c... span_id=12ff...
```

Span output (from ConsoleSpanExporter)

```json
{
  "name": "train_model",
  "context": {
    "trace_id": "0x4f8c...",
    "span_id": "0xab42..."
  },
  "parent_id": "0x91ab...",
  "start_time": "...",
  "end_time": "...",
  "attributes": {}
}
```

