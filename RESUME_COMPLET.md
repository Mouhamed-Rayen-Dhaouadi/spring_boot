# Résumé complet : Architecture des SI (Spring Boot)

Ce résumé **relie les 15 cours**. Pour le détail et les exemples, ouvre le cours indiqué entre parenthèses.

## 1. La grande image : le voyage d'une requête
Tout le module tient dans ce schéma. Chaque cours explique **une case**.

```
 Client (Postman, Swagger, Angular)
    │  HTTP + JSON                                   (cours 9)
    ▼
 ┌──────────────────────────────────────────────┐
 │ CONTROLLER  @RestController                  │   reçoit, transmet, répond      (cours 9)
 │   + DTO / @Valid                             │   filtre et vérifie les données (cours 10)
 └──────────────┬───────────────────────────────┘
                │ appelle l'INTERFACE IXxxService   (DI : cours 3, SOLID D : cours 11)
                ▼
 ┌──────────────────────────────────────────────┐
 │ SERVICE  @Service  (XxxServiceImpl)          │   règles métier                 (cours 1)
 │   + @Transactional, affectations             │   relier les objets             (cours 8)
 │   + @Scheduled                               │   tâches automatiques           (cours 14)
 └──────────────┬───────────────────────────────┘
                │
                ▼
 ┌──────────────────────────────────────────────┐
 │ REPOSITORY  extends JpaRepository            │   CRUD + Keywords               (cours 6)
 │   + @Query (JPQL)                            │   requêtes complexes            (cours 7)
 └──────────────┬───────────────────────────────┘
                │ Spring Data JPA → JPA → Hibernate → SQL
                ▼
 ┌──────────────────────────────────────────────┐
 │ BASE MySQL : tables créées depuis les @Entity│   entités                       (cours 4)
 │   clés étrangères, tables de jointure        │   relations                     (cours 5)
 └──────────────────────────────────────────────┘

 Autour de tout ça :
   - Spring Boot + Maven crée et lance le projet               (cours 2)
   - Le conteneur IoC crée les beans et les injecte            (cours 3)
   - L'AOP ajoute logs / temps / erreurs partout, par proxy    (cours 15)
   - SOLID et les Design Patterns rendent le code propre       (cours 11, 12)
   - Sonar, JaCoCo, JMeter mesurent la qualité                 (cours 13)
```

## 2. Chaque cours en quelques lignes

