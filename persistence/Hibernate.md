# Hibernate

https://hibernate.org/

Hibernate is an [ORM](ORM.md) implementing [JPA](JPA.md), packaged most of the time by [Spring Data JPA](../spring/DataJpa.md)

## Cache

Several level:
- HQL or native query cache (off by default, require `org.hibernate.cacheable` hint on query)
- first level, per session (always active, cannot be disabled - but you can create a stateless session or use `entityManager.clear()`)
- second level, per session group (off by default, require @Cache annotation)

[Doc](https://www.baeldung.com/hibernate-second-level-cache)

```text
hibernate.cache.use_second_level_cache=true
hibernate.cache.use_query_cache=true
```

### Dirty checking

[Dirty checking](https://www.baeldung.com/java-hibernate-entity-dirty-check)

Apply to entities in a session.

Is done when a transaction commits.

Cannot be disabled

Can be configured to track attribute level (compare whole objects by default).
> Enhanced dirty tracking is an optimization in which Hibernate uses bytecode enhancement to track entity changes at the attribute level instead of comparing entire objects during flush.

[Doc](https://dzone.com/articles/hibernate-bytecode-enhancement-dirty-tracking)

[Bytecode enhancement plugin](https://docs.hibernate.org/orm/5.4/topical/html_single/bytecode/BytecodeEnhancement.html)

[Statistics](https://stackoverflow.com/questions/70512765/is-there-any-logs-i-can-enable-for-spring-data-jpa-to-see-why-it-is-slow-in-tomc)
```text
spring.jpa.properties.hibernate.generate_statistics=true
logging.level.org.hibernate.stat=DEBUG
```

To empty cache explicitly, use : 
```
entityManager.flush();
entityManager.clear();
``` 

## Concepts

### Datasource

Provide access to server
Is configured in `application.yml`, under key `spring.datasource`

If not defined, you'll get a message
```text
Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.
```

If you want to have several datasource, you can store them in dedicate entries `application.yml` and map each Entity in code.
Here, `spring.trace-datasource` provide jdbc url for `TraceDatabase` entity through `DataSource` object.
```java
@Configuration
@EnableJpaRepositories(basePackageClasses = TraceDatabase.class)
public class TraceDatabaseAutoConfiguration {

    @Bean
    @ConfigurationProperties(prefix = "spring.trace-datasource")
    public DataSourceProperties traceDataSourceProperties() {
        return new DataSourceProperties();
    }

    @Primary
    @Bean
    public DataSource traceDataSource() {
        return traceDataSourceProperties().initializeDataSourceBuilder().build();
    }
}
```

Sample repo [here](https://github.com/spring-projects/spring-data-examples/tree/main/jpa/multiple-datasources) and more in [SO](https://stackoverflow.com/questions/45663025/spring-data-jpa-multiple-enablejparepositories)

### Repository

- give access to Table
- is build by creating an **interface** that inherit from JPA own interface `JpaRepository` using Generics on  `Entity` (and identity)
- generate functions `findAll`, `getAll`, `findBy`

```
interface CustomerRepository extends JpaRepository<Customer, Long> {}
```

### Entity

You describe the type you want to get, mapping properties in `@Columns` to a `@Table` in the database 

```java
@Entity
@Table(name = "customers")
class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;
}
```


## Queries

### HQL

[HQL reference](https://docs.jboss.org/hibernate/orm/3.3/reference/en/html/queryhql.html)

[Operators](https://docs.jboss.org/hibernate/orm/3.3/reference/en/html/queryhql.html#queryhql-expressions)
* equality: `name = :name`
* IN: `name IN (:names)`
* date: `creation_date < :date`
* CAST: `CAST ( $PROPERTY AS $HIBERNATE_TYPE) `

### JQL / JPQL

[JPQL reference](https://openjpa.apache.org/builds/1.2.3/apache-openjpa/docs/jpa_langref.html)

https://www.baeldung.com/spring-data-jpa-query

In a repository.

```java
@Query("SELECT u FROM User u WHERE u.status = 1")
Collection<User> findAllActiveUsers();
```

### SQL - Native query

#### Data update

If executing any query modifying data (anything but SELECT):
- UPDATE;
- DELETE;
- INSERT.

You'll come over `jakarta.persistence.TransactionRequiredException: Executing an update/delete query`.

To solve it, add `@Modifying` or `@Transactional` annotation to the method.

It will also clear Hibernate's cache after query execution, making sure the data is **immediately** sent to database server. 

You can also do it yourself anyway
```java
@Autowired
private EntityManager entityManager;
entityManager.clear();
```

Some people report they also need this 
```
entityManager.joinTransaction();
```
[SO](https://stackoverflow.com/questions/25821579/transactionrequiredexception-executing-an-update-delete-query)

#### In a repository.

The function signature should include parameters with `@Param` annotation.
The query source is specified in `@Query` with `nativeQuery = true` parameter.
The binding are prefixed by `:` , eg `:dateTrace`.
```java
@Repository
public interface TracesMetierDatabaseRepository extends JpaRepository<TraceMetierDatabase, UUID> {


    @Modifying
    @Query(
            value =
                    "DELETE "
                            + "FROM traces_metier "
                            + "WHERE id IN ("
                            + "  SELECT id FROM traces_metier"
                            + "  WHERE date_trace < :dateTrace"
                            + "  AND type = 'R'"
                            + "  ORDER BY date_trace ASC"
                            + "  LIMIT :tailleBatch)",
            nativeQuery = true)
    int suppressionTracesConsultationAnterieuresAUneDate(
            @Param("dateTrace") LocalDateTime dateTrace, @Param("tailleBatch") long tailleBatch);
}
```



#### From anywhere (eg. test)

##### Read

```java
import jakarta.persistence.EntityManager;
import org.hibernate.Session;

@Autowired
private EntityManager entityManager;

private main(){
   Session session = entityManager.unwrap(Session.class);
   System.out.println(session.createNativeQuery("SELECT * FROM acl.texte_agence").list())
}
```

##### Insert
```
import jakarta.persistence.EntityManager;
import org.hibernate.Session;

@Autowired
private EntityManager entityManager;

@Transactional
private main(){
   Session session = entityManager.unwrap(Session.class);
   String query = "INSERT INTO users(id, name) VALUES (0, 'Jane')";
   session.createNativeQuery(query).executeUpdate();
}
```

### JSON

Use nativeQuery and use `@Type(type = "jsonb")` as entity property

https://prateek-ashtikar512.medium.com/how-to-handle-json-in-postgresql-5e2745d5324

Search using postgresql functions
https://github.com/starnowski/posjsonhelper

## Generate schema from configuration

Hibernate can generate table DDL from Entity.

[Property](https://docs.spring.io/spring-boot/how-to/data-initialization.html#howto.data-initialization.using-hibernate) is `hibernate.hbm2ddl.auto` (aliased in [Spring](https://docs.spring.io/spring-boot/reference/data/sql.html) `spring.jpa.hibernate.ddl-auto`) :
- none
- validate
- update
- create
- create-drop

Some values are not advisable, see [doc](https://vladmihalcea.com/hibernate-hbm2ddl-auto-schema/).


## Log
https://www.baeldung.com/hibernate-logging-levels

Logging emitters:
- bind parameters: `org.hibernate.orm.jdbc.bind` 
- extract value from db: `org.hibernate.orm.jdbc.extract` 

[Full list here](https://docs.jboss.org/hibernate/orm/6.1/logging/logging.html=


### Logback
Log:
- queries : `<logger name="org.hibernate.SQL" level="DEBUG" />`
- binding parameters: `<logger name="org.hibernate.orm.jdbc.bind" level="TRACE" />`

Or check [this](https://thorben-janssen.com/hibernate-logging-guide) (but add format)

### Applications.properties

[Tutorial](https://www.baeldung.com/sql-logging-spring-boot)

```
spring.jpa.properties.hibernate.format_sql=true
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE
logging.level.org.hibernate.orm.jdbc.bind=TRACE
```

You'll get

```text
org.hibernate.SQL -
    select
        projet_de_texte_id
    from
        acl.surveillant_d_activites
    where
        redacteurs::varchar like ?
org.hibernate.orm.jdbc.bind              : binding parameter (1:VARCHAR) <- [%anonyme%]
```

JSONB values are not included, instead you get the instance name (`$CLASS_NAME@$IDENTIFIER`)

To get them, add to `applications.properties`

```text
logging.level.org.postgresql=TRACE
```

### Library

```
        <dependency>
            <groupId>com.github.gavlyukovskiy</groupId>
            <artifactId>datasource-proxy-spring-boot-starter</artifactId>
            <version>1.9.1</version>
        </dependency>
```

And in `application.properties` 
```
logging.level.net.ttddyy.dsproxy.listener=debug
```

Full doc [here](http://jdbc-observations.github.io/datasource-proxy/docs/snapshot/user-guide)

## Code

https://www.baeldung.com/spring-boot-hibernate

## Exceptions

https://www.baeldung.com/hibernate-exceptions