# Cours 6 : Repository, Spring Data JPA et Keywords

## 1. Spring Data JPA
Avec Hibernate seul, tu dois encore écrire du code pour chaque opération (enregistrer, chercher…). **Spring Data JPA** te permet d'écrire **seulement une interface**. Spring **génère le code tout seul** au démarrage.

```
Ton code → Spring Data JPA → JPA (norme) → Hibernate (outil) → SQL → MySQL
```

## 2. Le Repository
C'est la **couche données** (cours 1) : la seule qui parle à la base.

```java
@Repository                     // optionnelle : extends JpaRepository suffit
public interface VehiculeRepository extends JpaRepository<Vehicule, Long> { }
//                                                         ↑ entité   ↑ type de l'@Id
```

C'est tout. **Pas de classe, pas de code** : tu as déjà toutes les méthodes de base.

👉 `@Repository` se met **au-dessus de l'interface**. Avec `extends JpaRepository`, elle est **optionnelle** : Spring reconnaît déjà l'interface. L'oublier ne cause **aucune erreur**.

## 3. La hiérarchie (question d'examen)
```
Repository                    ← vide, sert juste de "marqueur"
   └── CrudRepository         ← CRUD de base
         └── PagingAndSortingRepository   ← + pagination et tri
               └── JpaRepository          ← + extras JPA (on utilise celui-là)
```

| Interface | Méthodes apportées |
|---|---|
| `CrudRepository` | `save()`, `findById()`, `findAll()`, `deleteById()`, `count()`, `existsById()` |
| `PagingAndSortingRepository` | `findAll(Sort)`, `findAll(Pageable)` |
| `JpaRepository` | `flush()`, `saveAndFlush()`, `saveAll()`, `deleteAllInBatch()`… |

### Les méthodes les plus utilisées (déjà prêtes, rien à écrire)
| Action | Méthode |
|---|---|
| Créer | `save(v)` (avec `id` null) |
| Modifier | `save(v)` (avec un `id` qui existe) |
| Lire un élément | `findById(id)` |
| Lire tout | `findAll()` |
| Supprimer | `deleteById(id)` |

```java
repo.save(v);                        // ajoute (si id null) OU modifie (si id existe)
repo.findById(1L);                   // renvoie un Optional<Vehicule> (peut être vide)
repo.findById(1L).orElse(null);      // le véhicule, ou null s'il n'existe pas
repo.findAll();                      // List<Vehicule>
repo.deleteById(1L);                 // supprime
repo.existsById(1L);                 // true / false
```

⚠️ `save()` sert **à la fois** pour ajouter et pour modifier. Il n'y a pas de méthode `update()`.

👉 Donc `extends JpaRepository<Vehicule, Long> { }` **suffit** si tu n'as besoin que du CRUD de base. Tu ajoutes des méthodes (Keywords) **seulement** pour des recherches spéciales.

## 4. Repository ou Service : la différence
| | `VehiculeRepository` | `IVehiculeService` |
|---|---|---|
| **Couche** | Données | Métier |
| **Rôle** | Parler à la base | Appliquer les règles de l'application |
| **Hérite de** | `JpaRepository` | rien |
| **Qui écrit le code ?** | **Spring** le génère tout seul | **Toi**, dans `VehiculeServiceImpl` |
| **Exemples de méthodes** | `save`, `findById`, `findByMarque` | `ajouterVehicule`, `louerVehicule`, `calculerPrix` |

Avec l'image du restaurant : le **Repository**, c'est le **frigo** (il sait seulement ranger et sortir les aliments). Le **Service**, c'est le **cuisinier** (il décide quoi faire, et il utilise le frigo pour ça).

```java
public interface IVehiculeService {             // le "menu" du cuisinier
    Vehicule ajouterVehicule(Vehicule v);
    List<Vehicule> listerVehicules();
}

@Service
@AllArgsConstructor
public class VehiculeServiceImpl implements IVehiculeService {
    private VehiculeRepository vehiculeRepository;     // le cuisinier utilise le frigo

    public Vehicule ajouterVehicule(Vehicule v) {
        return vehiculeRepository.save(v);             // appelle une méthode déjà prête
    }
    public List<Vehicule> listerVehicules() {
        return vehiculeRepository.findAll();
    }
}
```

⚠️ Spring génère le code du repository, **pas celui du service** : le service, tu l'écris toujours toi-même.

- **L'interface `IVehiculeService`** = une **bonne pratique** (sans elle, ça marche quand même).
- **Le service (`VehiculeServiceImpl`)** = **obligatoire** dans l'architecture en couches. C'est là que vont les règles métier et `@Transactional` (cours 8). Le contrôleur ne doit jamais appeler le repository directement.

## 5. Les Keywords (requêtes « magiques ») ⭐
Tu écris **le nom de la méthode** selon des règles. Spring **lit le nom** et génère la requête SQL.

**La structure :** `findBy` + **NomAttribut** + **Keyword**

