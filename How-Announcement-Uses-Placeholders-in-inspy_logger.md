
# Initialization Announcement and Placeholder System

## Overview

The InSPy-Logger project includes a sophisticated logging system that allows for detailed initialization announcements using a flexible placeholder system. This system helps in creating informative and customizable log messages that are dynamically populated based on the logger's context and configuration.

## Logger Initialization

When a logger is initialized, it can log an announcement message that describes its configuration. This is particularly useful for debugging and tracking the state of loggers in complex applications.

### Creating a Logger with an Announcement

Here’s an example of how to create a logger with an initialization announcement:

```python
from inspy_logger import InspyLogger, Loggable

# Create a root logger
ROOT_LOGGER = InspyLogger('Interactive', console_level='debug')

class MyClass(Loggable):
    def __init__(self):
        super().__init__(ROOT_LOGGER)

    def some_method(self):
        log = self.create_logger(init_announcement_template='Initialized logger for {name} at level {console_level} and logging to a file at level {file_level}')
        log.debug('Logger online')

# Instantiate the class and call the method
my_class = MyClass()
my_class.some_method()
```

## Placeholders

Placeholders are used within the announcement template to insert specific details about the logger. These placeholders are dynamically replaced with actual values during the logger’s initialization.

### Built-in Placeholders

The following built-in placeholders are available:

- **{name}**: The name of the logger.
- **{console_level}**: The logging level for the console.
- **{file_level}**: The logging level for the file.

### Example

In the provided example, the `some_method` in `MyClass` creates a logger with the following announcement template:

```
Initialized logger for {name} at level {console_level} and logging to a file at level {file_level}
```

When `some_method` is called, this template is populated with the appropriate values:

- `{name}` is replaced with `Interactive.MyClass:some_method`
- `{console_level}` is replaced with `DEBUG`
- `{file_level}` is replaced with `DEBUG`

Resulting in the following announcement message:

```
Initialized logger for Interactive.MyClass:some_method at level DEBUG and logging to a file at level DEBUG
```

### Logging Output

The logging output will include the initialization announcements and any subsequent log messages. For example:

```
[06/17/24 17:07:48] DEBUG    [Interactive] Initialized Interactive.                                                        __init__.py:235
[06/17/24 17:07:48] DEBUG    [Interactive.MyClass] Initialized Interactive.MyClass.                                        __init__.py:235
[06/17/24 17:07:48] DEBUG    [Interactive.MyClass:some_method] Initialized logger for Interactive.MyClass:some_method at   __init__.py:235
                             level DEBUG and logging to a file at level DEBUG
[06/17/24 17:07:48] DEBUG    [Interactive.MyClass:some_method] Logger online                                                     iPython:9
```

## Summary

The initialization announcement and placeholder system in InSPy-Logger provide a powerful way to track and manage logger configurations. By using built-in placeholders, you can create detailed and dynamic log messages that enhance the visibility and traceability of your logging setup.
