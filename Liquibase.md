# Liquibase






## Basics

### Migrate

```shell
cd src/main/resources
export MIGRATION_DIRECTORY=db/changelog
export DATABASE_URL="jdbc:postgresql://localhost:5432/database"

liquibase \
    --log-level=FINE \
    --username=admin --password=passwd \
    --changelog-file=$MIGRATION_DIRECTORY/db.changelog-master.yaml \
    --url=$DATABASE_URL \
    update
```

### Validate

```shell
cd src/main/resources
export MIGRATION_DIRECTORY=db/changelog
export DATABASE_URL="jdbc:postgresql://localhost:5432/database"

liquibase validate \
  --changelog-file="$MIGRATION_DIRECTORY/db.changelog-master.yml" \
  --url=$DATABASE_URL
```

### Checksums

Check
```shell
cd src/main/resources
export MIGRATION_DIRECTORY=db/changelog
export DATABASE_URL="jdbc:postgresql://localhost:5432/database"
export CHANGESET=<FILE>::<ID>::<AUTHOR>

liquibase calculate-checksum \
  --changelog-file="$MIGRATION_DIRECTORY/db.changelog-master.yml"  \
  --changeset-identifier="$MIGRATION_DIRECTORY/$CHANGESET" \
  --url=$DATABASE_URL"
```

Fix
https://docs.liquibase.com/concepts/changelogs/changeset-checksums.html


## Logging

Levels:
- SEVERE (least verbose): Show serious failures that may prevent program execution.
- WARNING: Show potential problems for program execution.
- INFO: Show informational messages.
- FINE (most verbose; formerly DEBUG): Show tracing information of program execution and minor failures.
- OFF: Hide all log messages.

In CLI, use `--log-level=FINE`

In spring, use `application.yml` 
```yaml
logging:
  level:
    "liquibase" : fine
```

Logback
```xml
<logger name="org.liquibase" level="FINE">
    <appender-ref ref="CONSOLE"/>
</logger>
```

## Integrate

### With Gradle

Use `liquibase` [plugin](https://github.com/liquibase/liquibase-gradle-plugin/blob/master/doc/usage.md).

> The plugin creates a task for each Liquibase command.
> An activity is a more high level, broad category, and can be used to run the same command in different ways

If you use Spring, maybe store these properties in `application.yml` rather than in `build.gradle`...
```text
apply plugin: 'liquibase'
dependencies {
  classpath 'org.liquibase:liquibase-gradle-plugin'
}
liquibase {
  activities {
     main {
        changeLogFile System.getenv("DB_MIGRATION_PATH")
        url System.getenv("DB_CONNECTION_STRING")
        username System.getenv("DB_USERNAME")
        password System.getenv("DB_PASSWORD")
      }
 }
```

Execute
```shell
./gradlew update
```

To execute before run, define a dependency
```text
bootRun dependsOn update
```

To execute before tests, define a dependency
```text
test dependsOn update
```

https://stackoverflow.com/questions/33179649/gradle-how-do-i-run-my-liquibase-changesets-as-part-of-my-normal-build-process

### With Spring Boot
https://reflectoring.io/database-migration-spring-boot-liquibase/


> Spring Boot 
> - uses the primary DataSource to run Liquibase
> - runs Liquibase database migrations on application startup
> - use a changelog in path `db/migration/db.changelog-master.yaml`

`spring.liquibase` [properties](https://reflectoring.io/database-migration-spring-boot-liquibase/#configuring-liquibase-in-spring-boot)
```yaml
spring:
  liquibase:
    changeLog: "classpath:db/migration/my-master-change-log.json"

logging:
  level:
    "liquibase" : info
```


#### Trigger migration on spring application startup

https://docs.spring.io/spring-boot/how-to/data-initialization.html#howto.data-initialization.migration-tool.liquibase
> When you add the org.liquibase:liquibase-core to your classpath, database migrations run by default for both during application startup and before your tests run.

> This behavior can be customized by using the spring.liquibase.enabled property, setting different values in the main and test configurations.

```yaml
spring:
  liquibase:
    change-log: classpath:/db/changelog/db.changelog-master.yaml
    enabled: true
```

You can ask Liquibase to drop the database before starting application using `liquibase.drop-first: true`

Default configuration
https://docs.spring.io/spring-boot/appendix/application-properties/index.html#application-properties.data-migration.spring.liquibase.change-log


### With any Java application

https://contribute.liquibase.com/extensions-integrations/integration-guides/embedding-liquibase/


Changelog path omits prefix `src/java/resources`

Execute migration from Java code
```java
    Connection connection =
        DriverManager.getConnection(
            properties.getProperty("url"),
            properties.getProperty("username"),
            properties.getProperty("password"));

    connection.prepareStatement(String.format("SET search_path TO '%s'", "public")).execute();

    Database database =
        DatabaseFactory.getInstance()
            .findCorrectDatabaseImplementation(new JdbcConnection(connection));
    
    database.setDefaultSchemaName("public");

    Liquibase liquibase =
        new Liquibase(
            "db/changelog/db.changelog-master.yml", new ClassLoaderResourceAccessor(), database);

    liquibase.update(new Contexts(), new LabelExpression());
```

https://github.com/eriklumme/liquibase-from-java/tree/master
