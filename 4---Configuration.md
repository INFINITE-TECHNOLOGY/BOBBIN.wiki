- [Configuration](#configuration)
  * [Bobbin.yml](#bobbinyml)
  * [Example config](#example-config)
  * [Destinations](#destinations)
    + [Common settings](#common-settings)
    + [ConsoleDestinationConfig](#consoledestinationconfig)
    + [FileDestinationConfig](#filedestinationconfig)
  * [Zero conf](#zero-conf)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

### Configuration

`Bobbin` is configured using only one file: `Bobbin.yml`

> ❗ Bobbin configuration is conceptually different from other Logging Frameworks.
Please do not try to interpret `Bobbin` configuration within the traditional context. Let's start with a fresh thinking.

`Bobbin` configuration is very intuitive and directly reflects on `Bobbin` run-time operation.

#### Bobbin.yml

`Bobbin.yml` should be located in `application working directory`.

`Bobbin.yml` is de-serialized using `Jackson Databind` into [BobbinConfiguration](https://github.com/INFINITE-TECHNOLOGY/BOBBIN/blob/master/src/main/groovy/io/infinite/bobbin/config/BobbinConfig.groovy) class.

As can be seen, it comes with default values:

```groovy
    String filter = "none"
    String dateFormat = "yyyy-MM-dd"
    String dateTimeFormat = "yyyy-MM-dd HH:mm:ss:SSS"
    String delimiter = "|"
    String lineBreak = System.lineSeparator()
    String format = "dateTime + delimiter + level + delimiter + threadName + delimiter + className + delimiter + message"
    String formatMessage = "%format%"
    String formatThrowable = "%format% + delimiter + exceptionUtils.stacktrace(throwable)"
    String formatArg = "%format% + delimiter + arg.toString()"
    String formatArgs = "%format% + delimiter + args.toString()"
    String formatArg1Arg2 = "%format% + delimiter + arg1.toString() + delimiter + arg2.toString()"
```

Therefore each one of these parameters can be redefined in `Bobbin.yml`.

Let's take an example when we want just to change the `line-break` to be always `CRLF`.
The default value is `System.lineSeparator()` which is platform-dependent.

To redefine it we need to specify new value in `Bobbin.yml`:

```yaml
lineBreak: "\r\n"
```

If you have only above line in `Bobbin.yml`, other parameters will keep their default values.

#### Example config

```yaml
destinations:
  - name: io.infinite.bobbin.config.ConsoleDestinationConfig
    levels: [warn, error, info]
  - name: io.infinite.bobbin.config.FileDestinationConfig
    packages: [io.infinite]
    fileName: ("./LOGS/INFINITE/${className}/${level}/${className}_${level}_${date}.log")
  - name: io.infinite.bobbin.config.FileDestinationConfig
    fileName: ("./LOGS/PACKAGES/${className}/${level}/${className}_${level}_${date}.log")
    format: dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message
```

#### Destinations

`Destination` configuration represents serialized instance of a class extending [io.infinite.bobbin.config.AbstractDestinationConfig](https://github.com/INFINITE-TECHNOLOGY/BOBBIN/blob/master/src/main/groovy/io/infinite/bobbin/config/AbstractDestinationConfig.groovy).

At the moment `Bobbin` supports 2 `Destinations` out of the box:
- [ConsoleDestinationConfig](#ConsoleDestinationConfig)
- [FileDestinationConfig](#FileDestinationConfig)

Custom `Destinations` can be added by `Bobbin` users by extending [io.infinite.bobbin.config.AbstractDestinationConfig](https://github.com/INFINITE-TECHNOLOGY/BOBBIN/blob/master/src/main/groovy/io/infinite/bobbin/config/AbstractDestinationConfig.groovy) class.

`Destination` configuration class is specified using **name** field, i.e.:
```yaml
destinations:
  - name: my.own.DestinationImplementationConfig
...
```

##### Common settings

All destinations share a set of standard parameters, configurable by user.
- **`levels`** - `String` list of enabled logging level names. Empty list means *all enabled*; Use `[none]` to disable all.
- **`packages`** - `String` list of enabled package names. Empty list means *all enabled*; Use `[none]` to disable all. Packages with their names starting with values from this list are enabled.
- **`classes`** - `String` list of enabled class names. Empty list means *all enabled*; Use `[none]` to disable all.
- **`filter`** - `Boolean` `Groovy` expression. Optional filter - `True` means the message is filtered-out (excluded) from log.
- **`dateFormat`** - `String` parameter - default value `yyyy-MM-dd`
- **`dateTimeFormat`** - `String` parameter - default value `yyyy-MM-dd HH:mm:ss:SSS`
- **`format`** - `String` `Groovy` expression - format of `Slf4j` `log(message)` - default value `dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message + '\n'`
- **`formatThrowable`** - `String` `Groovy` expression - format of `Slf4j` `log(message, throwable)`
- **`formatArg`** - `String` `Groovy` expression - format of `Slf4j` `log(message, arg)`
- **`formatArgs`** - `String` `Groovy` expression - format of `Slf4j` `log(message, args...)`
- **`formatArg1Arg2`** - `String` `Groovy` expression - format of `Slf4j` `log(message, arg1, arg2)`

##### ConsoleDestinationConfig

This destination sends output to console - STD OUT. (STD ERR is not used at the moment).

It does not have any additional configuration.

##### FileDestinationConfig

This destination sends output to files.

It has additional setting: `fileName`.

`fileName` is a file name mask in a form of a `Groovy` expression, recalculated for each log message (each line).

It allows to efficiently split the log files using minimal configuration using built-in substitutes:

- `level`
- `className`
- `date`
- `dateTime`
- `thread`
- `threadGroup`
- `MDC` variables

#### Zero conf

That being said, `Bobbin` allows you to get up and running quickly by providing a default configuration, suitable for many scenarios:

- `info`, `warn`, `error` are output to Console
- `error` is additionally output to `./error.log`

So ultimately you don't even need to configure anything to use `Bobbin`.