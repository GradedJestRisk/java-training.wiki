## Test doubles

### Mockito

Available :
- stubs;
- spies;
- mocks.

https://howtodoinjava.com/mockito/junit-mockito-example/

### Mock time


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