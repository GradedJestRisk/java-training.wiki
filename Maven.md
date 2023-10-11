# Install

Overview:

-   install using package manager
-   get version: `mvn -v`
-   locate Mave bin directory (depends upon OS/package manager, eg
    Windows 10/Chocolatey is :
    `d:\Profiles\`<USER_NAME>`\scoop\apps\maven\`<MAVEN_VERSION>`\bin`)
-   define $MAVEN_HOME to Maven bin directory
-   check settings.xml in `$MAVEN_HOME\conf` (not mandatory)
-   check repository content in `~/.m2/repository`
-   run `mvn help:effective-settings`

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

# Goals

| Need (Up to..)    | Syntax        |
|-------------------|---------------|
| Clean-up (target) | `mvn clean`   |
| Compile classes   | `mvn compile` |
| Test classes      | `mvn test`    |
| Create artifact   | `mvn package` |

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

# Wrapper
If you want to pin down version.

[Source](http://www.baeldung.com/maven-wrapper)

```shell
    -- Install wrapper
    mvn -N io.takari:maven:wrapper 

    -- Install wrapper using specific version
    --mvn -N io.takari:maven:wrapper -Dmaven=3.5.2

    -- Run (Unix)
    ./mvnw clean install

    -- Run (Windows)
    ./mvnw clean install
```