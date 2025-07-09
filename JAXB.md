# JAXB

JAXB = Java Architecture for XML Binding
Others serializers exists for ML, eg. Jackson



## Doc 

[Baeldung](https://www.baeldung.com/jaxb)
[Doudoux](https://www.jmdoudoux.fr/java/dej/chap-jaxb.htm)
[Paumard](https://blog.paumard.org/cours/jaxb-rest/chap02-jaxb-annotations.html)
[Oracle](https://www.oracle.com/technical-resources/articles/javase/jaxb.html)

## XML

https://www.w3schools.com/xml

### Element

The element :
- start by a start `tag`, its content between angle brackets (lesser-than and greater-than) is the element name `<$ELEMENT_NAME>` 
- ends by a end `tag` (same as start tag, except a leading slash `</$ELEMENT_NAME>` 
```xml
<element>
  $WHATEVER
</element>
```

An element can contain text, between its `tag`.
```xml
<element>
  Some text
</element>
```

An element can contain attributes, in its `start` tag.
```xml
<element attribute=value>
</element>
```

An element can contain other elements, between its `tags`.
```xml
<element>
   <another-element>
   </another-element>
</element>
```

An element can notains nothing, being empty.
```xml
<empty/>
```

## Mapping Java to XML (


> Marshalling is the opposite of unmarshalling. It creates an XML document from a content tree
[](https://www.oracle.com/technical-resources/articles/javase/jaxb.html#mars)

### Create a document: `XmlRootElement`

Java
```
@XmlRootElement
Class class{
 Type property
}
```

XML
```
<?xml version="1.0" encoding="UTF-8"?>
$DOCUMENT
```

### Create an XML `element` drom a Java `property`: `@XmlElement`

Java
```
Class class{
 Type property
}
```

XML
```
<element>

</element>
```

Add annotation
```
Class class{
 @XmlElement(name="attribute")
 Type property;
}
```


### Add a XML `attribute` from a Java `property`: `@XmlAttribute`

Java
```
Class class{
 Type property
}
```

XML
```
<element attribute="attribute">
</element>
```

Add `XmlElement` annotation
```
Class class{
 @XmlAttribute(name="element")
 Type property;
}
```

### Skip a Java property :  `@XmlTransient `

### Errors

`If a class has @XmlElement property, it cannot have @XmlValue property.` 
