## Bare solution

#### PostgreSQL JDBC driver 

You will have to write SQL queries all by yourself : 
- query code as text ;
- bind parameter defined separately.

Library https://jdbc.postgresql.org/documentation/
Tutorial https://www.sohamkamani.com/java/jdbc-postgresql/?utm_content=cmp-true

You can then implement Data Access Object (DAO), also named repository in Clean Architecture.
https://www.baeldung.com/java-dao-pattern

## ORM
To use ORM in clean architecture, check [this](https://github.com/GradedJestRisk/design-training/blob/master/ORM.md)

### Hibernate
https://hibernate.org/

### OpenJPA
https://openjpa.apache.org/

### EclipseLink
https://eclipse.dev/eclipselink/