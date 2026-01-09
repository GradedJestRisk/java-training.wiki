# Testing

## Assertions

### Junit

[Dedicated page](JUnit.md)

### AssertJ

#### Basics
https://assertj.github.io/doc/#overview-what-is-assertj
```java
assertThat(frodo.getName()).isEqualTo("Frodo");
assertThat(frodo).isNotEqualTo(sauron);
```

#### Text

https://github.com/assertj/assertj-examples/blob/main/assertions-examples/src/test/java/org/assertj/examples/StringAssertionsExamples.java
```java
    assertThat("Frodo").startsWith("Fro")
                       .endsWith("do")
                       .hasSize(5).contains("rod")
                       .doesNotContain("fro")
                       .doesNotContainIgnoringCase("froo")
                       .containsOnlyOnce("do")
                       .isSubstringOf("Frodon")
                       .doesNotContainAnyWhitespaces();
```

#### Number

#### Instances

#### Collections

https://reflectoring.io/assertj-lists/

containsExactly : exactly the same values and in the same order

```java
 assertThat(colors)
        .isNotEmpty()
        .hasSize(3)
        .doesNotHaveDuplicates()
        .contains("white", "blue", "red")
        .endsWith("red")
        .startsWith("white")
        .containsSequence("white", "blue")
        .containsExactly("white", "blue", "red")
        .doesNotContain("black", "orange");
```

List of objects
`assertThat(actual).usingRecursiveComparison().isEqualTo(expected);`

### Hamcrest

## Test double

### Mockito

Available :
- stubs;
- spies;
- mocks.

https://howtodoinjava.com/mockito/junit-mockito-example/

[Sample application](https://github.com/GradedJestRisk/java-training/blob/master/basics/src/test/java/basics/mockito/MockitoTest.java)

#### mock

#### stub

#### spy

> When Mockito creates a mock, it does so from the Class of a Type, not from an actual instance. The mock simply creates a bare-bones shell instance of the Class, entirely instrumented to track interactions with it.

> On the other hand, the spy will wrap an existing instance. It will still behave in the same way as the normal instance; the only difference is that it will also be instrumented to track all the interactions with it.

https://www.baeldung.com/mockito-spy



#### mock time


In test, mock `clock.instant` 
```java
LocalDateTime now = LocalDateTime.of(2000, 12, 31, 23, 59);
lenient().when(clock.getZone()).thenReturn(ZoneId.systemDefault());
lenient()
        .when(clock.instant())
        .thenReturn(now.atZone(ZoneId.systemDefault()).toInstant());
```

In implementation, inject clock in localDateTime
```java
LocalDateTime date = LocalDateTime.now(clock).minusYears(DELAI_ANNEES);
```