# Cours 3 : IoC et injection de dépendances

## 1. Le problème de départ
Dans AutoLoc, le **service** a besoin du **repository** pour lire la base. Sans Spring, tu écris :

```java
public class VehiculeService {
    private VehiculeRepository repo = new VehiculeRepositoryMySQL();   // ❌ le service crée lui-même son outil
}
```

Ce code pose trois problèmes :

- **Couplage fort** : le service est **collé** à MySQL. Pour passer à PostgreSQL, il faut modifier le service.
- **Difficile à tester** : tu ne peux pas remplacer le vrai repository par un faux pendant un test.
- **Gaspillage** : chaque classe crée sa propre copie, donc beaucoup d'objets en double.

## 2. L'IoC (Inversion of Control = inversion du contrôle)
**L'idée :** ce n'est plus **ta classe** qui crée les objets dont elle a besoin. C'est **quelqu'un d'autre**, ici Spring.

Une comparaison avec le **restaurant** :

- **Sans IoC** : le cuisinier va lui-même acheter ses légumes au marché.
- **Avec IoC** : le **gérant** livre les légumes au cuisinier. Le cuisinier ne fait que cuisiner.

👉 Le « contrôle » de la création des objets passe **de ton code à Spring**. C'est le **principe Hollywood** du cours 1 : « Ne nous appelez pas, on vous appellera. »

## 3. La DI (Dependency Injection = injection de dépendances)
- Une **dépendance**, c'est un objet dont une classe a **besoin** (le service a besoin du repository).
- L'**injection**, c'est quand Spring **donne** cet objet à la classe, déjà créé.

⚠️ **Piège classique d'examen :**

- **IoC** = le **principe** (quelqu'un d'autre gère la création).
- **DI** = la **technique** pour appliquer ce principe (Spring injecte les objets).

👉 « La DI est **une façon de réaliser** l'IoC. »

## 4. Le conteneur Spring et les beans
- Le **conteneur IoC** (aussi appelé `ApplicationContext`) = une **grande boîte** où Spring crée, range et relie tous tes objets.
- Un **bean** = un objet **créé et géré par Spring** et rangé dans cette boîte.

Au démarrage, Spring fait **4 étapes** :

1. Il **scanne** tes packages (grâce à `@ComponentScan`, vu au cours 2).
2. Il **trouve** les classes annotées (`@Service`, `@Repository`…).
3. Il **crée** un objet de chaque classe : un bean.
4. Il **injecte** les beans les uns dans les autres.

## 5. Les annotations qui créent un bean
⚠️ Une annotation **ne crée pas** l'objet elle-même. Elle dit à Spring : « crée un objet de cette classe ». C'est **Spring** qui le crée.

| Annotation | Couche | Exemple |
|---|---|---|
| `@Component` | Générique (n'importe quelle classe) | Un outil, un utilitaire |
| `@Service` | Métier | `VehiculeService` |
| `@Repository` | Données | `VehiculeRepository` |
| `@Controller` / `@RestController` | Présentation | `VehiculeController` |

👉 `@Service`, `@Repository` et `@Controller` sont **des `@Component` spécialisés**. Ils font la même chose, mais leur nom **dit le rôle** de la classe. `@Repository` ajoute en plus la traduction des erreurs de la base de données.

💡 Une interface qui **hérite de `JpaRepository`** devient un bean **même sans `@Repository`** : Spring Data la détecte tout seul.

## 6. Les 3 façons d'injecter ⭐
Le service a besoin du repository. Spring peut le lui donner de 3 façons.

### a) Par le constructeur ✅ (recommandée)
```java
@Service
public class VehiculeService {
    private final VehiculeRepository repo;           // final : ne changera jamais

    public VehiculeService(VehiculeRepository repo) {  // Spring appelle ce constructeur
        this.repo = repo;                              // et lui passe le bean
    }
}
```

### b) Par un setter
```java
@Service
public class VehiculeService {
    private VehiculeRepository repo;

    @Autowired                                       // "Spring, appelle ce setter"
    public void setRepo(VehiculeRepository repo) { this.repo = repo; }
}
```

### c) Par l'attribut (champ)
```java
@Service
public class VehiculeService {
    @Autowired                                       // Spring remplit directement l'attribut
    private VehiculeRepository repo;
}
```

| Type | Avantage | Limite |
|---|---|---|
| **Constructeur** ✅ | Attribut `final` (sûr), facile à tester, la dépendance est **obligatoire** | Un peu plus de code (mais Lombok aide) |
| **Setter** | Pour une dépendance **optionnelle** | L'objet peut exister sans sa dépendance |
| **Champ** | Très court | Difficile à tester, il cache les dépendances, **déconseillé** |

### Le raccourci du cours : Lombok
```java
@Service
@AllArgsConstructor          // Lombok écrit le constructeur pour toi → injection par constructeur
public class VehiculeService {
    private VehiculeRepository repo;
}
```

👉 C'est exactement ce que tu vois dans les TP (`@AllArgsConstructor` sur les services et les contrôleurs). Avec **un seul constructeur**, Spring n'a même pas besoin de `@Autowired`.

## 7. Injecter une interface (le vrai intérêt)
Dans le cours, on écrit **une interface + une implémentation** pour chaque service :

```java
public interface IVehiculeService {           // le "contrat" : ce qu'on sait faire
    List<Vehicule> trouverTous();
}

@Service
public class VehiculeServiceImpl implements IVehiculeService {   // le "comment"
    private final VehiculeRepository repo;
    public VehiculeServiceImpl(VehiculeRepository repo) { this.repo = repo; }
    public List<Vehicule> trouverTous() { return repo.findAll(); }
}

@RestController
@AllArgsConstructor
public class VehiculeController {
    private IVehiculeService service;          // ✅ on dépend de l'INTERFACE, pas de l'Impl
}
```

👉 Le contrôleur ne connaît **que le contrat**. Si tu changes l'implémentation, le contrôleur **ne bouge pas**. C'est le **couplage faible** (et le « D » de SOLID, cours 11). L'explication complète est au cours 9 (question « pourquoi l'interface dans le contrôleur ? »).

