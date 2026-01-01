
Loguru is a Python library that provides simpler, more intuitive logging compared to Python’s built-in `logging` module. 

Out of the box, Loguru logs to `stderr` with a reasonable default format. This means you can start logging immediately without any setup. Each message is *automatically formatted* with useful information like the *timestamp*, *log level*, and the *location* of the log call. The default formatter writes colour-coded levels when logging to a terminal.

Loguru uses a **single logger instance**. 
- You don’t need to create multiple loggers, unlike the `logging` module
## Log Levels

- There are **seven** log levels in loguru. 
- Each is associated with a numerical value, and a constant name
- default is `DEBUG`

| Log Level       | Description                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------- |
| `TRACE` (5)     | record fine-grained information about <br>the program’s execution path for diagnostic purposes |
| `DEBUG` (10)    | record messages for debugging purposes                                                         |
| `INFO` (20)     | record informational messages that describe <br>the normal operation of the program            |
| `SUCCESS` (25)  | used to indicate the success of an operation                                                   |
| `WARNING` (30)  | indicate an unusual event that may require further investigation                               |
| `ERROR` (40)    | record error conditions that affected a specific operation                                     |
| `CRITICAL` (50) | record error conditions that prevent a core function from working                              |

If you use the default logger, `TRACE` doesn’t appear in the output is because the `TRACE` level is below Loguru’s default minimum level of `DEBUG`.
## Usage

```python
import sys
from loguru import logger
logger.remove()                          # reset default handler
logger.add(                              # initialize new handler
	sys.stderr, 
	level="TRACE",                        
	format="{message}"
)   
```

In the code above, 
- `sys.stderr` is used as a **sink** or output destination for logs
- we use the `logger.add()` method to add a new **handler**. 
	- we pass it `sys.stderr` and 
	- set its **default level** to `TRACE` using the `level` argument
