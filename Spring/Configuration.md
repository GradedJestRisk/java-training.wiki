# Configuration

## Basics

Stored in `src/main/resources`, in 
- YAML file `application.yml`
- XML file `application.properties`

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