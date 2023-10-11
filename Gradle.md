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

Create application, choosing:
 - type of project: application (not basic)
 - build script DSL: use Groovy (not Kotlin)

```shell
mkdir hello && cd hello
git init
gradle init
```

Run and test (with or without wrapper) 
```shell
gradle init
./gradlew build
gradle build
./gradlew run
gradle run
./gradlew test
gradle test
```

## Use test framework
[Switch to Junit5](https://www.baeldung.com/junit-5-gradle)

If you use gradle in version 8.3, this is no longer required.
It will be asked during `init`.

## Setup GUI

Setup IntelliJ:
- setup SDK
- import Gradle project (right-click on build.gradle file)
- open Gradle window   
- run code
  -  from Gradle Tool view, run application/run
  -  open the application file and run main from the gutter 
- run tests
  - settings "Build/Build tools/Gradle"
    - in "Gradle user home", check value is valid 
    - in "Run test using", choose "Intellij IDEA" instead of Gradle
  - open AppTest.java and run using Play in gutter, should pass
  - change assertion to make it fail


# Goals

Build `gradle build`

# Properties

Enable proxy
```shell
    systemProp.http.proxyHost=[PROXY SERVER] 
    systemProp.http.proxyPort=[PROXY PORT]
```     

# Wrapper

If you use gradle in version 8.3, this is no longer required.
It is automatically performed during `init`.

[Source](https://docs.gradle.org/current/userguide/gradle_wrapper.html)

Handful:
-   install (running wrapper task) : `gradle wrapper`
-   build : `gradlew build`
-   upgrade :`gradlew wrapper --gradle-version <VERSION>`
-   get current version : `gradlew -v`

Specify to use wrapper in `build.gradle`
```java    
task wrapper(type: Wrapper) {
        gradleVersion = '1.12'
    }
```

Check you commit the following files:
- `settings.gradle`
- `gradle-wrapper.jar` 
- `gradle-wrapper.properties` 

Matching `.gitignore` file https://github.com/github/gitignore/blob/main/Gradle.gitignore
