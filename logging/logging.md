## Interface

### SLF4J

Simple Logging Facade For Java - S L F 4 J

> Abstraction for various logging frameworks (e.g. java.util.logging, logback, log4j) allowing the end user to plug in the desired logging framework at deployment time.

#### Levels

From more detailed, to less detailed.
- TRACE
- DEBUG
- INFO
- WARN
- ERROR


## Logback

Implements SLF4J

https://logback.qos.ch/

### architecture

Components: 
* logger
* appender
* layout.

A Logger is a context for log messages. This is the class that applications interact with to create log messages.

Appenders place log messages in their final destinations. A Logger can have more than one Appender

Layout prepares messages for outputting.


### security

[Source](https://kpavlov.me/blog/secure-java-logging-with-logback/)

### layout

[Variables](https://logback.qos.ch/manual/layouts.html#conversionWord) are prefixed by  `%`

name (alias): sample :
- level (p) : INFO, WARN, ..
- thread (t) : Test worker (Gradle)
- message (m) : spring.jpa.open-in-view is enabled by default.
- date (d) :  	2036-10-20 14:06:49,812 (default)
- n : newline

Formatting :
- text `<CHAR>`: `[%thread]` – the thread name generating the log message, surrounded by square brackets
- date format `{<PATTERN>}``:  `%date{HH:mm:ss.SSS}` – a timestamp with hours, minutes, seconds and milliseconds
- color `%clr(<VARIABLE>){<COLOR>}` : `%clr(%logger){cyan}`

https://www.baeldung.com/logback#layouts

[Format modifiers](https://logback.qos.ch/manual/layouts.html#formatModifiers):
- truncating `{<COUNT>}` : `%logger{36}` – the name of the logger, truncated to 35 characters
- conditional truncating : truncate if more than `<COUNT>`
  - start `.<COUNT>` : `%.30logger`
  - end `-.<COUNT>` : `%-.30logger`
- padding `-<COUNT>` : `%-5level` – the level of the logging event, padded to 5 characters


### color

Activate in spring 
```yaml
spring :
  output:
    ansi:
      enabled: ALWAYS
```

