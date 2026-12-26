# Cours 10 : DTO et validation

## Partie A : le DTO

### 1. Le problème
Aujourd'hui, ton contrôleur renvoie **l'entité** directement. Ça pose 3 problèmes :

- tu montres **tout**, même ce qui est privé (un mot de passe, un prix d'achat…) ;
- tu as la **boucle infinie** des relations (cours 9) ;
- si tu changes l'entité (la base), **l'API change aussi**, et les applications clientes (Angular…) cassent.

### 2. La solution : le DTO
Le **DTO** (Data Transfer Object) est une **petite classe simple**, faite **seulement pour transporter** les données entre l'API et le client. Elle **n'a pas `@Entity`**.

👉 L'image : l'**entité**, c'est ton **dossier complet** à la mairie. Le **DTO**, c'est la **photocopie** avec seulement les infos utiles.

```java
// L'ENTITÉ (la base) : tout
@Entity
public class Client {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idClient;
    private String nom;
    private String email;
    private String motDePasse;          // ⚠️ ne doit jamais sortir
    @OneToMany(mappedBy = "client")
    private List<Reservation> reservations;
}

// LE DTO (l'API) : seulement l'utile
@Getter @Setter @NoArgsConstructor @AllArgsConstructor
public class ClientDTO {
    private Long idClient;
    private String nom;
    private String email;               // pas de mot de passe, pas de relation → pas de boucle
}
```

### 3. Convertir l'un en l'autre (le « mapping »)
**a) À la main :**

```java
public ClientDTO toDto(Client c) {
    return new ClientDTO(c.getIdClient(), c.getNom(), c.getEmail());
}
```

C'est long quand il y a beaucoup d'attributs.

**b) Avec MapStruct (la méthode du cours) :** tu écris **seulement l'interface**, et MapStruct **génère le code** à la compilation.

```java
@Mapper(componentModel = "spring")      // "spring" : le mapper devient un bean injectable
public interface ClientMapper {
    ClientDTO toDto(Client client);     // entité → DTO
    Client toEntity(ClientDTO dto);     // DTO → entité

    // si les noms des attributs sont différents :
    @Mapping(source = "nom", target = "nomComplet")
    ClientResumeDTO toResume(Client client);
}
```

👉 MapStruct copie **automatiquement les attributs qui ont le même nom**. `@Mapping` sert pour ceux qui ont un nom différent.

**c) Où est-ce qu'on l'utilise ?** Dans le **service** :

```java
@Service
@AllArgsConstructor
public class ClientServiceImpl implements IClientService {
    private ClientRepository clientRepository;
    private ClientMapper clientMapper;                       // injecté (c'est un bean)

    public ClientDTO ajouter(ClientDTO dto) {
        Client c = clientMapper.toEntity(dto);               // DTO → entité
        return clientMapper.toDto(clientRepository.save(c)); // entité → DTO
    }
}
```

```
Client ⇄ JSON ⇄ [ClientDTO] ⇄ Controller ⇄ Service (mapper) ⇄ [Client entité] ⇄ Repository ⇄ BD
```

## Partie B : la validation

### 1. Le problème
Le client peut envoyer n'importe quoi : un nom vide, un email faux, un prix négatif… Il faut **refuser** ces données **avant** de les enregistrer.

### 2. La solution : Bean Validation
**1. Ajoute la dépendance :** `spring-boot-starter-validation`.

