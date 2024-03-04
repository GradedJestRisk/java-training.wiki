# Conventions

## Class
The name should start by an uppercase.
It should not contain accentuated characters.
```java
class Ecole {}
```

## File
The file name must be the same as the class name.

File name is `People.java`
```java
class People {}
```

## Imports
You cannot import two classes having the same name (name clash).
You should mention type by full path, not use import.

File `packageOne`
```java
class People {}
```

File `packageTwo`
```java
class People {}
```

This won't work.
```java
import a.own;
import a.live;

public class House {
    private People owner; 
    private List<People> roomMates; 
}
```

This would work.
```java
public class House {
    private a.own.People owner; 
    private List<a.live.People> roomMates; 
}
```
