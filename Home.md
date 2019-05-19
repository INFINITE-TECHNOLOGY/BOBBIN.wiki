# Infinite Technology ∞ Bobbin

## Purpose

This blueprint defines the solution to process input logging data and store it in a structured way by the means of 
implementing an Slf4j-compatible logging library written in Groovy language.

## In short

Bobbin creates multiple isolated log files using a simple configuration with Groovy Scripts to compute file names and other dynamic parameter during run-time.

Some of the File segregation criteria include:
- Thread Name
- Thread Group Name
- Class Name
- Log level
- MDC values
- Date
- Any other run-time parameters and their combinations

Bobbin is high-performance logger optimized to be used in heavy load multi-threaded environments (with hundreds of persistent threads).

It's CPU, GC and RAM footprint has been tuned to work as a primary logger within Spring stack, including Web context and JPA.

## Introduction

### Foreword

Possibly due to a certain lack of theoretical provision, Logging has always been an zone of turbulence in the Java world.
This caused a diversity of logging libraries to appear over the time, such as:
- Log4j
- Java Util Logging
- Commons Logging
- Logback
- Log4j2

Aiming to address the limitations of others, each one of them unfortunately has been bringing its own shortcomings.

While from the code standardization perspective things got improved with the adaptation of Slf4j as a logging 
abstraction layer, there are still unresolved issues in the existing logging frameworks.

As an Open Source Community, we are taking an initiative to come up with a new revolutionary approach to create a 
lightweight yet functionally saturated Logger using up-to-date technology such as scripting.

### The Problems

> Existing logging solutions provide only partial support for scripting in configuration.

We end up doing declarative programming in logger configuration (XML, JSON, YAML, programmatic configuration) rather 
than configuring logger dynamically interpret configuration values during run-time using imperative scripting.

Let's consider the example of Logback filter configuration to log only INFO messages:
```xml
<filter class="ch.qos.logback.classic.filter.LevelFilter">
  <level>INFO</level>
  <onMatch>ACCEPT</onMatch>
  <onMismatch>DENY</onMismatch>
</filter>
```

This is a typical example of declarative XML programming.

Note: Logback supports Groovy Script filter - but it is applicable only on specific appender, not on Logger.

And there is no support for Groovy message text formatting (encoder pattern).

> Complicated and verbose configuration

Let's take examples of Logback and Log4j2:

It is impossible to configure log level on the appender level.

- Appenders are defined separately from Loggers and Loggers reference the appender using "AppenderRef".
- Only Loggers accept Level and Class Name configuration

Let's say we would like to exclude Debug of class Foo from a specific log file, without affecting other log files and classes.

In Logback this is solved using Groovy Script Filter on Appender, but when we have many appenders - configuration size grows quickly.

> Log files per Log Level

We could not find how to store each log level in individual file with efficient configuration.

Existing possibilities require duplication of appenders per log level.

> Class name filtering on Root logger

Only log level is configurable on Root logger, however there is no possibility for centralized control which classes are enabled to be logged.

> There is a disconnect between how the log data is produced by the application and how it is being consumed by the Logger

As a historical practice, loggers (and their configuration) are Class-centric, rather than file-centric.

However the human perception is more logical towards expectation around end file contents, rather than bothering about specific classes.

In practice this misconception causes functional limitations for existing loggers such as:
- Complicated configuration of file naming, log separation and archiving
- Irrational logger configuration

For example:
- Logback supports maximum 1 "discriminator" in "SiftingAppender"
- SiftingAppender has limitations in support of archiving and rolling policies
- Complicated configuration of "RoutingAppender" in Log4j2

### The Solution

> Full support for scripting in logger run-time configuration files

Bobbin is using the configuration as a placeholder for Groovy scripts that define the run-time operation of the logger.

Here is how the above "filter" example would have looked like when logger is configured to interpret imperative run-time scripts:
```json
{
  "levels": "['info'].contains(level)"
}
```

Each and every aspect of the logger is configurable using Groovy Script:
- Log levels
- Class Names
- Message Formats
- File Names

> Easy and concise configuration

Bobbin does not need Encoders, Patterns, Filters, Discriminators and many other excessive stuff.

