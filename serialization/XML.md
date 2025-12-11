# XML

## Serialize

From Java instance to stringified XML.

### JAXB

#### Element
Element name is defined by `@XmlElement` on a class field, specifying name in parameter 
```
public class Borough {
   @XmlElement(name = "City")
   public City city;
}
```

#### Name clash

If two classes have the same name, JAXB cannot serialize instances.
```
com.sun.xml.internal.bind.v2.runtime.IllegalAnnotationsException: 1 counts of IllegalAnnotationExceptions Two classes have the same XML type name "city". Use @XmlType.name and @XmlType.namespace to assign different names to them
```

You should annotate both classes using `@XmlType`annotation with different `namespace` parameter
``` java
@XmlType(namespace = "book")
public class City{}

@XmlType(namespace = "geography")
public class City{}
```

#### Value and attribute

If you need both attribute and value.
```xml
<City area="37">Paris, Texas</City>
```

Use `XmlAttribute` and  `XmlValue` notation.
```java
public class City {

    @XmlAttribute(name = "area")
    public int areaSquareMeters;

    @XmlValue
    public String name;
}
```




## Parse

From stringified XML to Java instance.