```java
public interface VehiculeRepository extends JpaRepository<Vehicule, Long> {

    List<Vehicule> findByMarque(String marque);
    // WHERE marque = ?

    List<Vehicule> findByMarqueAndCarburant(String marque, TypeCarburant c);
    // WHERE marque = ? AND carburant = ?

    List<Vehicule> findByPrixParJourLessThan(float prix);
    // WHERE prix_par_jour < ?

    List<Vehicule> findByPrixParJourBetween(float min, float max);
    // WHERE prix_par_jour BETWEEN ? AND ?

    List<Vehicule> findByMarqueContaining(String texte);
    // WHERE marque LIKE %texte%

    List<Vehicule> findByDateMiseEnServiceAfter(Date d);
    // WHERE date_mise_en_service > ?

    List<Vehicule> findByMarqueOrderByPrixParJourDesc(String marque);
    // WHERE marque = ? ORDER BY prix_par_jour DESC

    long countByCarburant(TypeCarburant c);
    // SELECT COUNT(*) WHERE carburant = ?

    boolean existsByImmatriculation(String immat);
    // existe-t-il un véhicule avec cette immatriculation ?

    // ⭐ À TRAVERS UNE RELATION : l'attribut "nom" de l'objet "agence"
    List<Vehicule> findByAgenceNom(String nomAgence);
    // JOIN agence ... WHERE agence.nom = ?
}
```

### Les keywords à connaître
| Keyword | SQL |
|---|---|
| `And` / `Or` | `AND` / `OR` |
| `Is`, `Equals` (ou rien) | `=` |
| `Not` | `<>` |
| `LessThan` / `GreaterThan` | `<` / `>` |
| `LessThanEqual` / `GreaterThanEqual` | `<=` / `>=` |
| `Between` | `BETWEEN ? AND ?` (2 paramètres) |
| `Before` / `After` | `<` / `>` sur les dates |
| `Like` / `Containing` / `StartingWith` / `EndingWith` | `LIKE` / `%x%` / `x%` / `%x` |
| `IsNull` / `IsNotNull` | `IS NULL` / `IS NOT NULL` |
| `In` / `NotIn` | `IN (...)` (le paramètre est une liste) |
| `True` / `False` | `= true` / `= false` (pas de paramètre) |
| `IgnoreCase` | sans tenir compte des majuscules |
| `OrderBy...Asc` / `Desc` | `ORDER BY` |
| `countBy`, `existsBy`, `deleteBy` | compter, vérifier, supprimer |
| `findFirstBy` / `findTop3By` | le premier / les 3 premiers |

### Les 3 règles pour ne pas se tromper
1. Le nom de l'attribut est **exactement celui de l'entité Java** (`prixParJour`, pas `prix_par_jour`), avec une **majuscule** au début : `findByPrixParJour`.
2. Il faut **autant de paramètres** que de conditions, **dans le même ordre**. `Between` en prend **2**. `True` et `IsNull` en prennent **0**.
3. Le **type renvoyé** : `List<...>` pour plusieurs résultats, l'entité ou `Optional<...>` pour un seul, `long` pour `count`, `boolean` pour `exists`.

## 6. Où est-ce qu'on l'utilise ?
Dans le **service** :

```java
@Service
@AllArgsConstructor                       // injection par constructeur (cours 3)
public class VehiculeServiceImpl implements IVehiculeService {
    private VehiculeRepository vehiculeRepository;

    public List<Vehicule> vehiculesPasChers(float max) {
        return vehiculeRepository.findByPrixParJourLessThan(max);
    }
}
```

> 💡 **À savoir**
> Spring vérifie les noms **au démarrage**. Si tu écris `findByPrix` alors que l'attribut s'appelle `prixParJour`, l'application **refuse de démarrer** (`No property 'prix' found for type 'Vehicule'`). L'erreur arrive tout de suite, pas devant le correcteur.
> `findByAgenceNom` marche grâce à la relation `@ManyToOne Agence agence` du cours 5. Spring découpe le nom en `agence` + `nom` et **fait la jointure tout seul**. Si le découpage est ambigu, écris `findByAgence_Nom`.
> Pour chaque entité de l'examen pratique, tu écris en général 4 fichiers : l'**entité**, le **repository** (souvent 1 ligne), l'**interface du service** et le **ServiceImpl**. Le contrôleur vient ensuite (cours 9).
> Quand le nom devient trop long (plus de 2 ou 3 conditions), on passe à **JPQL** (cours 7).

## ✅ À retenir
1. Spring Data JPA = **une interface suffit**, Spring génère le code.
2. `extends JpaRepository<Entite, TypeId>`. `@Repository` est optionnelle.
3. Hiérarchie : Repository → CrudRepository → PagingAndSortingRepository → JpaRepository.
4. `save()` = ajouter **ou** modifier. `findById()` renvoie un `Optional`.
5. Keywords : `findBy` + Attribut + Keyword, avec le même nombre de paramètres et dans le même ordre.
6. Le repository est généré par Spring. Le service, c'est toi qui l'écris.

## 🧠 Petit test
Écris la méthode du repository :

1. Les véhicules dont le carburant est `ELECTRIQUE` et le prix inférieur à 100.
2. Le nombre de véhicules d'une marque.
3. Les véhicules d'une agence dont on connaît la **ville** (l'attribut `ville` est dans `Agence`).

### Réponses
1. `List<Vehicule> findByCarburantAndPrixParJourLessThan(TypeCarburant c, float prix);`
2. `long countByMarque(String marque);`
3. `List<Vehicule> findByAgenceVille(String ville);`

---
[← Cours précédent](05_Relations_entre_tables.md) · [Sommaire](../README.md) · [Cours suivant →](07_JPQL.md)
