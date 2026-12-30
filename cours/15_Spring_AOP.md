# Cours 15 : Spring AOP (programmation orientée aspect)

## 1. Le problème
Tu veux **afficher un log** au début de **chaque méthode** de tous tes services :

```java
public Vehicule ajouter(Vehicule v) {
    log.info("Début ajouter");              // ← technique
    Vehicule r = vehiculeRepository.save(v);  // ← métier (le vrai travail)
    log.info("Fin ajouter");                // ← technique
    return r;
}
public void supprimer(Long id) {
    log.info("Début supprimer");            // ← encore
    vehiculeRepository.deleteById(id);
    log.info("Fin supprimer");              // ← encore
}
// … et la même chose dans 50 autres méthodes
```

Cela crée **2 problèmes** (des mots d'examen) :

- **Tangling** (enchevêtrement) : le code **technique** est **mélangé** au code **métier** dans chaque méthode.
- **Scattering** (dispersion) : le **même** code technique est **copié** à des dizaines d'endroits.

Les logs, la sécurité, la mesure du temps ou les transactions concernent **toute l'application**. On les appelle des **préoccupations transversales** (*cross-cutting concerns*).

## 2. La solution : l'AOP
On écrit le code technique **une seule fois**, dans une classe à part appelée **aspect**, et on dit à Spring **où l'appliquer**. Les méthodes métier restent **propres**.

👉 L'image : les **caméras de surveillance** d'un magasin. Les vendeurs font leur travail normalement. Les caméras sont installées **une fois** et surveillent **tous les rayons**.

| Paradigme | Unité principale |
|---|---|
| Procédural | La fonction |
| POO (objet) | La classe |
| **AOP** | **L'aspect** |

Ce que ça apporte : **SoC** (séparation des préoccupations) et **DRY** (*Don't Repeat Yourself*, ne pas se répéter).

## 3. Le vocabulaire ⭐ (très demandé)
| Mot | Définition simple | Image (le magasin) |
|---|---|---|
| **Aspect** | La classe qui contient le code transversal | Le **système de surveillance** |
| **Join Point** | Un **endroit** où l'aspect peut s'appliquer. Dans Spring : **toujours l'exécution d'une méthode** | **Chaque rayon** du magasin |
| **Pointcut** | L'expression qui **choisit** les join points : le **« où »** | « Seulement les rayons d'électronique » |
| **Advice** | Le **code** exécuté, et **quand** : le **« quoi »** et le **« quand »** | « Filmer, quand un client entre » |
| **Weaving** (tissage) | L'action de **lier** l'aspect au code | **Installer** les caméras |
| **Target** | L'objet réel dont on intercepte les méthodes | Le rayon surveillé |
| **Proxy** | L'objet que Spring crée **devant** la target | La caméra devant le rayon |

👉 **Aspect = Pointcut (où) + Advice (quoi et quand).**

## 4. Les 5 types d'advice
| Annotation | Quand ? | Particularité |
|---|---|---|
| `@Before` | **Avant** la méthode | Ne peut pas l'empêcher de s'exécuter, sauf en lançant une exception |
| `@AfterReturning` | Après, **si tout s'est bien passé** | Accès à la **valeur renvoyée** |
| `@AfterThrowing` | Après, **si une exception a été lancée** | Accès à **l'exception** |
| `@After` | Après, **dans tous les cas** | Comme un bloc `finally` |
| `@Around` | **Autour** : avant **et** après | Le plus puissant : il **décide** d'exécuter la méthode, avec `proceed()` |

```
            @Before
               ↓
@Around ──→  MÉTHODE  ──→ @Around
               ↓
     ┌─────────┴──────────┐
  succès              exception
@AfterReturning     @AfterThrowing
     └─────────┬──────────┘
            @After (toujours)
```

## 5. Le pointcut : écrire le « où »
**La syntaxe :**

```
execution( typeRetour  package.Classe.methode(paramètres) )
```

**Les jokers :**

| Joker | Sens |
|---|---|
| `*` | N'importe quel type, nom, classe ou méthode |
| `(..)` | N'importe quels paramètres (0 ou plus) |
| `()` | **Aucun** paramètre |
| `..` dans le package | Le package **et ses sous-packages** |

**Les exemples à savoir lire :**

| Pointcut | Sens |
|---|---|
| `execution(* tn.esprit.autoloc.services.*.*(..))` | Toutes les méthodes de toutes les classes du package `services` |
| `execution(* tn.esprit.autoloc..*.*(..))` | Toutes les méthodes du package `autoloc` **et de ses sous-packages** |
| `execution(public * *(..))` | Toutes les méthodes **publiques** |
| `execution(* tn.esprit.autoloc.services.*.ajouter*(..))` | Les méthodes dont le nom **commence par** `ajouter` |
| `execution(* *.set*(..))` | Tous les **setters** |
| `execution(String tn.esprit..*.*())` | Les méthodes qui renvoient un `String` et n'ont **aucun** paramètre |

**Comment lire** `execution(* tn.esprit.autoloc.services.*.*(..))` :

```
*                          → n'importe quel type de retour
tn.esprit.autoloc.services → dans ce package
.*                         → n'importe quelle classe
.*                         → n'importe quelle méthode
(..)                       → avec n'importe quels paramètres
```

## 6. Le code : les 3 aspects du TP
**1. La dépendance (`pom.xml`) :** le nom dépend de la version de Spring Boot.
- Spring Boot 3 (le nom utilisé en TP) : `spring-boot-starter-aop`
- **Spring Boot 4** : elle a été renommée **`spring-boot-starter-aspectj`** (vérifié dans la documentation officielle de Spring Boot 4.0)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aspectj</artifactId>   <!-- Spring Boot 4 -->
</dependency>
```

**2. L'activation (classe principale) :**

```java
@SpringBootApplication
@EnableAspectJAutoProxy          // active les aspects (demandée dans le cours ; Spring Boot l'active déjà tout seul)
public class AutolocApplication { ... }
```

**3. Les aspects :**

```java
// ===== TP 1 : la journalisation =====
@Aspect                    // cette classe est un aspect
@Component                 // ⚠️ obligatoire : l'aspect doit être un bean
@Slf4j
public class LoggingAspect {

    @Before("execution(* tn.esprit.autoloc.services.*.*(..))")
    public void avant(JoinPoint jp) {
        log.info("Début : {}", jp.getSignature().getName());     // le nom de la méthode
    }

    @After("execution(* tn.esprit.autoloc.services.*.*(..))")
    public void apres(JoinPoint jp) {
        log.info("Fin : {}", jp.getSignature().getName());
    }
}

// ===== TP 2 : mesurer le temps d'exécution =====
@Aspect @Component @Slf4j
public class PerformanceAspect {

    @Around("execution(* tn.esprit.autoloc.services.*.*(..))")
    public Object mesurer(ProceedingJoinPoint pjp) throws Throwable {
        long debut = System.currentTimeMillis();
        Object resultat = pjp.proceed();                  // ← exécute la VRAIE méthode
        long duree = System.currentTimeMillis() - debut;
        log.info("{} a pris {} ms", pjp.getSignature().getName(), duree);
        return resultat;                                  // ← ne pas l'oublier !
    }
}

// ===== TP 3 : gérer les exceptions =====
@Aspect @Component @Slf4j
public class ExceptionAspect {

    @AfterThrowing(pointcut = "execution(* tn.esprit.autoloc.services.*.*(..))",
                   throwing = "ex")                       // "ex" = le nom du paramètre
    public void erreur(JoinPoint jp, Exception ex) {
        log.error("Erreur dans {} : {}", jp.getSignature().getName(), ex.getMessage());
    }
}
```

### `JoinPoint` et `ProceedingJoinPoint`
| Méthode | Donne |
|---|---|
| `getSignature().getName()` | Le **nom** de la méthode appelée |
| `getArgs()` | Les **arguments** reçus (un `Object[]`) |
| `getTarget()` | L'objet **réel** |
| `proceed()` | (seulement `ProceedingJoinPoint`, avec `@Around`) **exécute** la méthode |

## 7. Comment Spring le fait : un Proxy (cours 12)
Spring **ne modifie pas ton code**. Au démarrage, il crée un **proxy** devant ton service :

```
Controller → [PROXY : @Before → vraie méthode → @After] → résultat
```

Le contrôleur croit parler au service, mais il parle au proxy. C'est **exactement le pattern Proxy du cours 12**, et c'est aussi comme ça que marche `@Transactional`.

| | Spring AOP | AspectJ |
|---|---|---|
| Tissage | À l'**exécution** (runtime), par proxy | À la compilation ou au chargement |
| S'applique à | Seulement les **beans Spring** | N'importe quel code Java |
| Join points | Seulement l'exécution de **méthodes** | Méthodes, constructeurs, attributs… |
| Difficulté | Simple | Plus puissant, plus complexe |

> 💡 **À savoir**
> **Les 3 oublis qui font qu'un aspect ne marche pas :** (1) pas de `@Component`, donc l'aspect n'est pas un bean ; (2) une faute dans le **package** du pointcut : il n'y a **aucune erreur**, l'aspect ne se déclenche simplement jamais ; (3) dans `@Around`, oublier `return resultat`, et la méthode renvoie `null`.
> Dans `@AfterThrowing`, le texte de `throwing = "ex"` doit être **exactement** le nom du paramètre `Exception ex`. Sinon, l'application ne démarre pas.
> Tu as vu **3 fois le même mécanisme** : `@Transactional` (cours 8), le pattern Proxy (cours 12) et l'AOP (cours 15). En réalité, `@Transactional` **est un aspect** fourni par Spring.

## ✅ À retenir
1. Le problème : **tangling** (mélange) + **scattering** (copie) du code transversal.
2. **Aspect = Pointcut (où) + Advice (quoi et quand)**. Join point = l'exécution d'une méthode.
3. 5 advices : `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After` (toujours), `@Around` (avec `proceed()`).
4. Pointcut : `execution(* package.*.*(..))`. `*` = n'importe quoi, `(..)` = n'importe quels paramètres, `..` = les sous-packages.
5. `@Aspect` + **`@Component`**, et `@EnableAspectJAutoProxy`.
6. Spring AOP = un **proxy** au **runtime**.

## 🧠 Petit test
1. Quel advice utiliser pour afficher la valeur renvoyée par une méthode ?
2. Écris le pointcut : toutes les méthodes dont le nom commence par `supprimer`, dans le package `tn.esprit.autoloc.services`.
3. Ton `@Around` marche, mais toutes tes méthodes renvoient maintenant `null`. Pourquoi ?
4. Que veut dire `execution(* *.get*())` ?

### Réponses
1. `@AfterReturning`.
2. `execution(* tn.esprit.autoloc.services.*.supprimer*(..))`
3. Tu as oublié `return resultat;` (le résultat de `pjp.proceed()`).
4. Toutes les méthodes dont le nom commence par `get` et qui n'ont aucun paramètre : les getters.

---
[← Cours précédent](14_Spring_Scheduler.md) · [Sommaire](../README.md) · [Résumé complet →](../RESUME_COMPLET.md)
