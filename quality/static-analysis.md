# Static analysis


## Formating

### Spotless

#### General

Does NOT handle XML

#### Install

Add dependency
```groovy
plugins {
	id("com.diffplug.spotless") version "7.0.0.BETA2"
}
```

#### Configure
```groovy
spotless {
    encoding 'UTF-8'
    format 'main', {
        target '*.gradle', '.gitattributes', '.gitignore'
        trimTrailingWhitespace()
        indentWithTabs()
        endWithNewline()
    }
    java {
        googleJavaFormat()
    }
}
```

#### Test
Modify source, adding spaces in front of a line
```shell
vi app/src/main/java/spotless/App.java
```

Check the improper formating is found out
```shell
./gradlew build
```

Format
```shell
./gradlew spotlessApply
```

Check it worked
```shell
cat app/src/main/java/spotless/App.java
```
#### Disable temporarily (do not format)

Configure
```java
spotless {
  java { 
    toggleOffOn()
```

Then
```java
public class Foo {
    // formatter:off
    String SOME_STRANGE_STRING = "%clr(%d{${LOG_DATEFORMAT_PATTERN:-yyyy-MM-dd HH:mm:ss.SSS}}){faint} %clr(${LOG_LEVEL_PATTERN:-%5p})%clr(${PID:- }){magenta} %clr(---){faint} %clr([%15.15t]){faint} %clr(%-40.40logger{39}){cyan}%clr(:){faint} %replace({%X} ){'\{\} ', ''}%m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}"
    // formatter:on
    String NOW_BACK_TO_REALITY = "yeah";
}
```

You can customize the marker
```java
spotless {
  java {
        toggleOffOn 'formatter:off', 'formatter:on'
```
https://github.com/diffplug/spotless/tree/main/plugin-gradle#spotlessoff-and-spotlesson

### Checkstyle
https://github.com/checkstyle/checkstyle

### FindBugs


## PMD

[PMD internal link](https://github.com/GradedJestRisk/java-training/wiki/PMD)

### CLI

Install
```shell
https://pmd.github.io/
```

Simple
```shell
pmd check \
    --dir <DIRECTORY_TO_LINT> \
    --rulesets <RULESET> \
    --use-version <VERSION>  \
    --fail-on-violation
```

Sample
```shell
pmd check \
    --dir src \
    --rulesets category/java/bestpractices.xml \
    --use-version java-17  \
    --fail-on-violation
```

Custom rules
```shell
pmd check \
    --dir src \
    --rulesets pmd.xml \
    --use-version java-17  \
    --fail-on-violation
```


Run one rule
```shell
pmd check \
    --dir <SRC>> \
    --rulesets category/java/codestyle.xml/UselessParentheses \
    --use-version java-17  \
    --fail-on-violation  \
    --format codeclimate \
    --report-file report.json
```

Run recommended set
```shell
pmd check \
    --dir <SRC> \
    --rulesets rulesets/java/quickstart.xml \
    --use-version java-17  \
    --fail-on-violation  \
    --format codeclimate \
    --report-file report.json
```

Run using on rule file
```shell
pmd check --dir $ERPC_ROOT/transverse/ptm/apps/ptm-integration-worker  --rulesets $ERPC_ROOT/permis/gndc/tools/docker-images/pmd-image/config/gndc_pmd_codestyle.xml -f text
```

Ruleset on remote file
https://discuss.gradle.org/t/pmd-rulesetfiles-with-url/3533/2


### Gradle

https://docs.gradle.org/current/userguide/pmd_plugin.html

Add gradle plugin
```groovy
plugins {
  id 'pmd'
}

pmd {
    consoleOutput = true
    toolVersion = "6.55.0"
    rulesMinimumPriority = 5
    ruleSets = ["category/java/errorprone.xml", "category/java/bestpractices.xml"]
}
```

Run
```shell
./gradle check
```




## Coverage

### Execution
* JaCoCo 
* JUnit
* Cobertura
* Clover

### Assertion

PiTest
https://pitest.org/