# Database

## Connexion pool (CP)

### Spring's choice
Starting in version 3, Hikari is the default CP
https://www.baeldung.com/spring-boot-hikari

### Tomcat
https://www.baeldung.com/spring-boot-tomcat-connection-pool
https://docs.spring.io/spring-boot/docs/1.3.5.RELEASE/reference/html/boot-features-sql.html

```yaml
spring:
  datasource:
    tomcat:
        initial-size: 15
        max-wait: 20000
        max-active: 50
        max-idle: 15
        min-idle: 8
        default-auto-commit: true   
```

### Hikari

https://github.com/brettwooldridge/HikariCP?tab=readme-ov-file#essentials

Auto-commit is enabled by default and can be disabled 
```yaml
spring:
  datasource:
    type: com.zaxxer.hikari.HikariDataSource
    hikari:
      auto-commit: false
```
Debug
```xml
    <logger name="com.zaxxer.hikari" additivity="false" level="TRACE">
```


## Schema migration

### Integrate with Liquibase

See [dedicated section](../persistence/Liquibase.md)


#### Execute SQL script on startup

[Tutorial](https://docs.spring.io/spring-boot/how-to/data-initialization.html)

Use `spring.sql.init`

```yaml
spring:
  sql:
    init:
      mode: always
      data-locations: file:/app/config/sql/creation-jeu-de-test.sql
```

It's done by default if you use H2
> By default, SQL database initialization is only performed when using an embedded in-memory database. 
> To always initialize an SQL database, irrespective of its type, set spring.sql.init.mode to always.

[Configuration](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#application-properties.data-migration.spring.sql.init.schema-locations)

> If you are using Liquibase, you should use them alone to create and initialize the schema. Using the basic scripts alongside Liquibase is not recommended and support will be removed in a future release.

