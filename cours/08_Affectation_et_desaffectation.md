# Cours 8 : affectation et désaffectation

## 1. C'est quoi ?
- **Affecter** = **relier** deux objets qui existent déjà (mettre un véhicule dans une agence).
- **Désaffecter** = **casser** ce lien (retirer le véhicule de l'agence).

👉 C'est **le cœur de l'examen pratique** : « affecter X à Y », « désaffecter X de Y ».

## 2. La règle n°1 : agir sur le PARENT ⭐
Rappel du cours 5 : **le parent** est celui qui a la **clé étrangère**, donc celui **sans `mappedBy`**.

Hibernate n'enregistre la relation **que depuis le parent**.

```java
agence.getVehicules().add(v);   // ❌ côté fils (mappedBy) → RIEN en base, sans aucune erreur
v.setAgence(agence);            // ✅ côté parent → la clé étrangère est remplie
```

⚠️ Le piège : le code **compile**, il **n'y a pas d'erreur**, mais **la base ne change pas**.

## 3. `@Transactional` en 2 phrases
- **Transaction** = un groupe d'opérations qui **réussissent toutes ou échouent toutes** (comme un virement : on retire d'un compte **et** on ajoute à l'autre, sinon rien).
- Avec `@Transactional`, Hibernate **surveille** les objets lus dans la méthode. À la fin, **il enregistre tout seul** ce qui a changé. On n'a donc **même pas besoin de `save()`**. C'est le « **dirty checking** ».

## 4. La méthode en 4 étapes (toujours la même)
```
1. Récupérer les 2 objets avec findById
2. Trouver le parent
3. Faire set / add / remove SUR LE PARENT
4. @Transactional (ou save du parent)
```

## 5. Le code de chaque cas (AutoLoc)
```java
@Service
@AllArgsConstructor
public class AffectationServiceImpl {
    private VehiculeRepository vehiculeRepository;
    private AgenceRepository agenceRepository;
    private ClientRepository clientRepository;
    private PermisRepository permisRepository;
    private EquipementRepository equipementRepository;

    // ===== ManyToOne / OneToMany bi : parent = Vehicule (@ManyToOne) =====
    @Transactional
    public void affecterVehiculeAAgence(Long idVehicule, Long idAgence) {
        Vehicule v = vehiculeRepository.findById(idVehicule).get();
        Agence a = agenceRepository.findById(idAgence).get();
        v.setAgence(a);                       // set sur le parent
    }

    @Transactional
    public void desaffecterVehiculeDeAgence(Long idVehicule) {
        Vehicule v = vehiculeRepository.findById(idVehicule).get();
        v.setAgence(null);                    // casser le lien = mettre null
    }

    // ===== OneToMany UNIdirectionnelle : parent = Agence (seul côté) =====
    @Transactional
    public void affecterVehiculeUni(Long idVehicule, Long idAgence) {
        Agence a = agenceRepository.findById(idAgence).get();
        Vehicule v = vehiculeRepository.findById(idVehicule).get();
        a.getVehicules().add(v);              // add dans la liste du parent
    }

    // ===== OneToOne : parent = Client (sans mappedBy) =====
    @Transactional
    public void affecterPermisAClient(Long idPermis, Long idClient) {
        Client c = clientRepository.findById(idClient).get();
        Permis p = permisRepository.findById(idPermis).get();
        c.setPermis(p);
    }

    // ===== ManyToMany : parent = Vehicule (sans mappedBy) =====
    @Transactional
    public void affecterEquipementAVehicule(Long idEquipement, Long idVehicule) {
        Vehicule v = vehiculeRepository.findById(idVehicule).get();
        Equipement e = equipementRepository.findById(idEquipement).get();
        v.getEquipements().add(e);            // ajoute une ligne dans la table de jointure
    }

    @Transactional
    public void desaffecterEquipement(Long idEquipement, Long idVehicule) {
        Vehicule v = vehiculeRepository.findById(idVehicule).get();
        Equipement e = equipementRepository.findById(idEquipement).get();
        v.getEquipements().remove(e);         // supprime la ligne de la table de jointure
    }

    // ===== AJOUTER un objet nouveau ET l'affecter en même temps =====
    public Vehicule ajouterEtAffecter(Vehicule v, Long idAgence) {
        Agence a = agenceRepository.findById(idAgence).get();
        v.setAgence(a);                       // le nouveau véhicule (parent) pointe vers l'agence
        return vehiculeRepository.save(v);    // ici save est nécessaire : l'objet est NOUVEAU
    }
}
```

## 6. Le tableau résumé
| Relation | Parent | Affecter | Désaffecter |
|---|---|---|---|
| ManyToOne / OneToMany bi | côté `@ManyToOne` | `fils.setParent(p)` | `setX(null)` |
| OneToMany uni | côté `@OneToMany` | `liste.add(x)` | `liste.remove(x)` |
| OneToOne | côté sans `mappedBy` | `setX(x)` | `setX(null)` |
| ManyToMany | côté sans `mappedBy` | `liste.add(x)` | `liste.remove(x)` |

👉 **Un objet seul** → `set`. **Une liste** → `add` / `remove`.

> 💡 **À savoir**
> **`save()` ou pas ?** Un objet **lu** avec `findById` dans une méthode `@Transactional` est enregistré **tout seul** à la fin. Un objet **nouveau** (`new`, ou reçu en JSON) n'est pas encore connu d'Hibernate : il faut `save()`. Mettre les deux ne fait **aucun mal**. Si tu hésites, écris `@Transactional` **et** `save(parent)`.
> `.get()` sur un `Optional` vide lance `NoSuchElementException`. C'est accepté en TP, mais `.orElseThrow(() -> new RuntimeException("Véhicule introuvable"))` est plus propre.
> Pour un objet **créé avec `new`**, la liste vaut `null`, donc `add()` lance une **NullPointerException**. Initialise-la dans l'entité : `private Set<Equipement> equipements = new HashSet<>();`.

## ✅ À retenir
1. Affecter = relier, désaffecter = délier.
2. **Toujours sur le parent** (sans `mappedBy`). Sinon : pas d'erreur, mais rien en base.
3. 4 étapes : findById → trouver le parent → set/add/remove → `@Transactional`.
4. `@Transactional` = tout ou rien, et enregistrement automatique des objets lus.
5. Un objet nouveau → `save()` obligatoire.

## 🧠 Petit test
Les entités sont `Reservation` (`@ManyToOne Client client`) et `Client` (`@OneToMany(mappedBy="client") List<Reservation> reservations`).

1. Qui est le parent ?
2. Écris `affecterReservationAClient(Long idRes, Long idClient)`.

### Réponses
1. `Reservation`, car c'est le côté `@ManyToOne`, sans `mappedBy`.
2. Le code :

```java
@Transactional
public void affecterReservationAClient(Long idRes, Long idClient) {
    Reservation r = reservationRepository.findById(idRes).get();
    Client c = clientRepository.findById(idClient).get();
    r.setClient(c);
}
```

---
[← Cours précédent](07_JPQL.md) · [Sommaire](../README.md) · [Cours suivant →](09_API_REST_et_Swagger.md)
