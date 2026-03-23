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

> To ensure that all loggers can eventually inherit a level, the root logger always has an assigned level. By default, this level is DEBUG. 

https://logback.qos.ch/manual/architecture.html#effectiveLevel

### Filter events

If you need to capture a package event above some logging level, change `level` attribute in `logger`.
```xml
<logger name="org.springframework.web.reactive.function.client" level="TRACE">
```

You can also get this, without modifying `logbacl.xml`, adding in `application.properties`.
```text
logging.level.org.springframework.web.reactive.function.client=TRACE
```

### architecture

Components: 
* logger;
* appender + encoder;
* layout.

A Logger is a context for log messages. This is the class that applications interact with to create log messages.

Appenders place log messages in their final destinations. A Logger can have more than one Appender

Layout prepares messages for outputting.


### file

Can be XML or YAML


You should follow this order - or you will get no output
```xml
<configuration>
    <appender  name="$APPENDER">
        <encoder>
            
        </encoder>
    </appender>
    <logger>
        <appender-ref ref="$APPENDER" />
    </logger>
</configuration>
```


### security

[Source](https://kpavlov.me/blog/secure-java-logging-with-logback/)

[Another](https://medium.com/@AlexanderObregon/request-logging-redaction-in-spring-boot-filters-8e98205d4807)

Some libraries redact (hide) sensitive information by default, e.g. spring's http client

Let's try in `TRACE` mode.
```text
org.springframework.web.reactive.function.client=TRACE
```

Output
```text
2026-02-16T10:41:31.960+01:00 TRACE 14092 --- [ctor-http-nio-9] o.s.w.r.f.client.ExchangeFunctions       : [3bb5007e] [f00e720e-3] Response 200 OK, headers={masked}
```


#### Log level

Enable your application to change the log level separately :
- for your own application;
- for the libraries you use.

> On production configuration, the default appender’s logging level should be INFO. 
> If you always need some information — use INFO level in the application and use the database to save data like raw requests. 
> Debugging should be enabled in production only in critical situations.

#### Mask sensitive information

We will use built-in `replace` [function](https://logback.qos.ch/manual/layouts.html#replace), but you [use a converter instead](https://logback.qos.ch/manual/layouts.html#customConversionSpecifier).

To keep some info to enable tracing, mask characters using `X` from position 12 to 19 in `msg`, use `replace`.
```text
%replace(%msg){'\d{12,19}', 'XXXX'}
```

To hide a complet field according to its content, use a matcher in `replace`
```text
%replace(%msg){'(?i)(password|token)=\S+','$1=***'}
```

### logger

https://www.baeldung.com/logback#5-modifying-loggers

You can define:
- log level for a namespace, here `info` for `org.one`
- a default log level, here `debug`
```text
<configuration>
    <logger name="org.one" level="INFO" /> 
    <logger name="org.two" level="WARN" /> 
    <root level="DEBUG">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

### appenders

Two types:
- console
- file

https://www.baeldung.com/logback#appenders

https://logback.qos.ch/manual/appenders.html


#### to logstash

https://github.com/logfellow/logstash-logback-encoder

### encoder

### layout

Layouts use `encoders`

You've got:
-  `pattern` encoder: `ch.qos.logback.classic.encoder.PatternLayoutEncoder`
```xml
<encoder>
    <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
</encoder>
```
- dedicated encoder: `net.logstash.logback.encoder.LogstashEncoder`
```xml
<encoder class="net.logstash.logback.encoder.LogstashEncoder">
    <version>${version}</version>
    <customFields>{"application-name":"hello-world"}</customFields>
    <fieldNames>
        <logger>[ignore]</logger>
        <levelValue>[ignore]</levelValue>
        <timestamp>timestamp</timestamp>
        <version>version</version>
    </fieldNames>
</encoder>
```

https://logback.qos.ch/manual/encoders.html#PatternLayoutEncoder

https://www.baeldung.com/logback#layouts

Encoders can access variables

### variables

Variables are prefixed by  `%` in layout.

### sources

[Full list](https://logback.qos.ch/manual/layouts.html#conversionWord).

Selection (in `name (alias): sample`  pattern) :
- level (p) : `INFO`
- thread (t) : `Test worker (Gradle)`
- logger : `org.spring..`
- message (m) : `spring.jpa.open-in-view is enabled by default.`
- date (d) :  	`2036-10-20 14:06:49,812 (default)`
- n : newline

#### Formatting

List:
- text `<CHAR>`: `[%thread]` – the thread name generating the log message, surrounded by square brackets
- date format `{<PATTERN>}``:  `%date{HH:mm:ss.SSS}` – a timestamp with hours, minutes, seconds and milliseconds
- color `%clr(<VARIABLE>){<COLOR>}` : `%clr(%logger){cyan}`

#### Modifiers

List:
- truncating `{<COUNT>}` : `%logger{36}` – the name of the logger, truncated to 35 characters
- conditional truncating : truncate if more than `<COUNT>`
  - start `.<COUNT>` : `%.30logger`
  - end `-.<COUNT>` : `%-.30logger`
- padding `-<COUNT>` : `%-5level` – the level of the logging event, padded to 5 characters


https://logback.qos.ch/manual/layouts.html#formatModifiers


## reload configuration

```xml
<configuration scan="true" scanPeriod="10 seconds" >
```