- The `format` string supports several [placeholders](https://loguru.readthedocs.io/en/stable/api/logger.html#record) 
	- `{time}`: timestamp
	- `{level}`: log level
	- `{message}`: the actual log message
	- `{name}`: module name
	- `{line}`: line number
	- `{extra}`: contextual data
- Loguru also supports **color markup** in your format strings. 
	- use tags like `<red>`, `<green>`, `<blue>`, and they’ll automatically be converted into terminal colours

```python
logger.trace("A trace message.") 
logger.debug("A debug message.") 
logger.info("An info message.") 
logger.success("A success message.") 
logger.warning("A warning message.") 
logger.error("An error message.") 
logger.critical("A critical message.")
```

these produce output that looks like 

```bash
2022-08-10 11:58:33.224 | DEBUG | __main__:<module>:12 - A debug message. 
2022-08-10 11:58:33.224 | INFO | __main__:<module>:13 - An info message. 
2022-08-10 11:58:33.225 | SUCCESS | __main__:<module>:14 - A success message. 
2022-08-10 11:58:33.226 | WARNING | __main__:<module>:15 - A warning message. 
2022-08-10 11:58:33.226 | ERROR | __main__:<module>:16 - An error message. 
2022-08-10 11:58:33.227 | CRITICAL | __main__:<module>:17 - A critical message.`
```

Custom log levels may also be defined using `logger.level`

```python
import sys 
from loguru import logger  
logger.level("FATAL", no=60, color="<red>", icon="!!!") 
logger.log("FATAL", "A user updated some information.")
```

## Contextual Data

- relevant information that may be useful for filtering, correlating, or tracing information in the logs
- contained within the `{extra}` placeholder of the format string

```python
logger.add(
	# ...
	format="{time:MMMM D, YYYY > HH:mm:ss} | {level} | {message} | {extra}"
	# ...
)
```

- For one-off contextual information, pass a keyword argument to `logger.*` calls
- For context that **persists across multiple entries** use `bind()` or `contextualize()` 

### Bind

`bind` requires the creation of a *child logger* with bindings as keyword arguments. Every log message from a `user_logger` can automatically include `user_id` in its extra fields, which helps trace all actions performed by a user. However, this context is permanent - which may not be ideal.

### Contextualize

`contextualize` uses a *context manager pattern* to provide a clean way to add temporary context that *automatically gets cleaned up* once you’re done with that operation.

This is very useful when handling [web requests](https://realpython.com/python-requests/) or [database](https://realpython.com/tutorials/databases/) transactions where you want to group all logs related to a single operation.

```python
# ---- basic usage -----
logger.info("User logged in", user_id=123)

# ----- bind to child -----
browsing_logger = logger.bind(seller_id="101", product_id="201")
browsing_logger.info("Product page opened ...")
browsing_logger.info("Product updated ...")

# ----- contextualize -----
with logger.contextualize(request_id="abc789"):
    logger.info("Processing request")
    logger.info("Request completed")

logger.info("Request is processed, this will not show extra context")
```

### Bind vs Contextualize

- `.bind()` creates a *new logger instance* with **permanent** context, 
- `.contextualize()` *modifies* the *global logger’s context temporarily* and then **restores it** to its previous state.

When working with larger applications, you often need both permanent identifiers—like user IDs—and temporary ones, such as request or transaction IDs. By combining `.bind()` and `.contextualize()`, you can build a complete picture of what’s happening

## Logging to Files

- in development, logging to the console may suffice
- in production, you’ll typically want to write logs to files
- by writing `logger.add("app.log")` and providing a path to a file as the **sink**
  you direct messages to be written to this file
- you'll need to make selections for policies like **rotation** and **retention**

```python
logger.add("app.log")
```

With this setup,  in addition to logging to the console, a new file called `app.log` will also be created if it doesn’t exist, or be appended to if it does.

However, this file can grow indefinitely as your application runs. 
We need a mechanism to automatically create new log files based on size or time conditions and prevent any single file from becoming too large.
### Log Rotation & Retention

- **Rotation** determines when to start a new log file
	- based on **file size** so when the current log file reaches the limit, it is renamed to include the timestamp and a new one is created to continue writing logs
	  The latest logs are always in `app.log`
	- based on **time** where a new file is created at that time every day and the existing one is renamed
	- based on **intervals** like `"12 hours"` or `"3 days"` where a new file is created after the set duration

```python
logger.add("app.log", rotation="64 KB")
```

- **Retention** controls how long to keep old log files before deleting them
	-  **Count-based**: Keeps only the `N` **most recent** files. For example, `retention=3` keeps only the three newest log files and deletes older ones.
	- **Time-based**: Removes files older than the specified duration. For example, `retention="1 week"` automatically **deletes any log files older than** one week.

```python
logger.add("app.log", rotation="64 KB", retention="2 weeks")
```

## Logging Errors

Just knowing an error occurred from log messages isn’t enough. You need to understand exactly what happened and why. Loguru provides powerful error-handling features that give you detailed *error information*, complete with *variable values* and *execution context* for thorough **traceability**

### using `@logger.catch` decorator

Useful when you want to ensure that any errors in your application are automatically logged as they occur.

```python
@logger.catch
def divide(a, b):
	return a/b
	
divide(10, 0)	
```

will give you

```bash
2025-02-03 13:48:38.008 | ERROR    | __main__:<module>:7 - An error has been caught in function '<module>', process 'MainProcess' (9562), thread 'MainThread' (127338692705152):
Traceback (most recent call last):

> File "/home/user/catch_and_log_errors.py", line 7, in <module>
    divide(10, 0)
    └ <function divide at 0x73d058a1cd60>

  File "/home/user/catch_and_log_errors.py", line 5, in divide
    return a / b
           │   └ 0
           └ 10

ZeroDivisionError: division by zero
```

This includes 
- the timestamp of the error,
- [process](https://realpython.com/python-subprocess/) and [thread](https://realpython.com/intro-to-python-threading/) information, 
- a [traceback](https://realpython.com/python-traceback/) showing exactly where the error happened
- variable values
- the actual error message and type

### Custom catching

Useful when you want to 
- customize the error message, 
- set specific log levels, 
- handle certain types of errors differently

We pass additional parameters to `@logger.catch`

```python
from loguru import logger

@logger.catch(message="Database connection failed", level="ERROR")
def connect_to_db(host, port):
    if port < 1000:
        raise ValueError("Invalid port number")
    # Simulated database connection
    return 1 / 0  # Simulate error

connect_to_db("localhost", 123)
```

### Contextualised catching

To understand not just where an error occurred, but also the *state of your application* when it happened.

To achieve this, you can combine error handling with `@logger.catch` and contextual information with the help of the `.contextualize()` context manager

```python
import sys
from loguru import logger

logger.remove()
logger.add(
    sys.stderr,
    format="{time} | {level} | {message} | {extra}",
    level="TRACE"
)

@logger.catch
def perform_action(user, action):
	"""
	"""
    with logger.contextualize(user=user, action=action):
        logger.trace("Starting action")
        logger.info("Performing action")
        if action not in ["login", "logout"]:
            logger.trace("Invalid action detected")
            raise ValueError("Invalid action")
        logger.success("Action completed")

perform_action("alice", "delete")
```

When you call `perform_action("alice", "delete")`, the function fails because `"delete"` isn’t an allowed action. However, because of the tracing and context, you get a complete log of what happened:

- **Who** tried to perform the action: `alice`
- **What** they tried to do: `delete`
- **Each step** that executed before the failure
- **The exact point** where the validation failed

## Structured Logging 

To organise your log data in a consistent, *machine-readable* format while keeping it human-readable. Loguru provides two main approaches to structured logging:

### Serializing log output as JSON

- add  `serialize=True`  to the `logger.add()` method
- any contextual data will be included in the `extra` field of the JSON output
- `app.json` will be created or appended to

```python
logger.remove()
logger.add(
    "app.json",
    serialize=True,
    format="{time} | {level} | {message} | {extra}"
)
```


### Custom JSON format

Loguru allows you to create **custom serialization functions**, which simplify the default JSON structure. You can *precisely control which fields appear* in your logs. This leads to more readable output, optimized storage usage, and better integration with external analysis tools.

We **patch** the `logger` with the `add_serialization()` function using [`.patch()`](https://loguru.readthedocs.io/en/stable/_modules/loguru/_logger.html#Logger.patch), which ensures every future log record is processed by this function.

```python
import json
from loguru import logger

def simple_serializer(record):
    subset = {
        "time": record["time"].timestamp(),
        "level": record["level"].name,
        "message": record["message"],
        "context": record["extra"]  # Include any bound context
    }
    return json.dumps(subset)

def add_serialization(record):
    record["extra"]["json_output"] = simple_serializer(record)

logger.remove()
logger = logger.patch(add_serialization)
logger.add("custom.json", format="{extra[json_output]}")
logger.bind(user="john").info("User logged in")
logger.bind(order_id=12345).info("Order processed")
```

### Using `.patch()`

Using `.patch()` instead of the `serialize` parameter has several advantages:

1. It gives you *more control* over how records are processed.
2. It lets you *modify records* in place before they reach any handlers.
3. It allows for *more complex transformations* beyond basic serialization.
4. It works *consistently* across multiple handlers.

This makes `.patch()` a handy way to customize log serialization in production applications where you need fine-grained control over your log output format


## Customising Loguru

Loguru simplifies the customization of a logger's formatting and output by only using its `add()` method, which takes the following parameters:

- `sink: str`: specifies a *destination* for each message (default is `sys.stderr`)
- `level: str`: specifies the *minimum log level* for the logger
- `format: str`: useful for defining a *custom format string* with placeholders
- `filter`: used to *determine whether* a record should be *logged or not*
- `colorize=True`: enables terminal colorisation
- `serialize=True`: causes the log to be presented in JSON format
- `backtrace`: determines whether the *exception trace* should extend beyond the point where the error is captured, making it easier to debug.
- `diagnose`: determines whether the *variable values* should be displayed *in the exception trace*. You should set it to `False` in the production environment to avoid leaking sensitive information.
- `enqueue`: enabling this option *places the log records in a queue* to avoid conflicts when multiple processes are logging to the same destination.
- `catch`: if an unexpected error happens when logging to the specified `sink`, you can catch that error by setting this option to `True`. The error will be printed to the standard error.

## Setup and Usage

```python
# ---- logging_config.py -----
from loguru import logger
import sys

def setup_logging():
    logger.remove()  # remove default handler

    # 1️⃣ Console logs (human-readable)
    logger.add(
        sys.stderr,
        level="INFO",
        format=(
            "<green>{time:YYYY-MM-DD HH:mm:ss}</green> | "
            "<level>{level}</level> | "
            "<cyan>{name}</cyan>:<cyan>{function}</cyan>:<cyan>{line}</cyan> - "
            "{message}"
        ),
        colorize=True,
    )

    # 2️⃣ File logs (JSON, structured)
    logger.add(
        "logs/app.jsonl",
        level="DEBUG",
        serialize=True,                # 👈 JSON logs
        rotation="10 MB",              # rotate file
        retention="7 days",            # keep 7 days
        compression="zip",             # compress old logs
        enqueue=True,                  # async-safe
    )

# ----- main.py -----
from loguru import logger
from logging_config import setup_logging
setup_logging()
logger.warning("This is dangerous!")
``` 

