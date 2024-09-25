# Database

## Connexion pool

#### Hikari

Auto-commit is enabled by default and can be disabled 
```yaml
spring:
  datasource:
    type: com.zaxxer.hikari.HikariDataSource
    hikari:
      auto-commit: false
```

## Schema migration

### Integrate with Liquibase

See [dedicated section](../Liquibase.md)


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

