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

## Run with Gradle

Use gradle plugin

[To run in separate task](https://stackoverflow.com/questions/63600410/running-pmd-with-gradle-without-compiling)