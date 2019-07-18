# Infinite Technology ∞ Bobbin

## Purpose

Bobbin is Slf4j-compatible logging library written in Groovy and supported both in Groovy and Java projects.

## In short

Bobbin creates multiple isolated log files using a simple JSON configuration supporting Groovy Scripts to compute file names and other dynamic parameters during run-time.

Some of the File name segregation criteria include:
- Thread Name
- Thread Group Name
- Class Name
- Log level
- MDC values
- Date
- Any other run-time parameters and their combinations

Bobbin leverages the concept of Logback/Log4j2 sifting appenders while providing much more easier configuration using native Groovy/Java scripting expressions.

Bobbin is high-performance logger optimized to be used in heavy load multi-threaded environments (with hundreds of persistent threads - especially those with persistent threads like batch and messaging applications).

It's CPU, GC and RAM footprint has been tuned to work as a primary logger within Spring stack, including Web context and JPA.

## Usage

### Import dependency

> ❗ Bobbin can be used both in Java code as well as in Groovy code. However Groovy (2.5.4+) dependency must be present in the build for the Bobbin to function.

Bobbin is publicly available via JCenter repository:

<a href='https://bintray.com/infinite-technology/m2/bobbin?source=watch' alt='Get automatic notifications about new "bobbin" versions'><img src='https://www.bintray.com/docs/images/bintray_badge_color.png'></a>

[ ![Download](https://api.bintray.com/packages/infinite-technology/m2/bobbin/images/download.svg) ](https://bintray.com/infinite-technology/m2/bobbin/_latestVersion)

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
</dependency>
```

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

### Using with Spring Boot

> ❗ Spring Boot comes with non-transient Logback dependency - which is will cause conflicts in Slf4j binding when Bobbin is used. Therefore you need to explicitly exclude Logback from the build to use Bobbin with Spring Boot.

For example, in `build.gradle`:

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