- [Configuration](#configuration)
  * [Bobbin.json](#bobbinjson)
  * [Example config](#example-config)
  * [All configuration parameters](#all-configuration-parameters)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

### Configuration

`Bobbin` is configured using only 1 file: `Bobbin.json`

> ❗ Bobbin configuration is conceptually different from other Logging Frameworks.
Please do not try to interpret `Bobbin` configuration within the legacy context. Let's start with a fresh thinking.

`Bobbin` configuration is very intuitive and directly reflects on `Bobbin` run-time operation.

#### Bobbin.json

This is the one and only configuration file needed for `Bobbin`.

`Bobbin.json` should be located either in `application working directory` or in `resources directory`.

> The presence of `Bobbin.json` in the `working directory` of the application makes **precedence**.

`Bobbin.json` is de-serialized using `Jackson Databind` into [BobbinConfiguration](https://github.com/INFINITE-TECHNOLOGY/BOBBIN/blob/master/src/main/groovy/io/infinite/bobbin/config/BobbinConfig.groovy) class.

#### Example config

```json
{
  "levels": "['debug', 'info', 'warn', 'error'].contains(level)", (1)
  "destinations": [
    {
      "name": "io.infinite.bobbin.destinations.FileDestination", (2)
      "properties": {
        "fileName": "\"./LOGS/PLUGINS/INPUT/${className}/${level}/${className}_${level}.log\"" (3)
      },
      "classes": "className.contains('conf.plugins.input')" (4)
    },
    {
      "name": "io.infinite.bobbin.destinations.FileDestination",
      "properties": {
        "fileName": "\"./LOGS/PLUGINS/OUTPUT/${className}/${level}/${threadName}_${level}_${date}.log\"" (5)
      },
      "classes": "className.contains('conf.plugins.output')" (5)
    },
    {
      "name": "io.infinite.bobbin.destinations.FileDestination",
      "properties": {
        "fileName": "\"./LOGS/THREADS/${threadGroupName}/${threadName}/${level}/${threadName}_${level}_${date}.log\"" (6)
      },
      "classes": "className.contains('io.infinite.')"
    },
    {
      "name": "io.infinite.bobbin.destinations.FileDestination",
      "properties": {
        "fileName": "\"./LOGS/ALL/WARNINGS_AND_ERRORS_${date}.log\"" (7)
      },
      "levels": "['warn', 'error'].contains(level)"
    },
    {
      "name": "io.infinite.bobbin.destinations.ConsoleDestination",
      "levels": "['warn', 'error'].contains(level)" (8)
    }
  ]
}
```

1. `Root` configuration of `logging level`
2. `io.infinite.bobbin.destinations.FileDestination.groovy` OR `io.infinite.bobbin.destinations.ConsoleDestination.groovy`
3. File name mask, recalculated for each line (message)
4. Narrows down the `Root` `classes` configuration from default (`all`/`true`) to `conf.plugins.input` package.
5. Classes with package name `conf.plugins.output` are having dedicated log file
6. All `Groovy` script configurations support the following fields:
    - `threadName`, `threadGroupName`
    - `className`, `level`
    - `date`, `dateTime`
    - `MDC` fields
7. All `warnings` and `errors` are stored in 1 file
8. Narrows down the `Root` `logging level` configuration from default (`all`/`true`) to `warn` and `error` only.

#### All configuration parameters

A complete list of configuration parameters is same for `Root` and `Destination` configuration and includes:

- **`levels`** - `boolean` `Groovy` expression - default value `all` (`true`)
- **`classes`** - `boolean` `Groovy` expression - default value `all` (`true`)
- **`dateFormat`** - `String` parameter - default value `yyyy-MM-dd`
- **`dateTimeFormat`** - `String` parameter - default value `yyyy-MM-dd HH:mm:ss:SSS`
- **`format`** - `String` `Groovy` expression - format of `Slf4j` `log(message)` - default value `"dateTime + '|' + level + '|' + threadName + '|' + className + '|' + message + '\\n'"`
- **`formatThrowable`** - `String` `Groovy` expression - format of `Slf4j` `log(message, throwable)`
- **`formatArg`** - `String` `Groovy` expression - format of `Slf4j` `log(message, arg)`
- **`formatArgs`** - `String` `Groovy` expression - format of `Slf4j` `log(message, args...)`
- **`formatArg1Arg2`** - `String` `Groovy` expression - format of `Slf4j` `log(message, arg1, arg2)`

`Destinations` can override any of `Root` parameters.