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


## Make HTTP calls (outgoing)

Use `WebClient`, which use Netty (by default) or Jetty under the hood.

[Source](https://www.baeldung.com/spring-5-webclient)

### Error handling

https://abdelrani.com/blog/the-standard-way-for-handling-error-responses-in-spring-web

### Log calls

[Working application](https://github.com/GradedJestRisk/logging-webclient)

#### URL

Add in logback
```xml
<logger name="org.springframework.web.reactive.function.client.ExchangeFunctions" level="TRACE"/>
```

Headers are mentioned, but not displayed
```text
TRACE o.s.w.r.f.client.ExchangeFunctions - [5b444398] HTTP GET https://httpbin.org/get, headers={masked}
```

#### Include headers

Override exchange strategy to specify `enableLoggingRequestDetails(true)`
```java
WebClient client = WebClient.builder()
        .exchangeStrategies(ExchangeStrategies.builder().codecs(c ->
                c.defaultCodecs().enableLoggingRequestDetails(true)).build()
        )
```

```text
TRACE o.s.w.r.f.client.ExchangeFunctions - [a776e] HTTP GET https://httpbin.org/get, headers=[Accept:"application/json", my-header:"value"]
```

[Source](https://stackoverflow.com/questions/58766550/how-can-i-log-real-http-headers-on-webclient)

#### Netty-specific

https://www.baeldung.com/spring-log-webclient-calls

```xml
<logger name="reactor.netty.http.client" level="DEBUG"/>
```

#### Jetty-specific

