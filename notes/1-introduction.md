# Logging and Monitoring

Logging and Monitoring solve 4 distinct problems

| Type                     | PWATTS                           | Features                                   |
| ------------------------ | -------------------------------- | ------------------------------------------ |
| Developer  Debugging     | *What is my code doing*          | Local<br>Noisy<br>Contextual<br>Disposable |
| Operational  Diagnostics | *Why did prod break last night?* | Structured<br>Searchable<br>Durable        |
| Business Observability   | *What happened during this run?* | Needs request IDs<br>spans, timelines      |
| System  Performance      | *Latency, failures, usage*       | Needs request IDs,<br>spans, timelines     |
## Tools

| Name                  | Strength                                                                       | Weakness                                                | Notes                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `logging`<br>(stdlib) | Extremely flexible<br>Universal support                                        | Verbose config<br>Easy to misuse<br>Zero opinion<br>    | "I want total control"<br>Used often in libraries and<br>long-lived services                                              |
| `loguru`              | Great dev exp<br>No boilerplate<br>Rich context<br>Exceptions, rotation, sinks | Opinionated<br>Less common <br>User decides what to log | "I want logging right now without thinking too much"<br><br>Great for solo projects, MVPs, Internal tools, Data pipelines |


Traditional logs (whether `logging` or `loguru`) assume a few things:
- Write-heavy, append-only loads
- Read-later, not read-often
- Often shipped elsewhere for visualisation

That’s why they default to:
- stdout / stderr
- rotating files
- line-based text or (if set up) JSON

It is possible to *simultaneously* send human-readable logs to (1) the console, (2) JSON  files that may be analysed with `jq` or `pandas`

But if you want timelines, causality, and flows — logs alone aren’t the right abstraction
## Logfire

- not just "logging"
- supports **tracing**, **structured logs** and **metrics**
- Python native ergonomics 
- prioritises **event-based traces** over **line-based logs**
	- help investigating an operation end-to-end

> Logs are *events* that live inside *spans* which can form *trees*