**2. Mets les règles sur les attributs** (dans le DTO ou l'entité) :

```java
public class ClientDTO {
    @NotBlank(message = "Le nom est obligatoire")
    @Size(min = 2, max = 50)
    private String nom;

    @Email(message = "Email invalide")
    @NotBlank
    private String email;

    @Min(18) @Max(99)
    private int age;

    @Past                                    // date dans le passé
    private LocalDate dateNaissance;

    @Pattern(regexp = "\\d{8}", message = "Le téléphone doit avoir 8 chiffres")
    private String telephone;
}
```

**3. Active la vérification avec `@Valid` dans le contrôleur :**

```java
@PostMapping
public ClientDTO add(@Valid @RequestBody ClientDTO dto) {   // sans @Valid, AUCUNE vérification
    return clientService.ajouter(dto);
}
```

Si une règle n'est pas respectée, Spring **refuse la requête** et répond **400 Bad Request**.

### 3. Les annotations à connaître
| Annotation | Vérifie que… |
|---|---|
| `@NotNull` | ce n'est pas `null` |
| `@NotEmpty` | ce n'est ni `null` ni vide (`""`, liste vide) |
| `@NotBlank` | ce n'est ni `null`, ni vide, ni **que des espaces** (pour les String) |
| `@Size(min, max)` | la longueur est entre min et max |
| `@Min` / `@Max` | la valeur est entre deux bornes (nombres) |
| `@Positive` / `@Negative` | la valeur est > 0 / < 0 |
| `@Email` | c'est un email valide |
| `@Past` / `@Future` | la date est passée / future |
| `@Pattern(regexp)` | le texte respecte une expression régulière |

⚠️ Piège d'examen : `"   "` (des espaces) passe `@NotNull` et `@NotEmpty`, mais **pas `@NotBlank`**.

### 4. Renvoyer un message d'erreur propre
Par défaut, l'erreur 400 est peu lisible. Une classe `@RestControllerAdvice` **attrape les erreurs** de tous les contrôleurs :

```java
@RestControllerAdvice                                   // s'applique à TOUS les contrôleurs
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)   // erreur levée par @Valid
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> erreursValidation(MethodArgumentNotValidException ex) {
        Map<String, String> erreurs = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(e -> erreurs.put(e.getField(), e.getDefaultMessage()));
        return erreurs;      // { "nom": "Le nom est obligatoire", "email": "Email invalide" }
    }
}
```

> 💡 **À savoir**
> Le DTO règle **deux problèmes d'un coup** : la sécurité (on cache des champs) **et** la boucle infinie (le DTO n'a pas de relation bidirectionnelle). C'est plus propre que `@JsonIgnore`.
> **Lombok et MapStruct ensemble** : MapStruct a besoin des getters et setters générés par Lombok. Si le mapper génère des objets **vides**, il manque souvent `lombok-mapstruct-binding` dans le `pom.xml`.
> Mets les règles de validation **sur le DTO** : c'est lui qui reçoit les données venues de l'extérieur.

## ✅ À retenir
1. **DTO** = une classe simple, sans `@Entity`, pour **transporter** seulement les données utiles.
2. Il sert à **cacher** des champs, **éviter la boucle** et **séparer** l'API de la base.
3. **MapStruct** : `@Mapper(componentModel = "spring")`, avec `toDto` et `toEntity`. `@Mapping` quand les noms diffèrent.
4. Validation : la dépendance `starter-validation` + les annotations + **`@Valid`** dans le contrôleur → sinon **400**.
5. `@NotNull` < `@NotEmpty` < `@NotBlank`.
6. `@RestControllerAdvice` + `@ExceptionHandler` = gérer les erreurs pour tous les contrôleurs.

## 🧠 Petit test
1. Pourquoi ne pas renvoyer directement l'entité `Client` dans l'API ?
2. Tu as mis `@NotBlank` sur `nom`, mais un nom vide passe quand même. Qu'est-ce qui manque ?
3. Que donne `@NotEmpty` sur `"   "` ? Et `@NotBlank` ?

### Réponses
1. On montrerait le mot de passe, on risque la boucle infinie, et l'API changerait à chaque modification de la base.
2. Il manque `@Valid` devant `@RequestBody` dans le contrôleur (ou la dépendance `spring-boot-starter-validation`).
3. `@NotEmpty` accepte (la chaîne n'est pas vide), `@NotBlank` refuse (elle ne contient que des espaces).

---
[← Cours précédent](09_API_REST_et_Swagger.md) · [Sommaire](../README.md) · [Cours suivant →](11_SOLID.md)
