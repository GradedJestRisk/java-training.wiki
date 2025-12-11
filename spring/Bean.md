# Bean

https://www.baeldung.com/spring-component-repository-service

In most typical applications, we have distinct layers like data access, presentation, service, business, etc.

Additionally, in each layer we have various beans. 

To detect these beans automatically, Spring uses classpath scanning annotations.

Then it registers each bean in the ApplicationContext.

Here’s a quick overview of a few of these annotations:
- @Component is a generic stereotype for any Spring-managed component.
- @Service annotates classes at the service layer.
- @Repository annotates classes at the persistence layer, which will act as a database repository.

More https://www.baeldung.com/spring-bean-annotations

> Since @Repository, @Service, @Configuration, and @Controller are all meta-annotations of @Component, they share the same bean naming behavior.

## Repository

> When using a persistence framework, such as Hibernate, native exceptions thrown within classes annotated with @Repository will be automatically translated into subclasses of Spring’s DataAccessExeption.

## Service 
> The business logic of an application usually resides within the service layer, so we’ll use the @Service annotation to indicate that a class belongs to that layer:

## Controller

> @Controller is a class level annotation, which tells the Spring Framework that this class serves as a controller in Spring MVC: