# Cours 14 : Spring Scheduler (les tâches automatiques)

## 1. C'est quoi ?
Le **Scheduler** lance une méthode **automatiquement**, **à une heure précise** ou **à intervalle régulier**, sans qu'aucun utilisateur ne fasse de requête.

👉 L'image : un **réveil** programmé, qui sonne tout seul tous les matins.

**Exemples dans AutoLoc :**

- chaque nuit à minuit, marquer « en retard » les locations non rendues ;
- toutes les heures, afficher dans les logs le nombre de véhicules disponibles ;
- chaque lundi à 9 h, envoyer un rapport aux agences.

## 2. Les 2 étapes pour l'activer
**1. Sur la classe principale :**

```java
@SpringBootApplication
@EnableScheduling                // sans elle, AUCUNE tâche ne se lance
public class AutolocApplication { ... }
```

**2. Sur une méthode d'un bean (`@Service` ou `@Component`) :**

```java
@Service
@Slf4j                                     // Lombok : donne l'objet "log"
@AllArgsConstructor
public class VehiculeServiceImpl implements IVehiculeService {
    private VehiculeRepository vehiculeRepository;

    @Scheduled(fixedRate = 60000)          // toutes les 60 000 ms = 1 minute
    public void afficherNombreVehicules() {
        log.info("Nombre de véhicules : {}", vehiculeRepository.count());
    }
}
```

⚠️ La méthode doit être **`void`** et **sans paramètre** : personne ne l'appelle, donc personne ne peut lui donner de valeurs ni récupérer son résultat.

