# Cours 12 : les Design Patterns (patrons de conception)

## 1. C'est quoi ?
Un **design pattern**, c'est une **solution déjà testée** à un problème de code qui revient souvent. C'est comme une **recette de cuisine** : tu ne réinventes pas la pâte à pizza, tu suis la recette connue.

Ceux du cours viennent du livre du **GoF** (« Gang of Four », 4 auteurs, 1994). Il contient 23 patterns, classés en **3 familles** :

| Famille | Question | Patterns du cours |
|---|---|---|
| **Création** | Comment **créer** les objets ? | Singleton, Factory |
| **Structure** | Comment **assembler** les objets ? | Decorator, Proxy |
| **Comportement** | Comment les objets **communiquent** ? | Strategy, Observer |

⚠️ Piège d'examen : un **patron de conception** (au niveau des classes) n'est pas un **patron d'architecture** (au niveau de toute l'application, comme les couches ou MVC au cours 1).

## 2. Singleton (création)
**Une seule instance** de la classe dans toute l'application. 👉 L'image : il n'y a qu'**un seul président** du pays.

```java
public class Configuration {
    private static Configuration instance;          // l'unique objet
    private Configuration() { }                     // constructeur PRIVÉ : pas de new à l'extérieur

    public static Configuration getInstance() {
        if (instance == null) instance = new Configuration();   // créé la 1re fois seulement
        return instance;
    }
}
// usage : Configuration.getInstance()  → toujours le même objet
```

**Dans Spring :** chaque bean est un **singleton par défaut** (cours 3). Spring le fait pour toi.

## 3. Factory (création)
Une **usine** qui **crée l'objet à ta place**. Tu dis **quoi**, l'usine décide **comment**. 👉 L'image : tu commandes « une voiture électrique » à l'usine, sans savoir comment elle est montée.

```java
public class VehiculeFactory {
    public static Vehicule creer(String type) {
        return switch (type) {
            case "ELECTRIQUE" -> new VehiculeElectrique();
            case "THERMIQUE"  -> new VehiculeThermique();
            default -> throw new IllegalArgumentException("Type inconnu");
        };
    }
}
// usage : Vehicule v = VehiculeFactory.creer("ELECTRIQUE");
```

**Dans Spring :** le conteneur IoC est une **grande usine** à beans (`BeanFactory`), et `@Bean` (cours 3) est une méthode-usine.

## 4. Strategy (comportement)
On a **plusieurs façons de faire la même chose**, et on **choisit** laquelle au moment voulu. 👉 L'image : pour aller au travail, tu choisis le bus, la voiture ou le vélo.

```java
public interface StrategieTarif { double calculer(int jours); }   // l'interface commune

public class TarifNormal implements StrategieTarif {
    public double calculer(int jours) { return jours * 80; }
}
public class TarifWeekend implements StrategieTarif {
    public double calculer(int jours) { return jours * 80 * 0.8; }  // -20 %
}

public class Location {
    private StrategieTarif strategie;                     // on peut la changer
    public Location(StrategieTarif s) { this.strategie = s; }
    public double prix(int jours) { return strategie.calculer(jours); }
}
// usage : new Location(new TarifWeekend()).prix(3);
```

👉 C'est le principe **O de SOLID** en pratique : une nouvelle façon de calculer = une **nouvelle classe**. **Dans Spring :** injecter une interface qui a plusieurs implémentations, avec `@Qualifier` (cours 3).

## 5. Observer (comportement)
Un objet **annonce** un changement, et tous ceux qui sont **abonnés** sont **prévenus automatiquement**. 👉 L'image : une **chaîne YouTube** et ses abonnés.

```java
public interface Observateur { void notifier(String message); }

public class ServiceEmail implements Observateur {
    public void notifier(String m) { System.out.println("Email : " + m); }
}
public class ServiceSms implements Observateur {
    public void notifier(String m) { System.out.println("SMS : " + m); }
}

public class Reservation {                                   // celui qu'on observe
    private List<Observateur> abonnes = new ArrayList<>();
    public void abonner(Observateur o) { abonnes.add(o); }
    public void confirmer() {
        abonnes.forEach(o -> o.notifier("Réservation confirmée"));  // il prévient tout le monde
    }
}
```

**Dans Spring :** `ApplicationEvent` + `@EventListener`. C'est aussi l'idée du style **événementiel** du cours 1.

## 6. Decorator (structure)
On **ajoute des fonctions** à un objet en l'**emballant**, **sans modifier sa classe**. 👉 L'image : un **café**. On ajoute du lait, puis du sucre : chaque ajout entoure le café et change le prix.

