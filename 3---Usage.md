- [Usage](#usage)
  * [Import dependency](#import-dependency)
    + [Add Maven dependency](#add-maven-dependency)
    + [Add Gradle dependency](#add-gradle-dependency)
  * [Using with Spring Boot](#using-with-spring-boot)
  * [Using with Groovy](#using-with-groovy)
  * [Using with Java and Slf4j](#using-with-java-and-slf4j)
  * [Standalone usage](#standalone-usage)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Usage

### Import dependency

> ❗ `Bobbin` can be used both in `Java` code as well as in `Groovy` code. However `Groovy` (2.5.4+) dependency must be present in the build for the `Bobbin` to function.

`Bobbin` is publicly available via `JCenter` repository:

<a href='https://bintray.com/infinite-technology/io.i-t/bobbin?source=watch' alt='Get automatic notifications about new "bobbin" versions'><img src='https://www.bintray.com/docs/images/bintray_badge_color.png'></a>

[ ![Download](https://api.bintray.com/packages/infinite-technology/io.i-t/bobbin/images/download.svg) ](https://bintray.com/infinite-technology/io.i-t/bobbin/_latestVersion)

#### Add Maven dependency

> ❇ We have created a [sample Maven project](https://github.com/INFINITE-TECHNOLOGY/BOBBIN_MAVEN_EXAMPLE) with `pom.xml` containing `Bobbin` dependency - please refer to it if there is any difficulty configuring `pom.xml` following the below steps.

> ❇ Bobbin is available both in `JCenter` and `Maven Central` repositories.

If not yet present, add `JCenter` repository:

```xml
<repositories>
    <repository>
        <id>jcenter</id>
        <url>http://jcenter.bintray.com</url>
    </repository>
</repositories>
```

If not yet present, add `Groovy` dependency to `pom.xml`:

```xml
<dependency>
    <groupId>org.codehaus.groovy</groupId>
    <artifactId>groovy-all</artifactId>
    <version>2.5.4</version>
    <type>pom</type>
</dependency>
```

Add `Bobbin` dependency to `pom.xml`:

```xml
<dependency>
  <groupId>io.i-t</groupId>
  <artifactId>bobbin</artifactId>
  <version>2.0.10</version>
</dependency>
```

#### Add Gradle dependency

> ❇ Bobbin is available both in `JCenter` and `Maven Central` repositories.

If not yet present, add `JCenter` repository to `build.gradle`:

```groovy
repositories {
    jcenter()
}
```

If not yet present, add `Groovy` dependency to `build.gradle`:

```groovy
compile "org.codehaus.groovy:groovy-all:2.5.4"
```

Add `Bobbin` dependency to `build.gradle`:

```groovy
compile 'io.i-t:bobbin:2.0.10'
```

### Using with Spring Boot

> ❗ `Spring Boot` comes with non-transient `Logback` dependency - which is will cause conflicts in `Slf4j` binding when `Bobbin` is used. Therefore you need to explicitly exclude `Logback` from the build to use `Bobbin` with `Spring Boot`.

For example, in `build.gradle`:

```groovy
configurations {
    providedRuntime
    compile.exclude(group: 'ch.qos.logback')
}
```

### Using with Groovy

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

### Using with Java and Slf4j

Use explicit `Slf4j` logger factory:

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

### Standalone usage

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