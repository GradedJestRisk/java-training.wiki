# one method: main

You should at least write this method.
```java
public static void main(String[] args) {
    System.out.println("Hello World");
}
```
  
Note:
-   in main signature, you cannot change anything but the arguments list
    name "args".
-   as is, class doesn't have to be public, because main, being static,
    doesn't require an HelloWorld instance to be launched (this require
    clarification, isn't it ?)

# one class

## write

In file HelloWorld.java  
```java
public class HelloWorld {

  public static void main(String[] args) {
    System.out.println("Hello World");
  }

}
```

## compile

Compile :
-   a class named <CLASS_NAME>
-   stored in file <CLASS_NAME>.java
-   located in current folder

```shell
javac ./<CLASS_NAME>.java
javac ./HelloWorld.java
```

Note: should the class name (HelloWorld) differ from file name (Hello), you''l get
```shell
HelloWorld.java:2: error: class Hello is public, should be declared in a file named Hello.java
```

## run

Execute:
-   a class named CLASS_NAME;
-   stored in CLASS_NAME.class;
-   located in current folder;
-   starting by Main procedure  

  
`java -classpath . CLASS_NAME`  
  
Example HelloWorld: `java -classpath . HelloWorld`  
Note:

-   you can avoid passing the classpath parameter, using instead the
    CLASSPATH environment variable
-   but this may be a bad idea when dealing with several projects

# many classes : deal with dependencies using packages

## first solution

Overview:

-   each package match to a folder hierarchy
-   advantage: all code is stored in each folder
-   drawbacks: compiled code is mixed with source code, risk to delete
    source code while aiming to delete compiled code

### write

### compile

### run

Execute :

-   package name is PACKAGE_NAME
-   current folder contains package root folder  

```shell
java -classpath . <PACKAGE_NAME>.<CLASS_NAME>
```
  
Example HelloWorld: `java -classpath . one.two.three.HelloWorld`  

## second solution

Overview:

-   each package match to a folder hierarchy
-   source code and compile code are kept apart
-   advantage: compiled code is apart from source code, no risk to
    delete source code while aiming to delete compiled code

### write

### compile

### run

## third solution

Instead of storing only source code, include:

-   test code;
-   ressources (everything but Java code):
    -   .properties file
    -   web content (CSS)
    -   client-side code (python, php, js..)

Solution is to get the following

    ├── pom.xml
    ├── src
    │   ├── main
    │   │   ├── java
    │   │   │  (..)
    │   │   ├── php
    │   │   │  (..)
    │   │   └── resources
    │   │       ├── application.properties
    │   └── test
    │       └── java
    │   │   │  (..)
    │       └── php
    │   │   │  (..)
    └── target

        ├── classes
        │   ├── application.properties
        │    (..)

## fourth solution : Java ARchive file (JAR)

### overview

Put all files from target into one single file for

-   better deployment afterwards: copy one single file
-   include starting command (class whose main is inteded to be run),
    called "Entry point"

### compile

as usual

### create jar

overview of jar parameters:

-   c stands for create (create archive, instead of modify)
-   f stands for file (as output) (instead of standard output)
-   e stands for entry-point

`jar -cfe `<JAR_FILENAME>` `<ENTRY_POINT_CLASS_NAME>` `<ELEMENTS_TO_INCLUDE>
Here:

-   we want to include all elements, so we use \* (star) for
    <ELEMENTS_TO_INCLUDE>
-   entry point is SecondClass, so fully qualified name is
    root_two.parent_two.SecondClas for <ENTRY_POINT_CLASS_NAME>

So: `jar -cfe SeveralClasses_JAR.jar root_two.parent_two.SecondClass *`

### run

Execute :

-   many classes;
-   stored in file <JAR_FILENAME>;
-   located in current folder;
-   starting by entry point chosen at jar generation time  

  
`java -jar ./`<JAR_FILENAME>  
  
So: `java -jar SeveralClasses_JAR.jar`

## definitive solution

Overview:

-   we add to manually trigger compiling, packaging (jar), maybe unit
    testing, in order to run
-   when dependencies include a component we don't have source code for,
    we should get it manually
-   such nitty-gritty details as handling several projects, several JDK
    make task even more difficult

Use a package manager instead: Maven or Gradle