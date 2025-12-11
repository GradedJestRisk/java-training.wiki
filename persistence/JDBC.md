# JDBC

JDBC = Java Database Connectivity

> JDBC is an application programming interface (API) for the Java programming language which defines how a client may access a database.  It is part of the Java Standard Edition platform, from Oracle Corporation. It provides methods to query and update data in a database, and is oriented toward relational databases. 
 
[WP](https://en.wikipedia.org/wiki/Java_Database_Connectivity)

Part of [JSE](../ecosystem/Ecosystem.md#standard-edition---jse)

## What

If you don't want to create objects using an ORM framework (JPA/Hibernate), you can use JDBC.

> You should use JDBC instead of an Entity Manager. Under the hood, JPA uses JDBC but it requires defined entities to work. JDBC allows you to manage the connection and run raw SQL queries.

[SO](https://stackoverflow.com/questions/58862754/how-to-run-a-native-sql-query-in-spring-without-an-entity-and-a-jpa-repository)


You will have to do the job all by yourself :
- store the database client parameters in a datasource `new PGSimpleDataSource("jdbc:postgresql://localhost:5432/bird_encyclopedia?user=dbadmin&password=my-secret-password";`
- instantiate a connexion, eg. `dataSource.getConnection();`;
- create the query body, which is text, eg. `prepareStatement("SELECT id FROM users WHERE name=?");`
- bind the parameters, eg. `statement.setString(1, "Jane");`.
- send the query to the database, eg. `connexion.executeQuery(query)`
- fetch the results, eg. `while (resultSet.next()) { rs.getLong("id") }` 

You can use JDBC to implement [Data Access Object](https://www.baeldung.com/java-dao-pattern) (DAO), also named repository in DDD/Clean Architecture.

## Configure the client

You will have to import a driver as a dependency, like [org.postgresql/postgresql](https://mvnrepository.com/artifact/org.postgresql/postgresql).

Note that imports are not related to the driver, only the database URL may hint you about it. 

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

Connection con = DriverManager.getConnection("jdbc:postgresql://localhost:5432/database", user, password);
```

## Read rows from table without filter

You'll use `Statement` type.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

Connection con = DriverManager.getConnection("jdbc:postgresql://localhost:5432/database", user, password);

Statement st = con.createStatement();
String query = "SELECT id, value FROM foo LIMIT 2";
ResultSet rs = st.executeQuery(query);

while (rs.next()) {
    System.out.println("result: " + rs.getString("id") + " - " + rs.getString("value"));
}
```

## Read rows from table with filter

You'll use `PreparedStatement` type.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

Connection connexion = DriverManager.getConnection("jdbc:postgresql://localhost:5432/database", user, password);

String query = "SELECT id FROM users WHERE name=?";
PreparedStatement statement = connexion.prepareStatement(query);
statement.setString(1, "Jane");

ResultSet resultSet= st.executeQuery(query);

while (resultSet.next()) {
    String id = resultSet.getString("id");
    System.out.println("id is " + id);
}
```

## Add rows to a table

https://www.sohamkamani.com/java/jdbc-postgresql/?utm_content=cmp-true#inserting-data

## Update rows in a table

https://www.sohamkamani.com/java/jdbc-postgresql/?utm_content=cmp-true#updating-data

## Delete rows in a table

https://www.sohamkamani.com/java/jdbc-postgresql/?utm_content=cmp-true#deleting-data

## Postgresql-related doc

The [official documentation](https://jdbc.postgresql.org/documentation/) contains plenty of code samples !

This [tutorial](https://www.sohamkamani.com/java/jdbc-postgresql/?utm_content=cmp-true) is good also.

## In Spring boot

Use `org.springframework.jdbc.core.JdbcTemplate` to do the job easier.

Eg, to insert a single row
```java
@Autowired JdbcTemplate jdbcTemplate;

List<Object[]> splitUpNames
jdbcTemplate.batchUpdate("INSERT INTO customers(first_name, last_name) VALUES (?,?)", splitUpNames);

jdbcTemplate.query(
     "SELECT id, first_name, last_name FROM customers WHERE first_name = ?",
     (rs, rowNum) -> new Customer(rs.getLong("id"), rs.getString("first_name"), rs.getString("last_name")
     ), "Josh")
    .forEach(customer -> log.info(customer.toString())
);

```


[Doc](https://spring.io/guides/gs/relational-data-access#_store_and_retrieve_data)