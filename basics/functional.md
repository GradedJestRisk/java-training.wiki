# Functional

https://stackify.com/streams-guide-java-8/

Go in (mandatory
- `.stream` or `toStream()`

Operate
- `map`
- `filter`
- `collect`
- `forEach`

-  `peek`
- `findFirst`
- 
Go out
- `toArray`: specify the type constructor `.toArray(<CLASS>)[]::new))`
- `flatMap`

This method :
- returns a `Specification<TraceDatabase>`
- using a lambda
- whose expression is a constructor
- this constructor create a stream from a list (passed by parameter)
- which returns an array of `Predicate`

```java
private Specification<TraceDatabase> parApplicationsClientes(List<String> applications) {
    return (traceDatabase, query, criteriaBuilder) ->
        criteriaBuilder.or(
            applications.stream()
                .map(
                    application ->
                        criteriaBuilder.equal(traceDatabase.get("applicationCliente"), application))
                .toArray(Predicate[]::new));
}
```

## Lambda

Similar to anonymous function in JS

> short block of code which takes in parameters and returns a value. Lambda expressions are similar to methods, but they do not need a name and they can be implemented right in the body of a method.

parameter -> expression
(parameter1, parameter2) -> expression
(parameter1, parameter2) -> { code block }

https://www.w3schools.com/java/java_lambda.asp