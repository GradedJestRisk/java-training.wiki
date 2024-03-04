# Class

```java
package object.construction;

class Book {
  private String author;
  private String title;
}
```

## Construction

Order is:  
-  field(s) initializer(s)
-   initialization block(s)
-   constructor(s)

### Constructors

```java
public Book(String title){
    this.title = title;
}
```

If one constructor is declared:
-   with at least one argument;
-   then any call without argument become invalid.

### Chaining

To call another constructor

```java
Book() {
    title = DEFAULT_TITLE;
    author = DEFAULT_AUTHOR;
}

Book(String title) {
    this.title = title;
}

Book(String title, String author) {
    this(title);
    this.author = author;
}
```


# Inheritance

Glossary:
-   parent : base / super class;
-   heir : derived / subclassed / extended / child class.

Keyword is `extends`.

```java
class HeirClass extends ParentClass {}
```

## Construction

To make explicit call to parent constructor `super(argumentList)`  
  
Key points

-   if no heir constructor is defined, the parent one will be
    (implicitly) called;
-   if heir constructor is defined, but do make explicit call to parent
    constructor `super()`, the parent constructor will (nevertheless) be
    (implicitly) called.  

  
So, the parent constructor will be called anyway:

-   it's good practice to write the `super()` on heir constructor first
    line to prove it is deliberate;
-   if you want to call a parent constructor with arguments,
    `super(argumentList)` should be on the <b>first line</b> of heir
    constructor.

## Parent call

Parent method can be called ONLY (encapsulation) from heir
`super.methodName(argumentList)`  

# Abstraction

## Abstract (instantiation)

Key points:
-   any class can be `abstract`, regardless of its methods;
-   if you don't want to provide implementation for a method, you declare its code `abstract`</code>`.

  
You can't:
-   instantiate an abstract class (that's the goal);
-   declare an `abstract` method in a non-abstract class.

  
## Final (implementation) 

Key points:
-  inheritance stops there;
-  you prevent any more extension, following Open/Closed principle;
-  you won't have to worry about somebody inheriting your class, making your design more rigid.  

You can't:
-   inherit of a `final` class;
-   override a `final` method.

# Interface

An interface is :
- a completely abstract class; 
- that is used to group related methods.

A class can implements many interfaces:
- achieving polymorphism;
- without multiple inheritance.

```java
interface Animal {
    void sleep();
}

class Pig implements Animal {
    void sleep() {
        System.out.println("Zzz");
    }
}
```
You can't:
- give them properties;
- instantiate them.

[Use interface](https://octoperf.com/blog/2016/10/27/impl-classes-are-evil/)