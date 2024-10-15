# Spring Web

## Receive HTTP request

### Expose

Base path and port in `application.yml`
```yaml
server:
  port: 9880
  servlet:
    context-path: /some-base-path
```

### Describe response

```java
@GetMapping("/utilisateurs")
@PreAuthorize("hasAuthority('gndc::utilisateur::administrer')")
@ApiResponse(
    responseCode = "200",
    description = "La récupération de tous les utilisateurs a été effectuée avec succès",
    content =
        @Content(
            array =
                @ArraySchema(
                    schema = @Schema(implementation = UtilisateurAvecPermissionsApi.class)),
            mediaType = "application/json")),
```

### Component

Use-case
```java



@Component
@AllArgsConstructor
public class RecupererTousLesUtilisateurs {

    private final UtilisateurPersistance utilisateurPersistance;
```

domain/use_cases/permission/ProfilUtilisateurPersistance.java
```java
public interface ProfilUtilisateurPersistance {
```

infrastructure/database/profil_utilisateur/ProfilUtilisateurDatabaseJdbc.java
```java
@Component
@AllArgsConstructor
public class ProfilUtilisateurDatabaseJdbc implements ProfilUtilisateurPersistance {
```

### Log

Use `CommonsRequestLoggingFilter` to quickly get logging, including a route filter
https://www.baeldung.com/spring-http-logging


Filter on endpoints
https://stackoverflow.com/questions/35198604/how-to-register-a-filter-to-one-requestmapping-method-only


## Make http calls
WebClient

### Netty
Default

Log calls
https://www.baeldung.com/spring-log-webclient-calls

```xml
<logger name="reactor.netty.http.client" level="DEBUG"/>
```

## Error handling

https://abdelrani.com/blog/the-standard-way-for-handling-error-responses-in-spring-web