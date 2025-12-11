# Dependency inversion / Inversion of control (IoC)

## Inject dependencies

### Spring

https://www.baeldung.com/inversion-control-and-dependency-injection-in-spring
> Dependency injection is a pattern we can use to implement IoC, where the control being inverted is setting an object’s dependencies. Connecting objects with other objects, or “injecting” objects into other objects, is done by an assembler rather than by the objects themselves.


IoC container: in spring, it is the interface `ApplicationContext`. 
It is responsible for: 
- instantiating;
- configuring;
- assembling objects (known as beans).

In order to assemble beans, the container uses configuration metadata: 
- XML configuration: `ApplicationContext context= new ClassPathXmlApplicationContext("applicationContext.xml");`
- annotations : `AnnotationConfigApplicationContext annotationContext = new AnnotationConfigApplicationContext();`

https://www.digitalocean.com/community/tutorials/spring-dependency-injection



Inject using name : Person is implemented by only one class in the codebase
```java
@Autowired private Person john;
```

If it is implemented by two classes, you can:
- rename the classes to get different names
- do something else ?

