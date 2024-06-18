
# How `Announcement` Uses Placeholders in `inspy_logger`

## Overview
The `Announcement` class in the `inspy_logger` package leverages placeholders to create dynamic and customizable logging messages. This page explains how the `Announcement` class uses the `PlaceHolderString` and `PlaceHolderCollection` classes to manage and replace placeholders in announcement templates.

## Announcement Class

### Purpose
The `Announcement` class handles the creation and logging of announcements using placeholders and templates. It integrates with the `InspyLogger` to log messages at various levels, allowing for dynamic content substitution via placeholders.

### Attributes

- **DEFAULT_INITIALIZATION_ANNOUNCEMENT**: A default announcement template (`'Initialized {name}.'`).
- **owner**: The owner of the announcement, an instance of `InspyLogger`.
- **template**: The template string containing placeholders.
- **replacement_map**: An instance of `ReplacementMap` to manage replacements.
- **placeholders**: A collection of placeholders generated from the template.
- **announced**: Boolean indicating whether the announcement has been made.
- **announcement_text**: The final announcement text after placeholders have been replaced.
- **announcement_level**: The logging level for the announcement.

### Methods

- **`__init__`**
  Initializes an `Announcement` instance with the specified owner, template, replacements, and logging level.

- **`announce`**
  Logs the announcement using the owner's logging method, replacing placeholders in the template with their corresponding values.

- **`replace_placeholders`**
  Replaces placeholders in the template with values from the `replacement_map`.

- **`__str__`**
  Returns the filled string after replacing placeholders.

### Example Usage
```python
from inspy_logger.common import InspyLogger
from inspy_logger.models.announcement import Announcement, ReplacementMap

logger = InspyLogger(name='MyLogger')
replacements = ReplacementMap(name='MyLogger')
announcement = Announcement(owner=logger, template='Initialized {name}.', replacements=replacements)
announcement.announce()
```

## Using Placeholders in Announcement

### Initialization

When an `Announcement` instance is initialized, it sets up the following:
- **Owner**: The `InspyLogger` instance that will handle the logging.
- **Template**: The template string containing placeholders.
- **ReplacementMap**: An instance of `ReplacementMap` to manage the replacements for placeholders.
- **Placeholders**: A `PlaceHolderCollection` generated from the template and owner.

### Replacing Placeholders

The `replace_placeholders` method is responsible for substituting placeholders in the template with their corresponding values. This is done using the `PlaceHolderCollection` and `ReplacementMap`.

1. **Generate Placeholder Collection**:
   - The template string is parsed to identify all placeholders.
   - A `PlaceHolderCollection` is created, containing `PlaceHolderString` instances for each identified placeholder.

2. **Apply Replacements**:
   - The `replacement_map` provides the values for the placeholders.
   - Each placeholder in the `PlaceHolderCollection` is replaced with its corresponding value from the `replacement_map`.

### Announcing

The `announce` method performs the following steps:

1. **Replace Placeholders**:
   - Calls the `replace_placeholders` method to generate the final announcement text by substituting placeholders with their values.

2. **Log Announcement**:
   - Uses the `InspyLogger` instance (owner) to log the announcement at the specified logging level.
   - Marks the announcement as made by setting the `announced` attribute to `True`.

### Example: Creating and Announcing with Placeholders

Below is an example demonstrating the creation and use of an `Announcement` with placeholders:

```python
from inspy_logger.common import InspyLogger
from inspy_logger.models.announcement import Announcement, ReplacementMap

# Initialize the logger
logger = InspyLogger(name='MyLogger')

# Define replacements for placeholders
replacements = ReplacementMap(name='MyLogger', console_level='DEBUG')

# Create the announcement with a template containing placeholders
announcement = Announcement(
    owner=logger,
    template='Initialized {name} with console level {console_level}.',
    replacements=replacements
)

# Announce the message
announcement.announce()
```

In this example:
- The `InspyLogger` instance is created with the name `MyLogger`.
- A `ReplacementMap` is created with values for the placeholders `name` and `console_level`.
- An `Announcement` is created with a template containing placeholders.
- The `announce` method logs the message, replacing the placeholders with their corresponding values from the `ReplacementMap`.

## Logger Integration

### Initialization Announcement

The `Logger` class in `inspy_logger` integrates with the `Announcement` class to make an initialization announcement. This is done by passing an `Announcement` instance or template to the `Logger` during its initialization.

### Example: Logger Initialization with Announcement

```python
from inspy_logger.models.announcement import Announcement
from inspy_logger.common import InspyLogger
from inspy_logger import Logger

# Initialize the logger with an announcement template
logger = Logger(
    name='MyLogger',
    init_announcement_template='Logger {name} initialized at {time_started}.',
    announce_on_init=True
)

# The logger will automatically announce its initialization
```

In this example:
- A `Logger` instance is created with an `init_announcement_template`.
- The `announce_on_init` flag is set to `True`, triggering the announcement during initialization.
- The `Announcement` class uses the placeholders `{name}` and `{time_started}` to generate the final announcement text.

## Conclusion

The `Announcement` class in the `inspy_logger` package utilizes placeholders to create flexible and dynamic logging messages. By leveraging the `PlaceHolderString` and `PlaceHolderCollection` classes, it ensures that placeholders in templates are correctly identified, managed, and replaced with appropriate values, allowing for customizable and informative log entries.

For more detailed information, refer to the source code documentation and examples provided within the `inspy_logger` package.