```java
public interface Location { double prix(); }

public class LocationSimple implements Location {
    public double prix() { return 100; }
}
public class AvecGPS implements Location {                  // un "emballage"
    private Location location;                              // il contient une Location
    public AvecGPS(Location l) { this.location = l; }
    public double prix() { return location.prix() + 10; }   // il ajoute quelque chose
}
public class AvecAssurance implements Location {
    private Location location;
    public AvecAssurance(Location l) { this.location = l; }
    public double prix() { return location.prix() + 25; }
}
// usage : new AvecAssurance(new AvecGPS(new LocationSimple())).prix();  → 135
```

## 7. Proxy (structure)
Un **intermédiaire** qui se met **à la place** de l'objet réel et **contrôle l'accès** à lui. 👉 L'image : la **secrétaire** d'un directeur, qui vérifie, note, puis transmet.

```java
public interface IVehiculeService { void supprimer(Long id); }

public class VehiculeServiceImpl implements IVehiculeService {
    public void supprimer(Long id) { /* vraie suppression */ }
}

public class VehiculeServiceProxy implements IVehiculeService {   // même interface
    private IVehiculeService reel = new VehiculeServiceImpl();
    public void supprimer(Long id) {
        System.out.println("LOG : suppression de " + id);        // AVANT
        reel.supprimer(id);                                       // le vrai travail
        System.out.println("LOG : terminé");                      // APRÈS
    }
}
```

**Dans Spring :** `@Transactional` (cours 8) et **AOP** (cours 15) marchent avec des **proxies**. Spring met un proxy devant ton service : il ouvre la transaction, appelle ta méthode, puis valide ou annule la transaction.

### Decorator ou Proxy ? (ils se ressemblent)
| | Decorator | Proxy |
|---|---|---|
| **But** | **Ajouter** des fonctions | **Contrôler l'accès** |
| **Empiler** | Oui, plusieurs couches (GPS + assurance) | En général, un seul proxy |
| **Qui le crée** | Le client choisit les emballages | Le client ne sait souvent pas qu'il y a un proxy |

## Le tableau résumé
| Pattern | Famille | En une phrase | Dans Spring |
|---|---|---|---|
| **Singleton** | Création | Une seule instance | Les beans (par défaut) |
| **Factory** | Création | Une usine crée les objets | `BeanFactory`, `@Bean` |
| **Strategy** | Comportement | Changer d'algorithme | Une interface + plusieurs implémentations |
| **Observer** | Comportement | Prévenir les abonnés | `@EventListener` |
| **Decorator** | Structure | Ajouter en emballant | — |
| **Proxy** | Structure | Un intermédiaire qui contrôle | `@Transactional`, AOP |

> 💡 **À savoir**
> **Strategy, Decorator et Proxy ont la même base** : une **interface**, plus des classes qui l'implémentent. C'est pour ça que le cours insiste autant sur les interfaces (cours 3, 9 et 11).
> Le **Proxy explique un bug classique** : si une méthode du service appelle **une autre méthode `@Transactional` de la même classe**, la transaction **ne s'applique pas**. L'appel interne ne passe pas par le proxy.

## ✅ À retenir
1. Pattern = une solution testée à un problème fréquent (GoF, 23 patterns, 3 familles).
2. **Création** : Singleton (un seul objet), Factory (une usine).
3. **Structure** : Decorator (ajouter en emballant), Proxy (un intermédiaire).
4. **Comportement** : Strategy (choisir un algorithme), Observer (prévenir les abonnés).
5. Spring les utilise partout : beans = Singleton, conteneur = Factory, `@Transactional` et AOP = Proxy.

## 🧠 Petit test
Quel pattern utiliser ?

1. Quand une réservation est annulée, prévenir le client, la comptabilité et l'agence.
2. Choisir entre un paiement par carte, en espèces ou par virement.
3. Avoir un seul objet de connexion à la base pour toute l'application.
4. Ajouter un siège bébé, puis une assurance, à une location (et calculer le prix final).

### Réponses
1. **Observer** : tous les abonnés sont prévenus.
2. **Strategy** : on choisit entre plusieurs façons de payer.
3. **Singleton** : un seul objet.
4. **Decorator** : on empile les ajouts autour de la location.

---
[← Cours précédent](11_SOLID.md) · [Sommaire](../README.md) · [Cours suivant →](13_Qualite_du_code.md)
