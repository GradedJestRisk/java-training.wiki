# JDBC

JDBC = Java Database Connectivity

> JDBC is an application programming interface (API) for the Java programming language which defines how a client may access a database.  It is part of the Java Standard Edition platform, from Oracle Corporation. It provides methods to query and update data in a database, and is oriented toward relational databases. 
 
https://en.wikipedia.org/wiki/Java_Database_Connectivity

Part of [JSE](Ecosystem.md#standard-edition---jse)

## What

You will have to write SQL queries all by yourself :
- query code as text ;
- bind parameter defined separately.


You can then implement Data Access Object (DAO), also named repository in Clean Architecture.
https://www.baeldung.com/java-dao-pattern

## How

You will have to import a driver, like [org.postgresql/postgresql]](https://mvnrepository.com/artifact/org.postgresql/postgresql).
Note that imports are not PG-related !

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

## Postgresql-related doc

The [official documentation](https://jdbc.postgresql.org/documentation/) contains plenty of code samples !

This [tutorial](https://www.sohamkamani.com/java/jdbc-postgresql/?utm_content=cmp-true) is good also.