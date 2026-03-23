# Configuration

Stored in file, in `properties` or YAML format.
To switch between formats, [use a tool](https://www.baeldung.com/spring-boot-convert-application-properties-to-application-yml). 

## General

In ascending order (the last item, is exists, override all previous):
- in artifact (eg. jar)
  - [application properties](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.files) eg. `applications.properties` ;
  - [profile-specific application properties](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.files.profile-specific), eg .`application-dev.properties`;
- outside artifact (eg. in folder containing jar)
   - [application properties](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.files), eg. `applications.properties`;
   - [profile-specific application properties](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.files.profile-specific), eg .`application-dev.properties`.

[Doc](https://docs.spring.io/spring-boot/reference/features/external-config.html)

## Application-level

### Basics

Stored in `src/main/resources`, in 
- YAML file `application.yml`
- XML file `application.properties`

If you have configuration files with both `.properties` and `.yml` in the same location, `.properties` takes precedence. 



### Syntax

You can reference one property from another.
```shell
spring:
  liquibase:
    url: ${spring.datasource.url}
```

You can use environment variables using syntax ${VARIABLE}.

```shell
spring:
  liquibase:
    url:  ${DB_CONNECTION_STRING}
```