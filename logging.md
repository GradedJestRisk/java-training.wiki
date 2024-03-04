## Logback
https://logback.qos.ch/

Architecture : 
* logger
* appender
* layout.

A Logger is a context for log messages. This is the class that applications interact with to create log messages.

Appenders place log messages in their final destinations. A Logger can have more than one Appender

Layout prepares messages for outputting.


## Levels

Ascending order
- TRACE
- DEBUG
- INFO
- WARN
- ERROR

## Interface

Simple Logging Facade for Java : SLF4J
> Abstraction for various logging frameworks (e.g. java.util.logging, logback, log4j) allowing the end user to plug in the desired logging framework at deployment time.
