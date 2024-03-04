## Describe response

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

## Component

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