## 3. Les façons de programmer
| Option | Sens | Exemple |
|---|---|---|
| `fixedRate` | Lance **toutes les X ms**, comptées **depuis le début** de l'exécution précédente | `@Scheduled(fixedRate = 5000)` |
| `fixedDelay` | Attend **X ms après la fin** de l'exécution précédente | `@Scheduled(fixedDelay = 5000)` |
| `cron` | À une **date ou heure précise** | `@Scheduled(cron = "0 0 8 * * *")` |
| `initialDelay` | Attendre X ms **avant la 1re exécution** (s'ajoute à `fixedRate` ou `fixedDelay`) | `@Scheduled(fixedRate = 5000, initialDelay = 10000)` |

### `fixedRate` ou `fixedDelay` ? (question d'examen classique)
Une tâche qui dure **2 s**, avec la valeur **5 s** :

```
fixedRate = 5000  : début à 0s, 5s, 10s, 15s…     (5 s entre deux DÉBUTS)
fixedDelay = 5000 : début à 0s, 7s, 14s, 21s…     (5 s entre la FIN et le début suivant)
```

👉 `fixedRate` = un **rythme fixe**. `fixedDelay` = une **pause fixe** entre deux exécutions.

## 4. L'expression cron ⭐
Dans Spring, une expression cron a **6 champs**, séparés par des espaces :

```
 ┌───────── seconde       (0-59)
 │ ┌─────── minute        (0-59)
 │ │ ┌───── heure         (0-23)
 │ │ │ ┌─── jour du mois  (1-31)
 │ │ │ │ ┌─ mois          (1-12 ou JAN-DEC)
 │ │ │ │ │ ┌ jour semaine (0-7 ou MON-SUN ; 0 et 7 = dimanche)
 │ │ │ │ │ │
 0 0 8 * * *
```

⚠️ Piège : le **cron Linux a 5 champs** (il commence par la minute). **Celui de Spring en a 6** : il commence par **la seconde**.

### Les caractères spéciaux
| Caractère | Sens | Exemple |
|---|---|---|
| `*` | Toutes les valeurs | `*` dans « heure » = toutes les heures |
| `?` | Aucune valeur précise (jour du mois ou jour de la semaine) | `0 0 8 ? * MON` |
| `,` | Une liste | `MON,WED,FRI` |
| `-` | Un intervalle | `9-17` = de 9 h à 17 h |
| `/` | Un pas (« tous les ») | `*/15` dans « minute » = toutes les 15 minutes |
| `L` | Le dernier (« last ») | `L` dans « jour du mois » = le dernier jour du mois |

### Les exemples à savoir lire
| Expression | Sens |
|---|---|
| `*/10 * * * * *` | Toutes les 10 secondes |
| `0 * * * * *` | Toutes les minutes (à la seconde 0) |
| `0 */15 * * * *` | Toutes les 15 minutes |
| `0 0 * * * *` | Toutes les heures pile |
| `0 0 8 * * *` | Tous les jours à 8 h 00 |
| `0 0 0 * * *` | Tous les jours à minuit |
| `0 30 9 * * MON-FRI` | Du lundi au vendredi à 9 h 30 |
| `0 0 9 * * MON` | Chaque lundi à 9 h |
| `0 0 0 1 * *` | Le 1er de chaque mois à minuit |
| `0 0 12 L * *` | Le dernier jour du mois à midi |
| `0 0 9-17 * * *` | Chaque heure, de 9 h à 17 h |
| `0 0 8 1 1 *` | Le 1er janvier à 8 h |

### La méthode pour écrire un cron
1. Écris les 6 cases : `_ _ _ _ _ _`.
2. Remplis ce que la phrase **précise** (« à 8 h 30 » → minute = 30, heure = 8).
3. Mets **`0`** dans les champs **plus petits** que le plus petit précisé (sinon ça se lance chaque seconde !).
4. Mets **`*`** partout ailleurs.

Exemple : « Chaque vendredi à 18 h » → `0 0 18 * * FRI`

## 5. Exemple complet (AutoLoc)
```java
@Service
@Slf4j
@AllArgsConstructor
public class LocationServiceImpl implements ILocationService {
    private LocationRepository locationRepository;

    @Scheduled(cron = "0 0 0 * * *")                       // chaque nuit à minuit
    @Transactional                                         // on modifie la base (cours 8)
    public void marquerLocationsEnRetard() {
        List<Location> enRetard = locationRepository
            .findByDateFinBeforeAndRenduFalse(LocalDate.now());   // keywords (cours 6)
        enRetard.forEach(l -> l.setEnRetard(true));        // enregistré tout seul (@Transactional)
        log.info("{} location(s) marquée(s) en retard", enRetard.size());
    }
}
```

> 💡 **À savoir**
> **L'erreur n°1 des examens** : `* 0 8 * * *` au lieu de `0 0 8 * * *`. Avec `*` dans les secondes, la tâche tourne **60 fois** (chaque seconde de 8 h 00). C'est la règle 3 de la méthode.
> Par défaut, Spring exécute toutes les tâches planifiées **sur un seul thread** (un seul « travailleur »). Si une tâche est très longue, elle **retarde les autres**.
> Pour tester à l'examen pratique, utilise `fixedRate = 5000` ou `*/5 * * * * *` : tu vois le résultat **toutes les 5 secondes** dans la console.

## ✅ À retenir
1. `@EnableScheduling` (classe principale) + `@Scheduled` (méthode `void` sans paramètre, dans un bean).
2. `fixedRate` = entre deux **débuts**. `fixedDelay` = après la **fin**. La valeur est en **millisecondes**.
3. Le cron de Spring a **6 champs** : **seconde** minute heure jour mois jourSemaine.
4. `*` = tout, `*/n` = tous les n, `-` = intervalle, `,` = liste, `?` = aucune valeur, `L` = dernier.

## 🧠 Petit test
Écris l'expression cron :

1. Tous les jours à 23 h 45.
2. Toutes les 30 secondes.
3. Le samedi et le dimanche à 10 h.
4. Que veut dire `0 0 */2 * * *` ?

### Réponses
1. `0 45 23 * * *`
2. `*/30 * * * * *`
3. `0 0 10 * * SAT,SUN`
4. Toutes les 2 heures, pile (0 h, 2 h, 4 h…).

---
[← Cours précédent](13_Qualite_du_code.md) · [Sommaire](../README.md) · [Cours suivant →](15_Spring_AOP.md)
