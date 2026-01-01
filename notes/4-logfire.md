Pydantic's `logfire` provides these automatically
- Nested spans
- Timing for each span
- propagates context
- Logs _attached_ to the active span
- A **UI** showing:
    - a waterfall timeline
    - logs inside spans
    - errors highlighted
    - attributes indexed

```python
import logfire
from loguru import logger

logfire.configure()

def handle_request(user_id: str):
    with logfire.span("handle_request", user_id=user_id):
        logger.info("Request received")

        with logfire.span("load_user"):
            user = load_user(user_id)

        with logfire.span("call_llm", model="gpt-4"):
            response = call_llm(user)

        logger.info("Request completed")
        return response

```

The Logfire SDKs (Python, TypeScript, Rust) are **open-source** and built on top of OpenTelemetry. That means:

- They emit **OTel spans, logs, and metrics**
- You can configure **where that telemetry goes**
- You are _not_ forced to send it to Logfire’s hosted service unless you choose to [PyPI](https://pypi.org/project/logfire/?utm_source=chatgpt.com)
    
So in that sense, the SDK **by default tries to send to Logfire**, but you can disable that and point it at another OTel backend (like Jaeger, Tempo, an OTEL Collector, etc.).

```python
import os
import logfire

# point at your OTel receiver (Jaeger/Collector, etc.)
os.environ['OTEL_EXPORTER_OTLP_ENDPOINT'] = 'http://localhost:4318'

# disable sending to Logfire
logfire.configure(send_to_logfire=False)
```

Now everything you log with `logfire.*` and `logfire.span(...)` will go to **your OTel backend only**

With the customised `logfire` we get
- a sane `TracerProvider`
- batching
- context propagation
- log ↔ span correlation
- defaults that _actually make sense_

You can:
- add your own exporters
- inject your own processors
- use instrumentation libraries
- run Jaeger / Tempo
- never touch the `logfire` UI


