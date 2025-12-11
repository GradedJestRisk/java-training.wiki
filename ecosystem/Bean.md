# Bean
Not to be confused with EJB (Entreprise Java Bean).
https://www.oreilly.com/library/view/javaserver-pages-3rd/0596005636/ch20s01s01.html

## Goal

[WP](https://en.wikipedia.org/wiki/JavaBeans)
> The 'beans' of JavaBeans are classes that encapsulate one or more objects into a single standardized object (the bean). This standardization allows the beans to be handled in a more generic fashion, allowing easier code reuse and introspection. This in turn allows the beans to be treated as software components, and to be manipulated visually by editors and IDEs without needing any initial configuration, or to know any internal implementation details. Released in 1996.

As part of the standardization, all beans must be serializable, have a zero-argument constructor, and allow access to properties using getter and setter methods.

## Disadvantages

[Some](https://en.wikipedia.org/wiki/JavaBeans#Disadvantages):
 - subject to being instantiated in an invalid state
 - inherently mutable
 - boilerplate code.

## Implementation

Java bean is a class that has a no-argument constructor.
The bean properties are accessed through getter and setter methods, collectively known as a bean’s accessor methods.
It’s the presence of the accessor methods that defines the property; how the property value is represented inside the class makes no difference at all.

Getter and setter method names are composed 
- of the word get or set
- the property name with the first character of each word capitalized. 

A regular getter method :
- has no parameters
- returns a value of the property’s type

A setter method :
- has a single parameter of the property’s type 
- has a void return type. 


```java
public class Person implements java.io.Serializable {

    String firstName;

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }
}
```