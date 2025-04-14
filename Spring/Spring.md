# Boot

## Install

```shell
sdk install springboot
spring --version
```

Look like setting \$JAVA_HOME and \$SPRING_HOME is useless..

## Initialize application structure (Initializr)

3 ways:
-   CLI;
-   IDE, eg. IDEAJ
-   [Web](https://start.spring.io/)

## CLI
https://docs.spring.io/spring-boot/docs/current/reference/html/cli.html

### Create application

Get options: `spring init --list`

#### Simplest : CLI

##### Default

```shell
spring init --type gradle-project --build gradle --name HelloWorld hello-world
```

##### Gradle

Create :
- a CLI application ;
- with JUnit test framework ;
- packaged as jar ;
- in folder $FOLDER (will create it);
- in Java 21;

```shell
export APPLICATION_NAME=sandbox
export FOLDER_NAME=$APPLICATION_NAME
spring init --java-version=21 --type gradle-project --build gradle --name $APPLICATION_NAME $FOLDER_NAME
cd $FOLDER_NAME
echo "java=21.0.2-tem" > .sdkmanrc;
./gradlew bootRun
```

##### Maven

Create :
- a CLI application ;
- with Junit test framework ;
- packaged as jar ;
- in folder $FOLDER (will create it);
- in Java 21;

```shell
export APPLICATION_NAME=sandbox
export FOLDER_NAME=$APPLICATION_NAME
spring init --java-version=21 --type maven-project --build maven --name $APPLICATION_NAME $FOLDER_NAME
cd $FOLDER_NAME
echo "java=21.0.2-tem" > .sdkmanrc;
./mvnw spring-boot:run
```


#### Web

##### incoming - API

Create :
- using Java 21
- using Gradle with Gradle project name `$FOLDER_NAME`
- with group `training.java` and main class package `training.java.spring`
- with Spring `application.name` as `web` (used in log)
- in folder `$FOLDER_NAME` (will create it, use `--force` to replace)
- with Web dependencies (REST API)

https://spring.io/guides/gs/rest-service

```shell
export FOLDER_NAME=web
spring init --language=java --java-version=21 --type=gradle-project --dependencies=? --name=web --groupId=training.java --package-name=training.java.spring $FOLDER_NAME; cd $FOLDER_NAME; echo "java=21.0.2-tem" > .sdkmanrc; ./gradlew test
```

```shell
git clone git@github.com:spring-guides/gs-rest-service.git
```

##### outcoming - SpringWeb

#### Web + JPA

Create :
- Web and JPA application
- using Gradle
- packaged as war
- in folder `<FOLDER>` (will create it)

```shell
spring init --dependencies web,jpa --build gradle packaging war <FOLDER>
```
## Run

Overview:
-   `./gradlew bootRun` 

## Hello World

Overview from [from SBIA](https://www.manning.com/books/spring-boot-in-action) readingList

### Init

Overview

-   create gradle project :
    `spring init -dweb,data-jpa,h2,thymeleaf --build gradle readingList`
-   modify group (build.gradle, src/main/java, test/java)
-   run
    -   using bootRun task: run it `./gradlew bootRun`, you should get
        `:bootRun IDLE`
    -   manually:
        -   build it `./gradlew build`, you should get
            `BUILD SUCCESSFUL`
        -   run it
            `java -jar build/libs/readingList-0.0.1-SNAPSHOT.jar`, you
            should get
            `Started ReadingListApplication in (..) seconds (JVM running for (..))`

### Change http port

Put `server.port=8000` in application.properties. When started, you
should get `Tomcat started on port(s): 8000 (http) with context path ''`

## Set proxy 

Use proxy:

-   in spring.bat
-   before
    `"%JAVA_EXE%" ('..) org.springframework.boot.loader.JarLauncher (..)`

\
Add:\
`set "JAVA_OPTS=-Dhttp.proxyHost=proxy.company -Dhttp.proxyPort=80 -Dhttp.nonProxyHosts=127.0.0.1^|localhost^|10.* -Dhttps.proxyHost=proxy.company -Dhttps.proxyPort=80 -Dhttps.nonProxyHosts=127.0.0.1^|localhost^|10.*"`

## Log URL startup

Log application URL at startup: not yet implemented
https://github.com/spring-projects/spring-boot/issues/16253

## Transaction

Propagation

-   REQUIRED (default propagation): if there is no active transaction,
    creates a new one, otherwise, appends to the currently active
    transaction
-   SUPPORTS: if an active transaction exist, use it, otherwise execute
    non-transactional
-   MANDATORY: if there is an active transaction, use it, otherwise
    throw an exception
-   NEVER: if there is an active transaction, throw an exception
-   REQUIRES_NEW: suspends the current transaction if it exists and then
    creates a new one:

Isolation: The default isolation level is DEFAULT. As a result, when
Spring creates a new transaction, the isolation level will be the
default isolation of our RDBMS.

## Debug

2 ways:
- CLI : `java -jar myapp.jar --debug
- `application.properties` : add `debug=true`

https://docs.spring.io/spring-boot/reference/features/logging.html#features.logging.console-output


## Hot reload

### Java

#### In spring

To make application restart:
- you compile the code;
- spring watch file changes and restart the application.

https://docs.spring.io/spring-boot/how-to/hotswapping.html#howto.hotswapping.fast-application-restarts
https://docs.spring.io/spring-boot/reference/using/devtools.html

Add `spring-boot-devtools` dependency
```text
compileOnly("org.springframework.boot:spring-boot-devtools")
```

Test
```shell
./gradlew bootRun
# clear terminal output (terminator: Ctrl + Shift + G)
# modify source and build it
# check the message is displayed
[   File Watcher] rtingClassPathChangeChangedEventListener : Restarting due to 3 class path changes (0 additions, 0 deletions, 3 modifications)
```

If not working
```text
spring.devtools.restart.enabled=true
spring.devtools.restart.poll-interval=2s
spring.devtools.restart.quiet-period=1s
```

#### IDE

With IntelliJ, you should at least
- configure Actions on save = build project
- hit Ctrl + S after changing file

If it still doesn't work, [check this out](https://stackoverflow.com/questions/23155244/spring-boot-hotswap-with-intellij-ide)

### SSR - server - Thymeleaf
Reload Thymeleaf without recompiling
https://docs.spring.io/spring-boot/docs/current/reference/html/howto.html#howto.hotswapping

### SSR - client - Browser
LiveReload extension
https://www.wimdeblauwe.com/blog/2022/07/04/thymeleaf-live-reload-with-spring-boot-devtools/

## Projects

### Hibernate + Postgresql
https://github.com/eugenp/tutorials/tree/master/docker-modules/docker-spring-boot-postgres

## REST + Hibernate + Postgresql (maven)
https://github.com/bezkoder/spring-boot-jpa-postgresql
https://github.com/FrancescoXX/java-live-api
