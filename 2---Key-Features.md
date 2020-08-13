- [Key Features](#key-features)
  * [Integration](#integration)
  * [Configuration](#configuration)
    + [Events](#events)
    + [Classes](#classes)
    + [Scripting](#scripting)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Key Features

### Integration

`Bobbin` fully supports `Slf4j` integration mechanism and can be used in any project with `Slf4j` - just by adding `Bobbin` 
dependency into the build.

`Bobbin` can be used in same environments as any other `Sfl4j` logger (such as `logback`, `log4j2`).

### Configuration

#### Events

In Object-oriented terms, existing logging frameworks consider log messages as events belonging to the same hierarchy:
- Trace
- Debug extends Trace
- Info extends Debug
- Warning extends Info
- Error extends Warning

This happens due to *comparable* nature of conventional Log Levels: e.g. `Trace` < `Debug` < `Info` < `Warning` < `Error`.

This is a traditional paradigm which is so old that it is just taken as granted.

**We change this paradigm.**

> `Bobbin` considers log messages as independent events with different types (as per their level).

With `Bobbin` it is possible to enable logging levels in a granular way without filter, using array:

```yaml
levels: [warn, error, info]
```

#### Classes

A conventional thinking: a logger is assigned to one and only one class name or package name.

**The Bobbin thinking**: a logger can have multiple classes and package names attached to it.

```yaml
packages: [io.infinite, com.google]
```

#### Scripting

`Bobbin` supports Java and Groovy syntax in its configuration:
- File names
- Message formats
- Optional filter expression

Here is an example of message format configuration:

```yaml
format: dateTime + delimiter + MDC.get("instanceUUID") + delimiter + level + delimiter + threadName + delimiter + className + delimiter + message
```