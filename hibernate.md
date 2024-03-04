# Hibernate

## Log
https://www.baeldung.com/hibernate-logging-levels

Log:
- queries : `<logger name="org.hibernate.SQL" level="DEBUG" />`
- binding parameters: `<logger name="org.hibernate.orm.jdbc.bind" level="TRACE" />`

## Native query (HQL ?)

@Modifying when anything other than SELECT
Clear the cache after query execution.

You can do it yourself 
```java
@Autowired
private EntityManager entityManager;
entityManager.clear();
```

Operators
* equality: `name = :name`
* IN: `name IN (:names)`
* date: `creation_date < :date`