It is configured by a very small number of primary conceptual entities:
1) Levels
2) Class Names
3) Destinations
4) Message format

There are also very few supplementary parameters:

1) File name
2) Supplementary message formats (such as message with throwable)

Very easy to remember isn't it? But so much freedom to manipulate.

> Log files per Log Level

Just put "${level}" into the file name mask parameter of Bobbin configuration.

> By it's nature, Bobbin Logger is thread-safe.

Bobbin does not have any synchronized statements or methods. It also does not use any Thread Locals.

It fully relies on JWM method operand stack thread isolation and therefore can be used both in Instance and Static contexts allowing maximum unhampered performance.

## Key Features

### Integration

Bobbin fully supports Slf4j integration mechanism and can be used in any project with Slf4j - just by adding Bobbin 
dependency during compilation.

> **NOTE:** for Spring Boot `logback` dependency has to be explicitly excluded.

Furthermore, Bobbin can be used both in Java and Groovy projects as it is available as Maven dependency.

### Configuration

#### Events

In Object-oriented terms, existing logging frameworks consider log messages as events belonging to the same hierarchy:
- Trace
- Debug extends Trace
- Info extends Debug
- Warning extends Info
- Error extends Warning

This happens due to *comparable* nature of conventional Log Levels: e.g. Trace < Debug < Info < Warning < Error.

This is a traditional paradigm which is so old that people just take it is as something granted and immutable.

We change this paradigm.

> Bobbin considers log messages as separate *independent events* with different types (as per their level).

With Bobbin it is possible to configure enabled logger levels in a granular way without filter, using array:

```json
{
  "levels": "['info'].contains(level)"
}
```

#### Classes

A conventional thinking: a logger is assigned to one and only one class name or package name.

The Bobbin thinking: a logger can have multiple classes and package names attached to it.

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

## Usage

### Import dependency

> ❗ Bobbin can be used both in Java code as well as in Groovy code. However Groovy (2.5.4+) dependency must be present in the build for the Bobbin to function.

Bobbin is publicly available via JCenter repository:

<a href='https://bintray.com/infinite-technology/m2/bobbin?source=watch' alt='Get automatic notifications about new "bobbin" versions'><img src='https://www.bintray.com/docs/images/bintray_badge_color.png'></a>