### Cours 1 : architecture
- **SI** ≠ informatique (l'informatique n'est que l'outil).
- Styles : **monolithe** (1 projet, 1 base, c'est AutoLoc), **microservices** (chacun sa base, plus une API Gateway), **SOA** (bus central ESB), **événementiel**.
- Style = la ville, **patron** = le bâtiment.
- **Couches** : Controller → Service → Repository → BD. Chacune ne parle qu'à celle du dessous.
- **Framework** = il appelle ton code (principe Hollywood = IoC).

### Cours 2 : Spring Boot et Maven
- Spring Boot = **configuration simplifiée + Tomcat embarqué + starters**.
- Maven = build et dépendances, configuré par le **`pom.xml`**. Identité : **groupId, artifactId, version**.
- Repository **local** (`~/.m2`) d'abord, puis **Maven Central**.
- Cycle : validate → compile → test → **package** → verify → install → deploy.
- `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan` (le package **et ses sous-packages**).
- `ddl-auto=update` : Hibernate crée les tables et garde les données.

### Cours 3 : IoC et DI
- **IoC** = le principe : Spring crée les objets à ta place. **DI** = la technique : Spring les injecte.
- **Bean** = un objet géré par le conteneur (`ApplicationContext`).
- Annotations : `@Component`, `@Service`, `@Repository`, `@Controller`/`@RestController`.
- 3 injections : **constructeur** ✅ (`@AllArgsConstructor`), setter, champ (`@Autowired`, déconseillé).
- On injecte une **interface**. 2 implémentations → `@Primary` ou `@Qualifier`.
- Scope par défaut : **singleton**.

### Cours 4 : entités JPA
- Classe = table, objet = ligne, attribut = colonne.
- **ORM** = l'idée, **JPA** = la norme (annotations et règles), **Hibernate** = l'implémentation.
- Obligatoires : `@Entity`, `@Id`. Puis `@GeneratedValue(strategy = IDENTITY)`, `@Column`, `@Enumerated(STRING)`, `@Temporal`, `@Transient`.
- Lombok : `@Getter @Setter @NoArgsConstructor @AllArgsConstructor`. Évite `@Data` sur une entité avec des relations.

### Cours 5 : relations
- `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`. Uni = un côté connaît l'autre, bi = les deux.
- **Parent** = la clé étrangère, **sans `mappedBy`**. **Fils** = **avec `mappedBy`**.
- OneToMany/ManyToOne : `mappedBy` **toujours sur `@OneToMany`**, le parent est le `@ManyToOne`.
- ManyToMany → table de jointure. OneToMany **uni** → table de jointure aussi.
- Cascade : rien par défaut. **…ToOne = EAGER, …ToMany = LAZY**.

### Cours 6 : Repository et Keywords
- `interface XxxRepository extends JpaRepository<Entite, TypeId> { }` suffit pour le CRUD.
- Hiérarchie : Repository → CrudRepository → PagingAndSortingRepository → JpaRepository.
- `save()` = ajouter **ou** modifier. `findById()` renvoie un `Optional`.
- Keywords : `findBy` + Attribut + Keyword (`And`, `LessThan`, `Between`, `Containing`, `OrderBy…`). À travers une relation : `findByAgenceVille`.
- Le repository est **généré par Spring**. Le service, **c'est toi qui l'écris**.

### Cours 7 : JPQL
- `@Query("SELECT v FROM Vehicule v WHERE v.prixParJour < :prix")` : les **noms Java**, pas les tables.
- Paramètres : `:nom` + `@Param`, ou `?1`. Jointure : `JOIN v.agence a`.
- UPDATE / DELETE → `@Modifying` + `@Transactional`. Vrai SQL → `nativeQuery = true`.

### Cours 8 : affectation
- Toujours **sur le parent**. Sinon : pas d'erreur, mais rien en base.
- 4 étapes : `findById` des 2 objets → trouver le parent → `set` / `add` / `remove` → `@Transactional`.
- Un objet seul → `set(x)` / `set(null)`. Une liste → `add(x)` / `remove(x)`.
- `@Transactional` = tout ou rien, et les objets lus sont enregistrés tout seuls. Un objet **nouveau** → `save()`.

### Cours 9 : REST et Swagger
- GET = lire, POST = créer, PUT = modifier, DELETE = supprimer.
- `@RestController`, `@RequestMapping`, `@GetMapping`…, `@PathVariable` (dans l'URL), `@RequestParam` (après `?`), `@RequestBody` (le JSON).
- Le contrôleur injecte **l'interface** du service. Le code qui tourne est celui de l'Impl (polymorphisme).
- Boucle infinie en bidirectionnel → `@JsonIgnore` côté fils.
- Swagger : `springdoc-openapi-starter-webmvc-ui`, puis `/swagger-ui/index.html`.

### Cours 10 : DTO et validation
- **DTO** = une classe simple, sans `@Entity` : elle cache des champs, évite la boucle et sépare l'API de la base.
- **MapStruct** : `@Mapper(componentModel = "spring")`, avec `toDto` / `toEntity`.
- Validation : `starter-validation` + `@NotBlank`, `@Size`, `@Email`, `@Min`… + **`@Valid`** → sinon 400.
- `@NotNull` < `@NotEmpty` < `@NotBlank`. `@RestControllerAdvice` gère les erreurs pour tous les contrôleurs.

### Cours 11 : SOLID
- **S** une classe = un travail. **O** ajouter sans modifier. **L** la fille remplace la mère. **I** des petites interfaces. **D** dépendre d'une interface.
- DIP (le principe) ≠ DI (la technique de Spring).

### Cours 12 : Design Patterns
- **Création** : Singleton (un seul objet = les beans), Factory (une usine = `BeanFactory`).
- **Structure** : Decorator (ajouter en emballant), Proxy (un intermédiaire = `@Transactional`, AOP).
- **Comportement** : Strategy (choisir un algorithme), Observer (prévenir les abonnés).

### Cours 13 : qualité
- Bug, Vulnérabilité, Security Hotspot, Code Smell.
- SonarLint (IDE), SonarQube (serveur), JaCoCo (couverture), JMeter (performance).
- Complexité cyclomatique = décisions **+ 1**. Cognitive = difficulté de lecture. Dette technique = temps pour tout corriger. Quality Gate = conditions minimales.

### Cours 14 : Scheduler
- `@EnableScheduling` + `@Scheduled` sur une méthode `void` sans paramètre.
- `fixedRate` (entre deux débuts), `fixedDelay` (après la fin), `cron`.
- Cron Spring = **6 champs** : **seconde** minute heure jour mois jourSemaine. `0 0 8 * * *` = tous les jours à 8 h.

### Cours 15 : AOP
- Problème : **tangling** + **scattering**.
- **Aspect = Pointcut (où) + Advice (quoi et quand)**. Join point = l'exécution d'une méthode.
- `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, `@Around` (+ `proceed()`).
- `execution(* tn.esprit.autoloc.services.*.*(..))`. `@Aspect` + `@Component` + `@EnableAspectJAutoProxy`.
- Spring AOP = un proxy au runtime.

# PARTIE PRATIQUE : le projet type de l'examen

## 3. La recette complète, dans l'ordre
Exemple : **Agence** (1) ↔ (N) **Vehicule**, en bidirectionnel.

**Étape 1 : créer le projet** (cours 2). Sur start.spring.io : Maven, Java 17, les dépendances Spring Web, Spring Data JPA, MySQL Driver, Lombok. Puis `application.properties` :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/autolocdb?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8089
server.servlet.context-path=/autoloc
```

**Étape 2 : les entités** (cours 4 et 5)

```java
@Entity
@Getter @Setter @NoArgsConstructor @AllArgsConstructor
public class Agence {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idAgence;
    private String nom;
    private String ville;

    @OneToMany(mappedBy = "agence")          // FILS
    @JsonIgnore                              // évite la boucle infinie (cours 9)
    private Set<Vehicule> vehicules;
}

@Entity
@Getter @Setter @NoArgsConstructor @AllArgsConstructor
public class Vehicule {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idVehicule;
    private String marque;
    private float prixParJour;
    @Enumerated(EnumType.STRING)
    private TypeCarburant carburant;

    @ManyToOne                               // PARENT : clé étrangère agence_id_agence
    private Agence agence;
}

public enum TypeCarburant { ESSENCE, DIESEL, ELECTRIQUE }
```

**Étape 3 : les repositories** (cours 6 et 7)

```java
public interface AgenceRepository extends JpaRepository<Agence, Long> { }

public interface VehiculeRepository extends JpaRepository<Vehicule, Long> {
    List<Vehicule> findByAgenceVille(String ville);                         // keyword
    @Query("SELECT v FROM Vehicule v WHERE v.prixParJour < :max")
    List<Vehicule> pasChers(@Param("max") float max);                       // JPQL
}
```

**Étape 4 : le service** (cours 3, 6 et 8)

```java
public interface IVehiculeService {
    Vehicule ajouter(Vehicule v);
    Vehicule modifier(Vehicule v);
    void supprimer(Long id);
    Vehicule trouverParId(Long id);
    List<Vehicule> listerTous();
    void affecterVehiculeAAgence(Long idVehicule, Long idAgence);
    void desaffecterVehicule(Long idVehicule);
}

@Service
@AllArgsConstructor
public class VehiculeServiceImpl implements IVehiculeService {
    private VehiculeRepository vehiculeRepository;
    private AgenceRepository agenceRepository;

    public Vehicule ajouter(Vehicule v)   { return vehiculeRepository.save(v); }
    public Vehicule modifier(Vehicule v)  { return vehiculeRepository.save(v); }
    public void supprimer(Long id)        { vehiculeRepository.deleteById(id); }
    public Vehicule trouverParId(Long id) { return vehiculeRepository.findById(id).orElse(null); }
    public List<Vehicule> listerTous()    { return vehiculeRepository.findAll(); }

    @Transactional
    public void affecterVehiculeAAgence(Long idVehicule, Long idAgence) {
        Vehicule v = vehiculeRepository.findById(idVehicule).get();
        Agence a = agenceRepository.findById(idAgence).get();
        v.setAgence(a);                                   // sur le PARENT
    }

    @Transactional
    public void desaffecterVehicule(Long idVehicule) {
        Vehicule v = vehiculeRepository.findById(idVehicule).get();
        v.setAgence(null);
    }
}
```

**Étape 5 : le contrôleur** (cours 9)

```java
@RestController
@RequestMapping("/vehicule")
@AllArgsConstructor
public class VehiculeRestController {
    private IVehiculeService vehiculeService;

    @PostMapping                public Vehicule add(@RequestBody Vehicule v)    { return vehiculeService.ajouter(v); }
    @PutMapping                 public Vehicule update(@RequestBody Vehicule v) { return vehiculeService.modifier(v); }
    @DeleteMapping("/{id}")     public void delete(@PathVariable Long id)       { vehiculeService.supprimer(id); }
    @GetMapping("/{id}")        public Vehicule get(@PathVariable Long id)      { return vehiculeService.trouverParId(id); }
    @GetMapping("/all")         public List<Vehicule> all()                     { return vehiculeService.listerTous(); }

    @PutMapping("/{idV}/agence/{idA}")
    public void affecter(@PathVariable Long idV, @PathVariable Long idA) {
        vehiculeService.affecterVehiculeAAgence(idV, idA);
    }
    @PutMapping("/{idV}/desaffecter")
    public void desaffecter(@PathVariable Long idV) {
        vehiculeService.desaffecterVehicule(idV);
    }
}
```

**Étape 6 : les extras souvent demandés**

```java
// Swagger (cours 9) : dépendance springdoc-openapi-starter-webmvc-ui
//   → http://localhost:8089/autoloc/swagger-ui/index.html

// Scheduler (cours 14) : @EnableScheduling sur la classe principale, puis dans un service :
@Scheduled(cron = "*/30 * * * * *")
public void afficherNombre() { log.info("Véhicules : {}", vehiculeRepository.count()); }

// AOP (cours 15) : dépendance spring-boot-starter-aop (Spring Boot 3) / spring-boot-starter-aspectj (Spring Boot 4)
@Aspect @Component @Slf4j
public class LoggingAspect {
    @Before("execution(* tn.esprit.autoloc.services.*.*(..))")
    public void avant(JoinPoint jp) { log.info("Début : {}", jp.getSignature().getName()); }
}
```

## 4. Les erreurs fréquentes et leur cause
| Ce que tu vois | La cause | Cours |
|---|---|---|
| `Communications link failure` | MySQL n'est pas démarré | 2 |
| `Port 8089 was already in use` | L'application tourne déjà | 2 |
| Un service ou contrôleur « introuvable » au démarrage | La classe est hors du package de la classe principale | 2 |
| `NullPointerException` sur le repository ou le service | Pas de `@AllArgsConstructor` (rien n'est injecté) | 3 |
| `NoUniqueBeanDefinitionException` | 2 implémentations : `@Primary` ou `@Qualifier` | 3 |
| La lecture d'une entité plante | Pas de constructeur vide (`@NoArgsConstructor`) | 4 |
| `No property 'x' found for type` | Mauvais nom d'attribut dans un keyword | 6 |
| `Vehicule is not mapped` | JPQL écrit avec le nom de la table | 7 |
| `TransactionRequiredException` | UPDATE/DELETE sans `@Modifying` + `@Transactional` | 7 |
| L'affectation ne change rien en base | `set`/`add` fait sur le fils au lieu du parent | 8 |
| `NoSuchElementException` | `.get()` sur un `Optional` vide (l'id n'existe pas) | 8 |
| `StackOverflowError` sur un GET | Boucle infinie en bidirectionnel : `@JsonIgnore` côté fils | 9 |
| Erreur 405 | Mauvais verbe HTTP | 9 |
| La validation ne marche pas | Il manque `@Valid` ou la dépendance `starter-validation` | 10 |
| La tâche planifiée ne se lance pas | Il manque `@EnableScheduling` | 14 |
| La tâche tourne chaque seconde | `*` au lieu de `0` dans le champ des secondes | 14 |
| L'aspect ne se déclenche jamais | Pas de `@Component`, ou faute dans le package du pointcut | 15 |
| Les méthodes renvoient `null` avec `@Around` | Oubli de `return pjp.proceed()` | 15 |

# PARTIE THÉORIE : comparer et réviser

## 5. Les comparaisons à connaître
| A | B | La différence |
|---|---|---|
| **IoC** | **DI** | Le principe / la technique |
| **DI** | **DIP** (SOLID) | La technique de Spring / le principe « dépendre d'une interface » |
| **JPA** | **Hibernate** | La norme / l'implémentation |
| **Style** | **Patron** d'architecture | La ville / le bâtiment |
| **Patron d'architecture** | **Design pattern** | Toute l'application / quelques classes |
| **Monolithe** | **Microservices** | 1 projet et 1 base / des services indépendants, chacun sa base |
| **Bibliothèque** | **Framework** | Tu l'appelles / il t'appelle |
| **Unidirectionnel** | **Bidirectionnel** | Un côté connaît l'autre / les deux, avec `mappedBy` |
| **Parent** | **Fils** | Clé étrangère, sans `mappedBy` / avec `mappedBy` |
| **EAGER** | **LAZY** | Chargé tout de suite (…ToOne) / à la demande (…ToMany) |
| **Keywords** | **JPQL** | Requête par le nom de la méthode / requête écrite avec `@Query` |
| **JPQL** | **SQL natif** | Les noms Java / les noms des tables (`nativeQuery = true`) |
| **Repository** | **Service** | Généré par Spring, parle à la base / écrit par toi, règles métier |
| **`@Controller`** | **`@RestController`** | Une page HTML / du JSON |
| **`@PathVariable`** | **`@RequestParam`** | `/vehicule/5` / `/vehicule?marque=Kia` |
| **Entité** | **DTO** | La table, tout / le transport, seulement l'utile |
| **`@NotEmpty`** | **`@NotBlank`** | `"  "` passe / `"  "` est refusé |
| **`fixedRate`** | **`fixedDelay`** | Entre deux débuts / après la fin |
| **Cron Linux** | **Cron Spring** | 5 champs / 6 champs (avec les secondes) |
| **Decorator** | **Proxy** | Ajouter des fonctions / contrôler l'accès |
| **Spring AOP** | **AspectJ** | Proxy au runtime, beans seulement / tissage à la compilation, tout Java |
| **SonarLint** | **SonarQube** | Dans l'IDE, en direct / serveur, tout le projet |
| **Complexité cyclomatique** | **Complexité cognitive** | Le nombre de chemins / la difficulté de lecture |

## 6. Toutes les annotations, rangées par couche
| Où | Annotations |
|---|---|
| **Classe principale** | `@SpringBootApplication`, `@EnableScheduling`, `@EnableAspectJAutoProxy` |
| **Entité** | `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Enumerated`, `@Temporal`, `@Transient` |
| **Relations** | `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`, `mappedBy`, `cascade`, `fetch`, `@JoinColumn`, `@JsonIgnore` |
| **Lombok** | `@Getter`, `@Setter`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@Data`, `@Builder`, `@Slf4j` |
| **Repository** | `@Repository`, `@Query`, `@Param`, `@Modifying` |
| **Service** | `@Service`, `@Transactional`, `@Scheduled` |
| **Injection** | `@Autowired`, `@Primary`, `@Qualifier`, `@Configuration`, `@Bean`, `@Scope` |
| **Contrôleur** | `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PathVariable`, `@RequestParam`, `@RequestBody`, `@Valid` |
| **Erreurs** | `@RestControllerAdvice`, `@ExceptionHandler`, `@ResponseStatus` |
| **Validation** | `@NotNull`, `@NotEmpty`, `@NotBlank`, `@Size`, `@Min`, `@Max`, `@Positive`, `@Email`, `@Past`, `@Future`, `@Pattern` |
| **DTO** | `@Mapper(componentModel = "spring")`, `@Mapping` |
| **Swagger** | `@Tag`, `@Operation` |
| **AOP** | `@Aspect`, `@Component`, `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around` |

## 7. Que faut-il apprendre par cœur ?
| Niveau | Quoi |
|---|---|
| 🔴 **Par cœur** (écrire le code sans aide) | Les annotations des entités et des relations + `mappedBy`, `extends JpaRepository`, `@Service` + `@AllArgsConstructor`, `@RestController` + les mappings, `@PathVariable` / `@RequestBody`, `@Transactional`, `@Query` |
| 🟠 **Comprendre** (l'expliquer avec tes mots) | Les couches, IoC/DI, parent/fils, l'affectation sur le parent, le DTO, SOLID, les patterns, l'AOP |
| 🟢 **Reconnaître** (savoir ce que c'est) | La liste complète des keywords, les codes HTTP, les métriques de qualité, les styles d'architecture |

👉 **Le conseil :** recode **une fois** le projet de la partie 3 **sans regarder**. Après ça, le niveau 🔴 est acquis presque tout seul.

## 8. Questions probables d'examen (avec réponses courtes)
1. **Différence entre IoC et DI ?** L'IoC est le principe (un autre crée les objets), la DI est la technique (Spring les injecte).
2. **Quelle injection est recommandée, et pourquoi ?** Le constructeur : l'attribut peut être `final`, la dépendance est obligatoire, et la classe est facile à tester.
3. **Qu'est-ce qu'un bean ?** Un objet créé et géré par le conteneur Spring.
4. **Différence entre JPA et Hibernate ?** JPA est la norme, Hibernate est son implémentation.
5. **Qui est le parent dans une relation OneToMany/ManyToOne ?** Le côté `@ManyToOne`, qui a la clé étrangère. `mappedBy` va sur le `@OneToMany`.
6. **Pourquoi l'affectation ne marche pas depuis le côté `mappedBy` ?** Hibernate n'enregistre la relation que depuis le parent.
7. **Quel est le fetch par défaut ?** …ToOne = EAGER, …ToMany = LAZY.
8. **Que fait `@Transactional` ?** Tout réussit ou tout est annulé, et les objets lus sont enregistrés automatiquement à la fin.
9. **Les 3 avantages de Spring Boot ?** La configuration simplifiée, le serveur Tomcat embarqué, les starters.
10. **Le cycle de vie Maven ?** validate, compile, test, package, verify, install, deploy.
11. **Pourquoi utiliser un DTO ?** Pour cacher des champs, éviter la boucle infinie et séparer l'API de la base.
12. **Pourquoi `StackOverflowError` sur un GET ?** Une relation bidirectionnelle crée une boucle dans le JSON. Solution : `@JsonIgnore` côté fils, ou un DTO.
13. **Expliquez SOLID.** S une classe = un travail, O ajouter sans modifier, L la fille remplace la mère, I des petites interfaces, D dépendre d'une interface.
14. **Quels patterns Spring utilise-t-il ?** Singleton (les beans), Factory (le conteneur), Proxy (`@Transactional`, AOP).
15. **Complexité cyclomatique de 3 `if` et 1 `for` ?** 4 décisions + 1 = 5.
16. **Différence entre `fixedRate` et `fixedDelay` ?** `fixedRate` compte entre deux débuts, `fixedDelay` compte après la fin.
17. **Que veut dire `0 0 8 * * MON-FRI` ?** Du lundi au vendredi à 8 h 00.
18. **Définissez aspect, pointcut, advice, join point.** Aspect = la classe transversale. Pointcut = où. Advice = quoi et quand. Join point = l'exécution d'une méthode.
19. **Quel advice peut empêcher l'exécution de la méthode ?** `@Around` (s'il n'appelle pas `proceed()`).
20. **Comment Spring AOP fonctionne-t-il ?** Il crée un proxy devant le bean au runtime, sans modifier le code.

---
[Sommaire](README.md) · [Commencer par le cours 1 →](cours/01_Architecture.md)
