# Install

Install
-   install using package manager (Chocolatey for Windows, SDKMan for linux)
-   get version: `mvn -v`
-   locate Maven binary location (depends upon OS/package manager)
-   set-up `$MAVEN_HOME` so that it targets the binary

Setup
-   check `settings.xml` in `$MAVEN_HOME/conf/settings.xml` (optional), eg.
``` xml
  <!-- offline
   | Determines whether maven should attempt to connect to the network when executing a build.
   | This will have an effect on artifact downloads, artifact deployment, and others.
   |
   | Default: false
  <offline>false</offline>
```
-   all dependencies are download in a local repository: check its content in `~/.m2/repository`
-   get actual settings:  `mvn help:effective-settings`

# First steps

[See here](https://www.mkyong.com/maven/how-to-create-a-java-project-with-maven/)

## Generate tree, including POM

```shell
mvn archetype:generate 
    -DgroupId={project-packaging}
    -DartifactId={project-name}
    -DarchetypeArtifactId={maven-template} 
    -DinteractiveMode=false
```

```shell
mvn archetype:generate 
  -DgroupId=root_one.parent_one 
  -DartifactId=MavenHelloWorld 
  -DarchetypeArtifactId=maven-archetype-quickstart 
  -DinteractiveMode=false
```

If you like typing, try
`mvn archetype:generate -DarchetypeArtifactId=maven-archetype-quickstart`

You'll get
```
    [INFO] ----------------------------------------------------------------------------
    [INFO] Using following parameters for creating project from Old (1.x) Archetype: maven-archetype-quickstart:1.0
    [INFO] ----------------------------------------------------------------------------
    [INFO] Parameter: basedir, Value: D:\Profiles\ptop\Documents\Sources
    [INFO] Parameter: package, Value: root_one.parent_one
    [INFO] Parameter: groupId, Value: root_one.parent_one
    [INFO] Parameter: artifactId, Value: MavenHelloWorld
    [INFO] Parameter: packageName, Value: root_one.parent_one
    [INFO] Parameter: version, Value: 1.0-SNAPSHOT
    [INFO] project created from Old (1.x) Archetype in dir: D:\Profiles\ptop\Documents\Sources\MavenHelloWorld
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time:  13.307 s
    [INFO] Finished at: 2019-04-04T17:44:44+02:00
    [INFO] ------------------------------------------------------------------------
```

## Modify POM


Add JDK version
```xml
      <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
      </properties> 
```

Add JAR plugin
```xml
      <build>
        <plugins>
          <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jar-plugin</artifactId>
    			<configuration>
    			  <archive>
    				<manifest>
    				<mainClass>root_one.parent_one.App</mainClass>
    				</manifest>
    			  </archive>
    			</configuration>
          </plugin>
        </plugins>
      </build>
```

## Check code

Open `MavenHelloWorld\src\main\java\root_one\parent_one\App.java`

You'll get
```java
    package root_one.parent_one;

    /**
     * Hello world!
     *
     */
    public class App 
    {
        public static void main( String[] args )
        {
            System.out.println( "Hello World!" );
        }
    }
```

## Build it

Build it into JAR using `mvn package`

You''l get
```
    [INFO] Building jar: D:\Profiles\ptop\Documents\Sources\MavenHelloWorld\target\MavenHelloWorld-1.0-SNAPSHOT.jar
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time:  3.575 s
    [INFO] Finished at: 2019-04-04T18:03:03+02:00
    [INFO] ------------------------------------------------------------------------
```

## Run

`java -jar target/MavenHelloWorld-1.0-SNAPSHOT.jar`
Hello World!

## Run (alternate)

Add plugin to POM

``` xml
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>1.2.1</version>
                <configuration>
                    <mainClass>com.example.Main</mainClass>
                </configuration>
            </plugin>
```

Then run `mvn exec:java`

You'll get
```
    Hello World!
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time:  3.206 s
    [INFO] Finished at: 2019-04-04T18:07:53+02:00
    [INFO] ------------------------------------------------------------------------
```

# Structure
```
    .
    ├── pom.xml
    ├── src
    │   ├── main
    │   │   ├── java
    │   │   │   └── sample
    │   │   │       └── atmosphere
    │   │   │           ├── ChatService.java
    │   │   │           ├── Message.java
    │   │   │  (..)
    │   │   └── resources
    │   │       ├── application.properties
    │   └── test
    │       └── java
    │           └── sample
    │               └── atmosphere
    │                   └── SampleAtmosphereApplicationTests.java
    └── target
        ├── classes
        │   ├── application.properties
        │   ├── sample
        │   │   └── atmosphere
        │   │       ├── ChatService.class
        │   │       ├── Message.class
        │   │  (..)
        ├── spring-boot-sample-atmosphere-1.4.0.BUILD-SNAPSHOT.jar
        │   │  (..)
```

# Modularity

> In a lifecycle, each phase is a sequence of goals, and each goal is responsible for a specific task.
[Phase](https://www.baeldung.com/maven-goals-phases#maven-goal)

## Phase

| Need (Up to..)    | Syntax        |
|-------------------|---------------|
| Clean-up (target) | `mvn clean`   |
| Compile classes   | `mvn compile` |
| Test classes      | `mvn test`    |
| Create artifact   | `mvn package` |

Run a phase
```shell
mvn <PHASE>
```

> It won’t only execute the specified phase, but all the preceding phases as well.
For example, if we run the **deploy** phase, which is the last phase in the **default** build lifecycle, it’ll execute all the phases before the **deploy** phase as well, which is the entire default lifecycle.


List all phase of a lifecycle, eg. `test`

```shell
mvn help:describe -Dcmd=test
```

You will get
```
org.apache.maven.plugins:maven-surefire-plugin:3.1.2:test

It is a part of the lifecycle for the POM packaging 'jar'. 
This lifecycle includes the following phases:
* compile: org.apache.maven.plugins:maven-compiler-plugin:3.11.0:compile
* test: org.apache.maven.plugins:maven-surefire-plugin:3.1.2:test
```

## Goal


List all goal from a phase, eg. `test`

```shell
mvn help:describe -Dcmd=test
```

You will get
```
org.apache.maven.plugins:maven-surefire-plugin:3.1.2:test

It is a part of the lifecycle for the POM packaging 'jar'. 
This lifecycle includes the following phases:
* compile: org.apache.maven.plugins:maven-compiler-plugin:3.11.0:compile
* test: org.apache.maven.plugins:maven-surefire-plugin:3.1.2:test
```


## Lifecycle

Each lifecycle is made up of phases. You cannot execute a lifecycle ?

| Name     | What for ?            |
|----------|-----------------------|
| default  | build                 |
| clean    | remove previous build |
| site     | Create documentation  |


# POM

[Generic POM](https://maven.apache.org/developers/conventions/code.html)
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 
  <groupId/>
  <artifactId/>
  <version/>

  <dependencies/>
 
  <repositories/>
  <pluginRepositories/>
 
  <build/>

</project>
```

# List
To:
- download again all dependencies: `mvn dependency:purge-local-repository`

# Wrapper
If you want to pin down version.

[Source](http://www.baeldung.com/maven-wrapper)

Install
```shell
mvn -N wrapper:wrapper

# using specific version
mvn -N wrapper:wrapper -Dmaven=3.5.2
```

Then use it  `./mvnw`
```shell
./mvnw clean install
```

# Exclude file in jar

Eg. `src/main/resources/application.properties`

[Source](https://stackoverflow.com/questions/56987552/how-can-i-exclude-application-properties-from-fat-jar-using-maven)

### Using build exclusion

This will exclude a resource from all build actions (not packaging in jar), so you consider it with care.

In `pom.xml`

```xml
<build>
    <resources>
      <resource>
        <directory>src/main/resources</directory>
        <excludes>
          <exclude>application.properties</exclude>
        </excludes>
      </resource>
    </resources>
</build>
```

### Using plugins

[Minimal application](https://github.com/GradedJestRisk/java-training/blob/master/packaging/maven/exclude-in-artifact/pom.xml#L39)

https://stackoverflow.com/questions/55286988/spring-boot-maven-plugin-exclude-properties-file-from-final-jar

You'll need:
- `maven-jar-plugin`;
- `spring-boot-maven-plugin`.

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jar-plugin</artifactId>
            <version>$VERSION</version>
            <configuration>
                <excludes>
                    <exclude>$FILE_NAME</exclude>
                </excludes>
            </configuration>
        </plugin>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```


## Test 

```shell
mvn package
ls ./target/$application.jar
# extract archive
BOOT-INF/classes/application.properties
```

The `maven-resources-plugin` has also documentation on the subject.
https://maven.apache.org/plugins/maven-resources-plugin/examples/include-exclude.html

## Run automated tests

Junit tests can be executed using `maven-surefire-plugin` plugin.

Docs:
- [Junit](https://junit.org/junit5/docs/current/user-guide/#running-tests-build-maven)
- [Maven](https://maven.apache.org/surefire/maven-surefire-plugin)

## Expose git info

https://github.com/git-commit-id/git-commit-id-maven-plugin

Will create a `git.properties` file in `target/classes`

```
git.branch=main
git.build.host=MY_HOST
git.build.time=2025-06-13T18\:00\:06+0200
git.build.user.email=jane.doe@example.com
git.build.user.name=Jane Doe
git.build.version=latest
git.closest.tag.name=v1.0.0.1
```

In `<plugin>`
```
<configuration>
   <verbose>true</verbose>
   <dateFormat>yyyy-MM-dd'T'HH:mm:ssZ</dateFormat>
   <generateGitPropertiesFile>true</generateGitPropertiesFile>
   <generateGitPropertiesFilename>${project.build.outputDirectory}/git.properties</generateGitPropertiesFilename>
</configuration>
``` 

### Configure

See [CLI options](https://maven.apache.org/surefire/maven-surefire-plugin/test-mojo.html)
Eg to log nothing but error message to terminal
```
mvn --define surefire.printSummary=false test 
```

### Run a single test

```shell
mvn --define test=$TEST_CLASS_NAME test
```
https://maven.apache.org/surefire/maven-surefire-plugin/examples/single-test.html

## Disable 

Skip:
- Jacoco: `mvn $GOAL -Djacoco.skip=true`
- GitCommitId: `mvn $GOAL -Dmaven.gitcommitid.skip=true`
- tests (compile test code, but do not run them): `mvn $GOAL -DskipTests`

## Troubleshooting

### Compile

Check the [compile](maven-compiler-plugin.version) plugin is in the latest version.

If maven always recompile all files, whereas no file has been modified, ask him to display the files he thought have been modified.

```shell
mvn -X compile > compile.log 2>&1
```

Look for this tag in the log
```
[INFO] --- compiler:3.15.0:compile (default-compile) 
```

And after that, look for `Stale source detected` before `Recompiling the module because of changed source code.`
```
DEBUG] Using compiler 'javac'.
[DEBUG] CompilerReuseStrategy: reuseCreated
[DEBUG] useIncrementalCompilation enabled
[INFO] 	Stale source detected: config\MapperConfig.java
[INFO] Recompiling the module because of changed source code.
````

Here, the stale file is `MapperConfig`, and this file did not have a `package` instruction.
[Reference](https://stackoverflow.com/questions/16963012/maven-compiler-recompile-all-files-instead-modified)