### Et s'il y a 2 implémentations ?
Spring ne sait pas laquelle choisir, et il plante avec l'erreur `NoUniqueBeanDefinitionException`. Deux solutions :

- `@Primary` sur l'implémentation choisie **par défaut** ;
- `@Qualifier("nomDuBean")` à l'endroit de l'injection, pour **choisir précisément**.

## 8. Créer un bean « à la main » : `@Configuration` + `@Bean`
C'est utile pour une classe qui **ne t'appartient pas** (d'une bibliothèque), car tu ne peux pas y ajouter `@Component` :

```java
@Configuration                     // classe de configuration
public class AppConfig {
    @Bean                          // l'objet renvoyé devient un bean
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }
}
```

## 9. La portée (scope) d'un bean
| Scope | Combien d'objets ? |
|---|---|
| **singleton** (par défaut) | **Un seul** objet pour toute l'application, partagé partout |
| **prototype** | Un **nouvel** objet à chaque fois qu'on le demande |
| request / session | Un objet par requête HTTP, ou par session utilisateur (web) |

On le change avec `@Scope("prototype")`. 👉 Par défaut, ton `VehiculeService` existe en **un seul exemplaire** (c'est le patron **Singleton**, cours 12).

> 💡 **À savoir**
> Le `@AllArgsConstructor` des TP n'est pas là « pour faire joli » : c'est **l'injection par constructeur**. Si tu l'oublies, le repository vaut `null` et tu obtiens une **NullPointerException** dès le premier appel. C'est une erreur très fréquente à l'examen pratique.
> Avec `@AllArgsConstructor`, n'écris pas `= new ...` sur les attributs injectés : Spring doit être le seul à les fournir.
> Ne fais jamais `new VehiculeService()` toi-même : cet objet serait **hors du conteneur**, donc rien ne serait injecté dedans.

## 📝 Le cours en 4 phrases
- On a besoin d'objets (des instances), mais on ne les crée pas avec `new`, car cela crée un **couplage fort**. On utilise la **DI**.
- Les annotations disent à Spring quelles classes il doit transformer en objets. C'est **Spring** qui crée ces objets, les **beans**.
- Il y a 3 façons de les injecter : **constructeur** (recommandée), **setter**, **champ**.
- L'interface contient le nom des méthodes. L'implémentation (`...ServiceImpl`) contient le code.

## ✅ À retenir pour l'examen
1. **IoC** = le principe : Spring crée les objets à ta place. **DI** = la technique : Spring les **injecte**.
2. **Bean** = un objet géré par le **conteneur** Spring (`ApplicationContext`).
3. `@Component`, plus ses spécialisations `@Service`, `@Repository` et `@Controller`/`@RestController`.
4. 3 injections : **constructeur** (recommandée), setter, champ (`@Autowired`).
5. On injecte une **interface**, pour un couplage faible. S'il y a 2 implémentations : `@Primary` ou `@Qualifier`.
6. `@Configuration` + `@Bean` pour créer un bean à la main.
7. Scope par défaut : **singleton**.

## 🧠 Petit test
1. Quelle est la différence entre IoC et DI ?
2. Ton contrôleur a `private IVehiculeService service;` mais **pas** de `@AllArgsConstructor` ni de `@Autowired`. Que se passe-t-il ?
3. Pourquoi l'injection par constructeur est-elle recommandée ?
4. Deux classes implémentent `IVehiculeService`. Quelle erreur obtiens-tu, et comment la corriger ?
5. Combien d'objets `VehiculeService` existent par défaut dans l'application ?

### Réponses
1. L'IoC est le principe : un autre que ta classe crée les objets. La DI est la technique qui applique ce principe : Spring donne les objets à ta classe.
2. Rien n'est injecté : `service` vaut `null`. Au premier appel, tu obtiens une **NullPointerException**.
3. L'attribut peut être `final`, la dépendance est obligatoire, et la classe est facile à tester (tu passes un faux repository dans le constructeur).
4. `NoUniqueBeanDefinitionException`. Corrige avec `@Primary` sur l'une des deux classes, ou avec `@Qualifier` à l'injection.
5. Un seul, car le scope par défaut est singleton.

---
[← Cours précédent](02_Spring_Boot_et_Maven.md) · [Sommaire](../README.md) · [Cours suivant →](04_Entites_JPA.md)
