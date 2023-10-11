# General

List:
-   dependencies are stored in the local repository `~/.gradle/caches/modules-2`  
-   global properties, if used, are stored in `~/.gradle/gradle.properties`, see [precedence rules](https://docs.gradle.org/current/userguide/build_environment.html) 

# Structure

[Source](https://docs.gradle.org/current/samples/sample_building_java_applications.html)
```shell
    ├── build.gradle
    ├── settings.gradle
    ├── gradle
    │   └── wrapper
    │       ├── gradle-wrapper.jar
    │       └── gradle-wrapper.properties
    ├── gradlew
    └── gradlew.bat
```

# Bootstrap

## Hello, world !

[Source](https://docs.gradle.org/current/samples/sample_building_java_applications.html)

Create and run
```shell
gradle init
./gradlew run
```

## Use test framework
[Switch to Junit5](https://www.baeldung.com/junit-5-gradle)

## Setup GUI

Setup IntelliJ:
-   setup SDK
-   import Gradle project (right-click on build.gradle file)
-   setup the wrapper: in build.gradle file, add
```shell
    task wrapper(type: Wrapper){
        gradleVersion = '6.8.3'
    }
```
-   from Gradle Tool view, run application/run
-   in settings, Gradle, choose run test using Intellij IDEA (Not
    Gradle)
-   open AppTest.java and run using Play in gutter, should pass
-   change assertion to make it fail

# Goals

Build `gradle build`

# Properties

Enable proxy
```shell
    systemProp.http.proxyHost=[PROXY SERVER] 
    systemProp.http.proxyPort=[PROXY PORT]
```     

# Wrapper

[Source](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
Handful
-   install (running wrapper task) `gradle wrapper`
-   build `gradlew build`
-   upgrade `gradlew wrapper --gradle-version `<VERSION>
-   get current version `gradlew -v`

Specify to use wrapper in `build.gradle`
```java    
task wrapper(type: Wrapper) {
        gradleVersion = '1.12'
    }
```
