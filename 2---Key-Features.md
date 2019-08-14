- [Key Features](#key-features)
  * [Integration](#integration)
  * [Configuration](#configuration)
    + [Events](#events)
    + [Classes](#classes)
    + [Scripting](#scripting)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Key Features

### Integration

Bobbin fully supports `Slf4j` integration mechanism and can be used in any project with `Slf4j` - just by adding Bobbin 
dependency during compilation.

> **NOTE:** for Spring Boot `logback` dependency has to be explicitly excluded in your build file.

Furthermore, Bobbin can be used both in Java and Groovy projects as it is available as Maven dependency.

### Configuration

#### Events

In Object-oriented terms, existing logging frameworks consider log messages as events belonging to the same hierarchy:
- Trace
- Debug extends Trace
- Info extends Debug
- Warning extends Info
- Error extends Warning

This happens due to *comparable* nature of conventional Log Levels: e.g. `Trace` < `Debug` < `Info` < `Warning` < `Error`.

This is a traditional paradigm which is so old that people just take it is as something granted and immutable.

**We change this paradigm.**

> Bobbin considers log messages as separate `independent events` with different types (as per their level).

With Bobbin it is possible to configure enabled logger levels in a granular way without filter, using array:

```json
{
  "levels": "['info'].contains(level)"
}
```

#### Classes

A conventional thinking: a logger is assigned to one and only one class name or package name.

**The Bobbin thinking**: a logger can have multiple classes and package names attached to it.

```json
{
  "classes": "className.contains('io.infinite.') || className.endsWith('.HttpSender')"
}
```

#### Scripting

All parameters of Bobbin configuration are interpreted as Groovy scripts:
- Log Levels
- Class Names
- File Names
- Message format

Here is an example of message format configuration:

```json
{
  "format": "\"${dateTime}|${level}|${threadName}|${className}|${message}\""
}
```