# PMD

https://www.baeldung.com/pmd

## CLI

Install
https://docs.pmd-code.org/pmd-doc-7.0.0-rc4/pmd_userdocs_installation.html#how-to-install-pmd-and-cpd


### Output

Print result to file, in JSON format
```
FORMAT=codeclimate FILE=report.json ; pmd --format $FORMAT --report-file $FILE
```

[Formats](https://pmd.github.io/pmd/pmd_userdocs_report_formats.html)

### Run

Run
```shell
pmd check \  
    --dir ./src \
    --rulesets category/java/bestpractices.xml \
    --use-version java-17  \
    --fail-on-violation  

```

Run on rules in file
```shell
RULE_FILE=~/my-rules.xmls; pmd check \
    --dir ./src \
    --rulesets $RULE_FILE \
    --use-version java-17  \
    --fail-on-violation 
```

## Rule

[Java rules](https://pmd.github.io/pmd/pmd_rules_java.html)

Create a rule
- prevent [class usage](https://stackoverflow.com/questions/35184640/pmd-or-checkstyle-check-to-prohibit-usage-of-certain-classes)

## Rule set 

### Java
https://github.com/pmd/pmd/blob/master/pmd-java/src/main/resources/category/java/bestpractices.xml

### Junit


## Add exception

On rule, on method
```shell
@SuppressWarnings("PMD.ShortClassName")
```

On line, all rules
```java
class aClassStartingByLowerCase {//NOPMD
```

https://pmd.github.io/pmd/pmd_userdocs_suppressing_warnings.html

## Integrate 

### Gradle

Add plugin
```
plugins {
    id 'pmd'
}
```

Add configuration
```
pmd {
    consoleOutput = true
    toolVersion = "7.16.0"
    rulesMinimumPriority = 5
    ruleSets = ["category/java/errorprone.xml", "category/java/bestpractices.xml"]
}
```

Run a check
```
./gradlew --debug pmdMain
```

### Maven

Use [maven-pmd-plugin](https://maven.apache.org/plugins/maven-pmd-plugin/)

Add to POM
```xml
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-pmd-plugin</artifactId>
                <version>3.23.0</version>
                <configuration>
                    <rulesets>
                        <ruleset>/rulesets/java/braces.xml</ruleset>
                        <ruleset>/rulesets/java/naming.xml</ruleset>
                    </rulesets>
                </configuration>
            </plugin>
```

Add a rule
```xml
                <configuration>
                    <rulesets>
                        <ruleset>/rulesets/java/braces.xml</ruleset>
                    </rulesets>
                </configuration>
```

Run
```shell
mvn pmd:check
```

Add a ruleset
```xml
                <configuration>
                    <rulesets>
                        <ruleset>/rulesets/java/quickstart.xml</ruleset>
                    </rulesets>
                </configuration>
```

Verify :
- you've got this message `You have 8759 PMD violations` 
- the return code is not 0

``
echo $?
```

### Gradle

Use gradle plugin

[To run in separate task](https://stackoverflow.com/questions/63600410/running-pmd-with-gradle-without-compiling)