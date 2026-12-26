# Cours 1 : l'architecture d'une application

## 1. Le problème de départ
Imagine que tu codes une application de **location de voitures** (c'est **AutoLoc**, l'étude de cas du cours). Si tu mets tout le code dans une seule classe (les écrans, les calculs, la base de données), ça marche au début. Mais après quelques semaines :

- tu ne retrouves plus rien ;
- une petite modification casse autre chose ;
- deux développeurs ne peuvent pas travailler en même temps.

👉 **L'architecture**, c'est le **plan de rangement** du code : qui fait quoi, et qui parle à qui.

## 2. Le SI (système d'information)
C'est **toute la façon dont une entreprise gère ses informations** : les personnes, les logiciels, les données, les règles.

⚠️ Piège d'examen : **le SI n'est pas seulement l'informatique**. L'informatique n'est que **l'outil** du SI.

## 3. Les 4 « styles » (la forme globale de l'application)
Une comparaison avec la nourriture :

| Style | Image simple | En clair |
|---|---|---|
| **Monolithe** | Un seul grand restaurant avec une seule cuisine | Toute l'application est **un seul projet**, une seule base de données. Simple, mais si la cuisine brûle, tout s'arrête. |
| **Microservices** | Une aire de restauration : plusieurs petits stands, chacun avec **sa propre cuisine** | Plusieurs petites applications indépendantes, chacune avec **sa propre base**. Une **API Gateway** (l'accueil) envoie chaque client au bon stand. Ça tient la charge, mais c'est compliqué à gérer. |
| **SOA** | Des services reliés par un **standard téléphonique central** (l'**ESB**) | Les services passent par un bus central qui transmet les messages et traduit les formats (XML ↔ JSON). |
| **Événementiel** | Une annonce au haut-parleur : « Commande validée ! » | Un composant **annonce** un événement, et ceux qui sont intéressés réagissent (email, stock, livreur…). Celui qui annonce ne sait pas qui écoute. |

👉 **AutoLoc** est un **monolithe**.

## 4. Style ou patron ? (question d'examen classique)
- **Style** = la **ville** (comment les quartiers sont organisés).
- **Patron d'architecture** = le **plan d'un bâtiment** dans la ville (une solution réutilisable à un problème précis).

## 5. Le patron le plus important : l'architecture en couches ⭐
Pense à un **restaurant** :

```
Client  →  Serveur        →  Cuisinier      →  Frigo / stock
           (Controller)      (Service)         (Repository)  →  Base de données
```

| Couche | Rôle | Dans Spring |
|---|---|---|
| **Présentation** | Reçoit la demande du client et lui répond | `@RestController` |
| **Métier** | Applique les règles (calculer un prix, vérifier une date…) | `@Service` |
| **Données** | Lit et écrit dans la base | `@Repository` |

**La règle d'or :** chaque couche ne parle **qu'à la couche juste en dessous**. Le serveur ne va pas lui-même dans le frigo : il passe par le cuisinier.

Le résultat : si tu changes de base de données, **le contrôleur ne bouge pas**.

Voici à quoi ça ressemble dans le code (tu le verras en détail plus tard) :

```java
@RestController                      // COUCHE PRÉSENTATION : reçoit la requête
public class VehiculeController {
    private final VehiculeService service;
    public VehiculeController(VehiculeService service) { this.service = service; }

    @GetMapping("/vehicules")
    public List<Vehicule> lister() {
        return service.trouverTous();          // il demande au service, jamais à la base
    }
}

@Service                             // COUCHE MÉTIER : les règles
public class VehiculeService {
    private final VehiculeRepository repo;
    public VehiculeService(VehiculeRepository repo) { this.repo = repo; }

    public List<Vehicule> trouverTous() {
        return repo.findAll();                 // il demande au repository
    }
}

@Repository                          // COUCHE DONNÉES : parle à la base
public interface VehiculeRepository extends JpaRepository<Vehicule, Long> { }
```

## 6. MVC (Modèle – Vue – Contrôleur)
C'est une autre façon de séparer le code :

- **Modèle** : les données et les règles (la voiture, son prix).
- **Vue** : ce que l'utilisateur voit. Pour une API, c'est le **JSON** renvoyé.
- **Contrôleur** : reçoit l'action de l'utilisateur et décide quoi faire.

👉 Spring utilise **MVC + couches** en même temps.

## 7. Les autres patrons (à connaître de nom)
- **Hexagonal** : le métier est au centre et ne dépend d'aucune technologie. On branche la base de données comme une **prise électrique** (un « adaptateur »).
- **CQRS** : on sépare ce qui **lit** (Query) de ce qui **écrit** (Command).
- **API Gateway**, **Publish/Subscribe** : ceux vus plus haut.

## 8. Bibliothèque ou framework ?
- **Bibliothèque** : une boîte à outils. **C'est toi** qui l'appelles quand tu veux.
- **Framework** (comme Spring) : il impose sa structure et **c'est lui qui appelle ton code**.
- C'est le **principe Hollywood** : « Ne nous appelez pas, on vous appellera. » Son vrai nom est **IoC** (inversion de contrôle). On le verra au cours 3.

**Pourquoi Spring ?** C'est le framework Java le plus utilisé en entreprise, il est simple à prendre en main et il a beaucoup d'outils. Il a été créé en **2003 par Rod Johnson**. Ses concurrents : **Jakarta EE** (plus lourd) et **Quarkus** (très rapide, plus récent).

## 9. Logique ou physique ?
- **Architecture logique** = **comment le code est rangé** (couches, MVC).
- **Architecture physique** = **où le code tourne** (le PC du client, le serveur, le serveur de base de données). On l'appelle aussi « **N-tiers** ».

> 💡 **À savoir**
> Tout le reste du module consiste à **remplir ces 3 couches** : JPA et les Repository pour la couche données, les services pour le métier, les contrôleurs REST pour la présentation.
> Quand une question d'examen dit « où mettre ce code ? », réponds avec les couches : une règle métier va dans le **Service**, jamais dans le Controller.

## ✅ À retenir pour l'examen
1. Le SI ≠ l'informatique.
2. Monolithe = 1 projet et 1 base. Microservices = des services indépendants, chacun sa base, plus une API Gateway.
3. Style = la ville, patron = le bâtiment.
4. Couches : **Controller → Service → Repository → BD**, chacune parle seulement à sa voisine du dessous.
5. Framework = il appelle ton code (principe Hollywood = IoC).

## 🧠 Petit test
1. Dans AutoLoc, le calcul du prix d'une location va dans quelle couche ?
2. Quelle est la différence entre un monolithe et des microservices ?
3. Pourquoi le contrôleur ne doit-il jamais parler directement à la base ?

### Réponses
1. Dans le **Service**, car c'est une règle métier.
2. Le monolithe, c'est un seul projet avec une seule base. Les microservices, ce sont plusieurs petits projets indépendants, chacun avec sa base.
3. Pour respecter les couches : si la base change, le contrôleur ne doit pas changer.

---
[Sommaire](../README.md) · [Cours suivant →](02_Spring_Boot_et_Maven.md)
