# Cours 9 : API REST, contrôleur et Swagger

## 1. Le contrôleur
Le **contrôleur**, c'est la **porte d'entrée** de l'application. C'est le **serveur du restaurant** :

1. il **reçoit** la demande du client (une requête HTTP) ;
2. il la **transmet** au service ;
3. il **renvoie** la réponse (du JSON).

👉 Il ne contient **aucune règle métier**. Il ne fait que recevoir et répondre.

```
Postman / navigateur / Angular → HTTP → Controller → Service → Repository → BD
                              ← JSON ←
```

## 2. REST en bref
**REST** = une façon d'organiser une API web :

- chaque **ressource** a une **URL** : `/vehicule`, `/agence` ;
- l'**action** est donnée par le **verbe HTTP** ;
- les données circulent en **JSON**.

| Verbe HTTP | Action | CRUD | Exemple d'URL |
|---|---|---|---|
| **GET** | Lire | Read | `/vehicule/all`, `/vehicule/5` |
| **POST** | Créer | Create | `/vehicule` + JSON |
| **PUT** | Modifier | Update | `/vehicule` + JSON |
| **DELETE** | Supprimer | Delete | `/vehicule/5` |

### Les codes de réponse à connaître
| Code | Sens |
|---|---|
| **200** OK | Ça a marché |
| **201** Created | Créé |
| **400** Bad Request | La requête est fausse (JSON ou données invalides) |
| **404** Not Found | Introuvable |
| **405** Method Not Allowed | Mauvais verbe (un GET sur une URL en POST) |
| **500** Internal Server Error | Le serveur a planté (une exception Java) |

## 3. Le contrôleur complet (AutoLoc)
```java
@RestController                         // contrôleur REST : chaque méthode renvoie du JSON
@RequestMapping("/vehicule")            // préfixe de toutes les URL de cette classe
@AllArgsConstructor                     // injection du service (cours 3)
public class VehiculeRestController {

    private IVehiculeService vehiculeService;     // il parle au SERVICE, jamais au repository

    @GetMapping("/all")                                     // GET /vehicule/all
    public List<Vehicule> getAll() {
        return vehiculeService.listerVehicules();
    }

    @GetMapping("/{id}")                                    // GET /vehicule/5
    public Vehicule getById(@PathVariable Long id) {       // 5 est pris DANS l'URL
        return vehiculeService.trouverParId(id);
    }

    @PostMapping                                            // POST /vehicule
    public Vehicule add(@RequestBody Vehicule v) {         // le JSON reçu devient un objet Java
        return vehiculeService.ajouterVehicule(v);
    }

    @PutMapping                                             // PUT /vehicule
    public Vehicule update(@RequestBody Vehicule v) {      // le JSON doit contenir l'id
        return vehiculeService.modifierVehicule(v);
    }

    @DeleteMapping("/{id}")                                 // DELETE /vehicule/5
    public void delete(@PathVariable Long id) {
        vehiculeService.supprimerVehicule(id);
    }

    @GetMapping("/marque")                                  // GET /vehicule/marque?nom=Kia
    public List<Vehicule> parMarque(@RequestParam String nom) {   // pris APRÈS le ?
        return vehiculeService.parMarque(nom);
    }

    @PutMapping("/{idV}/agence/{idA}")                      // PUT /vehicule/3/agence/1
    public void affecter(@PathVariable Long idV, @PathVariable Long idA) {
        vehiculeService.affecterVehiculeAAgence(idV, idA);  // l'affectation du cours 8
    }
}
```

L'URL complète est : `http://localhost:8089/autoloc/vehicule/all` (le port et le context-path viennent du cours 2).

## 4. Les annotations à connaître ⭐
| Annotation | Rôle |
|---|---|
| `@RestController` | `@Controller` + `@ResponseBody` : renvoie du **JSON** |
| `@RequestMapping("/x")` | Préfixe d'URL (sur la classe) |
| `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` | Le verbe HTTP + l'URL |
| `@PathVariable` | Une valeur **dans** l'URL : `/vehicule/5` |
| `@RequestParam` | Une valeur **après le `?`** : `/vehicule/marque?nom=Kia` |
| `@RequestBody` | Le **JSON du corps** de la requête → un objet Java |

⚠️ `@Controller` seul renvoie une **page HTML** (une vue). `@RestController` renvoie **du JSON**. Pour une API, on utilise toujours `@RestController`.

## 5. Pourquoi le contrôleur utilise l'interface `IVehiculeService` ?
Les fonctions qui s'exécutent sont bien **celles du service**. L'interface n'est que le **type de la variable**.

```java
private IVehiculeService vehiculeService;   // le TYPE de la variable = l'interface
```

Au démarrage, Spring cherche un bean qui **implémente** `IVehiculeService`. Il trouve `VehiculeServiceImpl` et met **cet objet** dans la variable. C'est comme si Spring écrivait :

```java
IVehiculeService vehiculeService = new VehiculeServiceImpl(...);
//   ↑ type : l'interface               ↑ objet réel : le service
```

Quand le contrôleur appelle `vehiculeService.listerVehicules()`, c'est **le code de `VehiculeServiceImpl`** qui tourne. C'est le **polymorphisme**.

**Pourquoi ne pas écrire directement `VehiculeServiceImpl` ?** Ça marcherait aussi. Mais avec l'interface, le contrôleur ne connaît **que la liste des fonctions** (le contrat), pas **comment** elles sont codées. L'image : une **prise électrique**. Ton chargeur connaît la forme de la prise, pas la source du courant.

