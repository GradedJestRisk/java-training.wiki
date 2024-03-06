# General

List:
-   dependencies are stored in the local repository `~/.gradle/caches/modules-2`  
-   global properties, if used, are stored in `~/.gradle/gradle.properties`, see [precedence rules](https://docs.gradle.org/current/userguide/build_environment.html) 

# CLI

```shell
gradle assemble --exclude-task generateGitProperties
```
https://docs.gradle.org/current/userguide/command_line_interface.html

# Configuration

## Source

Bare minimum:
- one `gradle` application
- one package, one class

The resulting structure is:
```text
└── my-application
    └── src
        ├── main
        │   └── java 
        │       └── myPackage
        │           └── MyClass.java
        └── test
            └── java 
                └── package
                    └── MyClassTest.java
```

Well, you don't have to store source file in `src/main/java`.
```gradle
sourceSets {
    main {
        java {
            srcDirs '$DIRECTORY'
        }
    }
}
```
https://stackoverflow.com/questions/31077844/add-another-java-source-directory-to-gradle-script

# Gradle source structure

[Source](https://docs.gradle.org/current/samples/sample_building_java_applications.html)
```shell

    ├── gradle 1
    │   └── wrapper
    │       ├── gradle-wrapper.jar
    │       └── gradle-wrapper.properties
    ├── gradlew 2
    └── gradlew.bat 2
    ├── settings.gradle 3
    └── app
        ├── build.gradle 4
```

1 Generated folder for wrapper files
2 Gradle wrapper start scripts
3 Settings file to define build name and subprojects
4 Build script of app project

# Bootstrap

## Step by step

### Run
https://spring.io/guides/gs/gradle

Create structure
```shell
export APPLICATION_NAME=basics
mkdir --parents src/main/java/$APPLICATION_NAME
```

Create a class
```shell
vi src/main/java/$APPLICATION_NAME/Main.java
```

Add some output 
```java
package <APPLICATION_NAME>;

public class Main {
    public static void main(String[] args) {
        System.out.println("Main has been executed");
    }
}
```
 
Create `build.gradle`
```shell
echo "apply plugin: 'java'" > build.gradle
```

Try to build
```shell
gradle build
```

Select your JDK version
```shell
echo "java=21.0.2-tem" > .sdkmanrc 
```

Add the JDK version to Gradle
```shell
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}
```

Add the wrapper
```shell
gradle wrapper 
```

Make the application runnable
```shell
plugins {
    id 'application'
}

application {
    mainClass = '<APPLICATION_NAME>.Main'
}
```

Build
```shell
./gradlew build 
```

Run from Gradle
```shell
./gradlew run 
```

Run from java
```shell
java --class-path=build/classes/java/main basics.Main
```

Start your IDE
```shell
intellij-idea-ultimate . &
```

Setup project SDK (Project structure)
Open Gradle window (import if needed)

Settings/Gradle : select JDK
 
Run the `Main` class

Settings/Gradle : Test with IDEAJ (quicker)

Run the `Main` class
Run the `Main` class in Debug

### Tests
https://docs.gradle.org/current/userguide/java_testing.html


Create test structure
```shell
mkdir --parents src/test/java/$APPLICATION_NAME
```

Create test file 
```shell
vi src/test/java/$APPLICATION_NAME/MainTest.java
```

Type in
```java
package <APPLICATION_NAME>;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertNotEquals;

class MainTest {
    @Test
    void test1() {
        assertNotEquals("foo", "bar");
    }
}
```

Add dependencies provider
```shell
repositories { 
    mavenCentral() 
}
```

Add two dependency
- the first is the test assertion
- the second is the test runner
```gradle
dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter:5.7.1'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
} 
```

Tell Gradle to start JUnit in `test` goal
```gradle
test {
    useJUnitPlatform()
    testLogging {
        events "passed", "skipped", "failed"
        exceptionFormat "full"
    }
}
```

Run the tests
```shell
./gradlew test 
```

Settings/Gradle : Test with IDEAJ (quicker) 

## Hello, world !

[Source](https://docs.gradle.org/current/samples/sample_building_java_applications.html)

Create application, choosing:
 - type of project: application (not basic)
 - build script DSL: use Groovy (not Kotlin)

Init
```shell
mkdir hello && cd hello
git init
gradle init
```

Create application: 
- in a new folder named `<NAME>`;
- without prompts (but Java version, see https://github.com/gradle/gradle/issues/26598#issuecomment-1869513296);
- using Junit & Kotlin syntax.

```shell
export APPLICATION_NAME=<NAME>; mkdir $APPLICATION_NAME; cd $APPLICATION_NAME; gradle init --type java-application --project-name=$NAME --dsl=kotlin --test-framework=junit-jupiter --package=$NAME --incubating
```

Run and test with wrapper 
```shell
./gradlew build
./gradlew run
./gradlew test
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

Test: `gradle test` 

Build `gradle build`

Generate artifact `gradle assemble`

## Build

Run the tests
Assemble

## Assemble

`assemble` is similar to Maven’s `package` and comes from `base` plugin (applied automatically by java and other plugins).

When you run it, it generates the artifact in `build/libs/<APPLICATION>-<VERSION>.jar`
```shell
gradle assemble --console=verbose
```
https://tomgregory.com/gradle/gradle-assemble-task-essentials/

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

## Download all dependencies

Sync
```shell
./gradlew build --refresh-dependencies
```

Remove forcefully for all projects
```shell
rm -rf $HOME/.gradle/caches/
```

https://stackoverflow.com/questions/13565082/how-can-i-force-gradle-to-redownload-dependencies

## Debug

In IDE, run "bootRun" task in debug