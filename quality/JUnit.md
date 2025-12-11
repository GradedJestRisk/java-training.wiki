# Junit

## Build tool integration

### Maven

[From
here](https://www.petrikainulainen.net/programming/testing/junit-5-tutorial-running-unit-tests-with-maven/)
(tested with Maven 3.5.2)

#### Update POM

Add dependencies

      <dependencies>
          <dependency>
              <groupId>org.junit.jupiter</groupId>
              <artifactId>junit-jupiter-api</artifactId>
              <version>5.4.0</version>
              <scope>test</scope>
          </dependency>
          <dependency>
              <groupId>org.junit.jupiter</groupId>
              <artifactId>junit-jupiter-engine</artifactId>
              <version>5.4.0</version>
              <scope>test</scope>
          </dependency>      
      </dependencies>

And add plugin

      <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.22.1</version>
            </plugin>
        </plugins>
      </build>

#### Write test

    import org.junit.jupiter.api.Test;
     
    class JUnit5ExampleTest {
     
        @Test
        void justAnExample() {
     
        }
    }

#### Run test

`mvn clean test`

You\'\'l get

    [INFO] -------------------------------------------------------
    [INFO]  T E S T S
    [INFO] -------------------------------------------------------
    [INFO] Running AppTest
    [INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s - in AppTest
    [INFO] 
    [INFO] Results:
    [INFO] 
    [INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
    [INFO] 
    [INFO] -------
    []-----------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 6.818 s
    [INFO] Finished at: 2019-04-07T19:33:49+02:00
    [INFO] Final Memory: 18M/169M
    [INFO] ------------------------------------------------------------------------

### Gradle

See [Gradle](../ci-cd/Gradle.md#test)

## Discovery

Conditions for tests to be found:

-   test class ends by `Test`
-   test method is `package-private()`

## Assertions

[Overview JUnit5](https://www.petrikainulainen.net/programming/testing/junit-5-tutorial-writing-assertions-with-junit-5-api/)

## Skip a test 

`@Disabled`

```java
@DisplayName("This test will not be executed")
@Disabled
@Test
void test() {}
```

### Execute single test

In command line: see Gradle `test` goal

## Performance

https://medium.com/@ravibiswas0909/why-your-junit-tests-are-so-slow-the-hidden-setting-you-need-to-change-04373efd03b3

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <configuration>
        <forkCount>1</forkCount>
        <reuseForks>true</reuseForks>
    </configuration>
</plugin>
```