| Avantage | Exemple |
|---|---|
| **Changer l'implémentation sans toucher au contrôleur** | Tu écris `VehiculeServiceImplV2` : le contrôleur ne change pas |
| **Tester facilement** | Pendant un test, tu donnes au contrôleur un **faux service** qui implémente la même interface |
| **Couplage faible** (cours 3) | Le contrôleur dépend d'un contrat stable, pas d'une classe qui peut changer |

👉 C'est le **« D » de SOLID** (cours 11). Attention : si tu ajoutes une méthode dans `VehiculeServiceImpl` sans l'ajouter à `IVehiculeService`, le contrôleur **ne peut pas l'appeler** (erreur de compilation). Mets chaque nouvelle méthode **dans les deux**.

## 6. Le JSON envoyé avec POST
```json
{
  "immatriculation": "123 TU 4567",
  "marque": "Kia",
  "prixParJour": 90,
  "carburant": "DIESEL"
}
```

👉 Les clés = **les noms des attributs Java**. Pas d'`id` pour un ajout (il est auto-incrémenté). **Avec l'`id`** pour une modification.

## 7. Le problème de la boucle infinie
Pour transformer un objet Java en JSON, Spring utilise **Jackson**. Jackson appelle **tous les getters** de l'objet, et recommence pour chaque objet qu'il trouve dedans.

Tu demandes `GET /agence/1` :

```
1. Jackson écrit l'agence 1       → appelle getVehicules()
2. Il trouve le véhicule 7        → appelle v7.getAgence()
3. Il retrouve l'agence 1         → appelle getVehicules()   ← on est revenu à l'étape 1 !
4. Il retrouve le véhicule 7      → getAgence() …
   … et ça ne s'arrête jamais
```

Le JSON qu'il essaie d'écrire :

```json
{ "idAgence": 1, "vehicules": [
    { "idVehicule": 7, "agence": { "idAgence": 1, "vehicules": [
        { "idVehicule": 7, "agence": { "idAgence": 1, "vehicules": [ ...à l'infini
```

Chaque appel s'empile dans la mémoire (la **pile**, ou *stack*). La pile finit par **déborder** : `StackOverflowError`. Ça ne se produit **qu'en bidirectionnel**.

**La solution du cours :** `@JsonIgnore` sur **le côté fils** (celui avec `mappedBy`). Jackson **saute** cet attribut :

```java
@OneToMany(mappedBy = "agence")
@JsonIgnore                              // cet attribut n'apparaît pas dans le JSON
private Set<Vehicule> vehicules;
```

Résultat : `{ "idAgence": 1, "nom": "Tunis Centre" }`

## 8. Swagger (SpringDoc) : tester l'API sans Postman
**Swagger** = une **page web générée automatiquement**. Elle liste toutes les URL de ton API, et tu peux les **tester en un clic**.

**1. Ajoute la dépendance dans `pom.xml` :**

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.x.x</version>
</dependency>
```

**2. Lance l'application, puis ouvre :** `http://localhost:8089/autoloc/swagger-ui/index.html`

**3. (Optionnel) Ajoute des descriptions :**

```java
@Tag(name = "Gestion des véhicules")              // sur la classe : le titre du groupe
public class VehiculeRestController {
    @Operation(description = "Lister tous les véhicules")   // sur une méthode
    @GetMapping("/all")
    public List<Vehicule> getAll() { ... }
}
```

> 💡 **À savoir**
> **La version de SpringDoc doit correspondre à Spring Boot.** SpringDoc 2.x va avec Spring Boot 3. Avec la mauvaise version, la page Swagger donne une erreur 404 ou 500. Vérifie aussi le **context-path** dans l'URL.
> Mets `@JsonIgnore` du **côté fils** et **pas des deux côtés**. Sinon, tu ne vois plus la relation dans aucun JSON.
> `@PathVariable` ou `@RequestParam` ? Pour **identifier** une ressource (`/vehicule/5`) → `@PathVariable`. Pour **filtrer ou chercher** (`?marque=Kia&max=100`) → `@RequestParam`.

## ✅ À retenir
1. Contrôleur = porte d'entrée : il **reçoit**, **transmet au service**, **renvoie du JSON**.
2. GET = lire, POST = créer, PUT = modifier, DELETE = supprimer.
3. `@PathVariable` (dans l'URL), `@RequestParam` (après `?`), `@RequestBody` (le JSON).
4. `@RestController` = du JSON. `@Controller` = une page HTML.
5. On injecte l'**interface** du service : le code exécuté est celui de l'Impl (polymorphisme).
6. Bidirectionnel → `@JsonIgnore` côté fils.
7. Swagger : la dépendance `springdoc-openapi-starter-webmvc-ui`, puis l'URL `/swagger-ui/index.html`.

## 🧠 Petit test
1. Quel verbe et quelle annotation pour supprimer l'agence n°3 ?
2. L'URL est `/vehicule/prix?max=100`. Quelle annotation pour récupérer `max` ?
3. Ton GET `/agence/all` plante avec `StackOverflowError`. Pourquoi, et comment le corriger ?

### Réponses
1. Le verbe `DELETE`, avec `@DeleteMapping("/{id}")` et `@PathVariable Long id`.
2. `@RequestParam float max`.
3. La relation bidirectionnelle crée une boucle infinie dans le JSON. Ajoute `@JsonIgnore` du côté fils (l'attribut avec `mappedBy`).

---
[← Cours précédent](08_Affectation_et_desaffectation.md) · [Sommaire](../README.md) · [Cours suivant →](10_DTO_et_Validation.md)