[ ![Download](https://api.bintray.com/packages/infinite-technology/m2/bobbin/images/download.svg) ](https://bintray.com/infinite-technology/m2/bobbin/_latestVersion)

> ❗ Spring Boot comes with non-transient Logback dependency - which is will cause conflicts in Slf4j binding when Bobbin is used. Therefore you need to explicitly exclude Logback from the build to use Bobbin with Spring Boot.

#### Maven

If not yet present, add JCenter repository:

```xml
<repositories>
    <repository>
        <id>jcenter</id>
        <url>http://jcenter.bintray.com</url>
    </repository>
</repositories>
```

If not yet present, add Groovy dependency to pom.xml:

```xml
<dependency>
    <groupId>org.codehaus.groovy</groupId>
    <artifactId>groovy-all</artifactId>
    <version>2.5.4</version>
    <type>pom</type>
</dependency>
```

Add Bobbin dependency to pom.xml:

```xml
<dependency>
  <groupId>io.infinite</groupId>
  <artifactId>bobbin</artifactId>
  <version>2.0.4</version>
  <type>pom</type>
</dependency>
```

If using with Spring Boot - you need to exclude Logback dependency explicitly in your pom.xml - please refer to Maven documentation on how to do this.

#### Gradle

If not yet present, add JCenter repository to build.gradle:

```groovy
repositories {
    jcenter()
}
```

If not yet present, add Groovy dependency to build.gradle:

```groovy
compile "org.codehaus.groovy:groovy-all:2.5.4"
```

Add Bobbin dependency to build.gradle:

```groovy
compile 'io.infinite:bobbin:2.0.4'
```

If using with Spring Boot, exclude Logback:

```groovy
configurations {
    providedRuntime
    compile.exclude(group: 'ch.qos.logback')
}
```

### Groovy

Use [Slf4j](http://docs.groovy-lang.org/latest/html/documentation/#xform-Slf4j) Groovy annotation:

```groovy
@groovy.util.logging.Slf4j
class Greeter {
    void greet() {
        log.debug 'Called greeter'
        println 'Hello, world!'
    }
}
```

### Slf4j

Use explicit Slf4j logger factory:

```groovy
import org.slf4j.LoggerFactory
import org.slf4j.Logger

class Greeter {
    private static final Logger log = LoggerFactory.getLogger(Greeter)
    void greet() {
        if (log.isDebugEnabled()) {
            log.debug 'Called greeter'
        }
        println 'Hello, world!'
    }
}
```

### Standalone

```groovy
import io.infinite.bobbin.Bobbin
import io.infinite.bobbin.BobbinFactory

class Bar {

    Bobbin bobbin = new BobbinFactory().getLogger(Bar.getCanonicalName())

    void foo() {
        bobbin.debug("Hello world")
    }

}
```

### Configuration

Bobbin is configured using only 1 file: Bobbin.json

> IMPORTANT: Bobbin configuration is conceptually different from other Logging Frameworks.
Please do not try to interpret Bobbin configuration within the legacy context. Let's start with a fresh thinking.

Bobbin configuration is very intuitive and directly reflects on Bobbin run-time operation.

#### Bobbin.json

This is one and only configuration file needed for Bobbin.

Bobbin.json should be located either in application working directory or in resources directory.

Bobbin.json is de-serialized using Jackson Databind into BobbinConfiguration class.

#### Example config:

```json
{
  "levels": "['debug', 'info', 'warn', 'error'].contains(level)",
  "destinations": [
    {
      "name": "io.infinite.bobbin.destinations.FileDestination",
      "properties": {
        "fileName": "\"./LOGS/PLUGINS/INPUT/${className}/${level}/${className}_${level}.log\""
      },
      "classes": "className.contains('conf.plugins.input')"
    },
    {
      "name": "io.infinite.bobbin.destinations.FileDestination",
      "properties": {
        "fileName": "\"./LOGS/PLUGINS/OUTPUT/${className}/${level}/${threadName}_${level}_${date}.log\""
      },
      "classes": "className.contains('conf.plugins.output')"
    },
    {
      "name": "io.infinite.bobbin.destinations.FileDestination",
      "properties": {
        "fileName": "\"./LOGS/THREADS/${threadGroupName}/${threadName}/${level}/${threadName}_${level}_${date}.log\""
      },
      "classes": "className.contains('io.infinite.')"
    },
    {
      "name": "io.infinite.bobbin.destinations.FileDestination",
      "properties": {
        "fileName": "\"./LOGS/ALL/WARNINGS_AND_ERRORS_${date}.log\""
      },
      "levels": "['warn', 'error'].contains(level)"
    },
    {
      "name": "io.infinite.bobbin.destinations.ConsoleDestination",
      "levels": "['warn', 'error'].contains(level)"
    }
  ]
}
```

#### Config explained

[Expand image](https://i-t.io/Bobbin/documentation/images/Config.png)

![](https://i-t.io/Bobbin/documentation/images/Config.png)

#### All configuration parameters

A complete list of configuration parameters is same for Root and Destination configuration and includes:

- levels - default value `"all"`
- classes - default value `"all"`
- dateFormat - default value `"yyyy-MM-dd"`
- dateTimeFormat - default value `"yyyy-MM-dd HH:mm:ss:SSS"`
- format - format of Slf4j log(message) - default value `"dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message + '\\n'"`
- formatThrowable - format of Slf4j log(message, throwable) - default value `"dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message + '|' + new io.infinite.supplies.ast.exceptions.ExceptionUtils().stacktrace(throwable) + '\\n'"`
- formatArg - format of Slf4j log(message, arg) - default value `"dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message + '|' + arg.toString() + '\\n'"`
- formatArgs - format of Slf4j log(message, args...) - default value `"dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message + '|' + args.toString() + '\\n'"`
- formatArg1Arg2 - format of Slf4j log(message, arg1, arg2) - default value `"dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message + '|' + arg1.toString() + ';' + arg2.toString() + '\\n'"`

Destination can override any of Root parameters.