# Cours 5 : les relations entre tables

## 1. Les 4 types de relations (AutoLoc)
| Relation | Exemple | Lecture |
|---|---|---|
| `@OneToOne` | Client ↔ Permis | 1 client a **1** permis |
| `@OneToMany` | Agence → Véhicules | 1 agence a **plusieurs** véhicules |
| `@ManyToOne` | Véhicule → Agence | **Plusieurs** véhicules sont dans 1 agence |
| `@ManyToMany` | Véhicule ↔ Équipement (GPS, siège bébé…) | Plusieurs ↔ plusieurs |

👉 `OneToMany` et `ManyToOne` sont **la même relation, vue des deux côtés**.

## 2. Unidirectionnelle ou bidirectionnelle
- **Unidirectionnelle** : un seul côté connaît l'autre (l'agence connaît ses véhicules, mais pas l'inverse).
- **Bidirectionnelle** : les deux se connaissent. On ajoute **`mappedBy`** d'un côté.

## 3. La règle d'or : le parent et le fils ⭐
- **Parent** (côté propriétaire) = celui qui a la **clé étrangère** en base. Il **n'a pas** `mappedBy`.
- **Fils** (côté inverse) = celui qui porte **`mappedBy`**.
- `mappedBy = "nomAttribut"` veut dire : « la relation est déjà gérée par l'attribut `nomAttribut` de l'autre classe ».

Où mettre `mappedBy` ?

| Relation | `mappedBy` va sur… | Le parent est… |
|---|---|---|
| OneToMany / ManyToOne | **toujours** le `@OneToMany` | le côté `@ManyToOne` (il a la clé étrangère) |
| OneToOne | un des deux côtés, **au choix** | l'autre côté |
| ManyToMany | un des deux côtés, **au choix** | l'autre côté (crée la table de jointure) |

## 4. Les 8 cas, avec le code
Il y a 4 relations × 2 directions = 8 cas. Mais **OneToMany bi et ManyToOne bi sont exactement le même code** (une seule relation vue des deux côtés), donc on a en réalité **7 codes différents**.

Pour chaque cas : le code, ce qu'Hibernate crée en base, et qui est le parent.

### Cas 1 : OneToOne unidirectionnelle
Le client connaît son permis. Le permis ne connaît pas son client.

```java
@Entity
public class Client {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idClient;
    @OneToOne
    private Permis permis;          // seul Client a l'attribut
}

@Entity
public class Permis {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idPermis;
    private String numero;          // aucun attribut vers Client
}
```

- **En base :** `client (id_client, permis_id_permis)` ← clé étrangère dans client
- **Parent :** Client (il a la clé étrangère)

### Cas 2 : OneToOne bidirectionnelle
Les deux se connaissent.

```java
@Entity
public class Client {
    @OneToOne
    private Permis permis;                  // PARENT (pas de mappedBy)
}

@Entity
public class Permis {
    @OneToOne(mappedBy = "permis")          // FILS : "géré par l'attribut permis de Client"
    private Client client;
}
```

- **En base :** exactement **la même chose** que le cas 1. `mappedBy` n'ajoute **aucune colonne**.
- **Parent :** Client

### Cas 3 : OneToMany unidirectionnelle
L'agence connaît ses véhicules. Le véhicule ne connaît pas son agence.

```java
@Entity
public class Agence {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idAgence;
    @OneToMany
    private Set<Vehicule> vehicules;        // seule Agence a l'attribut
}

@Entity
public class Vehicule {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idVehicule;                // aucun attribut vers Agence
}
```

- **En base :** ⚠️ une **table de jointure** `agence_vehicules (agence_id_agence, vehicules_id_vehicule)`
- **Parent :** Agence (le seul côté, donc c'est lui qui gère)

### Cas 4 : ManyToOne unidirectionnelle
Le véhicule connaît son agence. L'agence ne connaît pas ses véhicules.

```java
@Entity
public class Vehicule {
    @ManyToOne
    private Agence agence;                  // seul Vehicule a l'attribut
}

@Entity
public class Agence {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idAgence;                  // pas de liste de véhicules
}
```

- **En base :** `vehicule (id_vehicule, agence_id_agence)` ← clé étrangère dans vehicule
- **Parent :** Vehicule

### Cas 5 et 6 : OneToMany bidirectionnelle = ManyToOne bidirectionnelle
C'est **le même code** : il suffit de mettre ensemble les cas 3 et 4, puis d'ajouter `mappedBy` sur `@OneToMany`.

```java
@Entity
public class Agence {
    @OneToMany(mappedBy = "agence")         // FILS : toujours le @OneToMany
    private Set<Vehicule> vehicules;
}

@Entity
public class Vehicule {
    @ManyToOne                              // PARENT : toujours le @ManyToOne
    private Agence agence;
}
```

- **En base :** `vehicule (id_vehicule, agence_id_agence)`, comme au cas 4. **Pas de table de jointure** : c'est `mappedBy` qui l'évite.
- **Parent :** Vehicule

### Cas 7 : ManyToMany unidirectionnelle
Le véhicule connaît ses équipements (GPS, siège bébé…). L'équipement ne connaît pas les véhicules.

```java
@Entity
public class Vehicule {
    @ManyToMany
    private Set<Equipement> equipements;    // seul Vehicule a l'attribut
}

@Entity
public class Equipement {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idEquipement;
    private String nom;                     // aucun attribut vers Vehicule
}
```

- **En base :** une table de jointure `vehicule_equipements (vehicule_id_vehicule, equipements_id_equipement)`
- **Parent :** Vehicule

### Cas 8 : ManyToMany bidirectionnelle
```java
@Entity
public class Vehicule {
    @ManyToMany                             // PARENT (choisi par nous)
    private Set<Equipement> equipements;
}

@Entity
public class Equipement {
    @ManyToMany(mappedBy = "equipements")   // FILS
    private Set<Vehicule> vehicules;
}
```

- **En base :** **une seule** table de jointure, comme au cas 7. ⚠️ Sans `mappedBy`, Hibernate créerait **deux** tables de jointure, une par côté.
- **Parent :** Vehicule

### Le tableau qui résume les 8 cas
| Cas | Où est le lien en base ? | Parent | `mappedBy` sur… |
|---|---|---|---|
| 1. OneToOne uni | clé étrangère dans Client | Client | — |
| 2. OneToOne bi | clé étrangère dans Client | Client | Permis |
| 3. OneToMany uni | ⚠️ table de jointure | Agence | — |
| 4. ManyToOne uni | clé étrangère dans Vehicule | Vehicule | — |
| 5-6. OneToMany / ManyToOne bi | clé étrangère dans Vehicule | Vehicule | Agence (`@OneToMany`) |
| 7. ManyToMany uni | table de jointure | Vehicule | — |
| 8. ManyToMany bi | table de jointure (une seule) | Vehicule | Equipement |

**Comment lire n'importe quelle relation (méthode en 3 questions) :**

1. Combien d'attributs ? Un seul → **uni**. Deux (un de chaque côté) → **bi**.
2. En bi, celui qui a `mappedBy` est le **fils**. L'autre est le **parent**.
3. Le parent a la **clé étrangère** (ou crée la table de jointure en ManyToMany).

## 5. Cascade : propager une action
Par défaut, **rien n'est propagé**. Avec une cascade, l'action faite sur le parent se fait **aussi** sur les objets liés.

| CascadeType | Effet |
|---|---|
| `PERSIST` | Enregistrer le parent enregistre aussi les objets liés |
| `MERGE` | Mettre à jour le parent met aussi à jour les objets liés |
| `REMOVE` | Supprimer le parent supprime aussi les objets liés |
| `REFRESH` | Recharge depuis la base |
| `DETACH` | Détache du contexte de persistance (Hibernate ne suit plus l'objet) |
| `ALL` | Tout ça à la fois |

Exemple : avec `@OneToOne(cascade = CascadeType.ALL)` sur `permis`, un seul `save(client)` enregistre **le client et son permis**.

**orphanRemoval = true** : si tu **retires** un objet de la liste du parent, il est **supprimé de la base**.

## 6. Fetch : quand charger les objets liés ?
| Relation | Par défaut |
|---|---|
| `@OneToOne`, `@ManyToOne` | **EAGER** (chargé tout de suite) |
| `@OneToMany`, `@ManyToMany` | **LAZY** (chargé seulement quand on y accède) |

👉 Moyen mnémotechnique : **…ToOne = EAGER**, **…ToMany = LAZY**. Une liste peut être énorme, alors on ne la charge que si besoin.

On peut le changer : `@ManyToOne(fetch = FetchType.LAZY)`.

> 💡 **À savoir**
> **Pourquoi « parent = clé étrangère » est si important :** Hibernate n'enregistre la relation **que depuis le parent**. Si tu fais seulement `agence.getVehicules().add(v)` (le côté fils), **rien n'est écrit en base**. Il faut `v.setAgence(agence)`. C'est tout le sujet du cours 8 (affectation).
> `mappedBy` **ne crée jamais de colonne**. Il dit à Hibernate : « ne crée rien de ce côté, c'est l'autre qui gère ». C'est pour ça que les cas 1 et 2 donnent la même base.
> N'appelle pas une entité `Option` : `OPTION` est un **mot réservé de MySQL**, la création de la table peut planter. Utilise `Equipement`.
> En bidirectionnel, la boucle Agence → Vehicule → Agence… fait **planter le JSON** de l'API. Au cours 9, on la casse avec `@JsonIgnore` sur le côté fils.
> Les noms de colonnes ci-dessus sont ceux que Hibernate génère **par défaut**, à peu près. On peut les changer avec `@JoinColumn(name = "...")`.

## ✅ À retenir
1. 4 relations : OneToOne, OneToMany, ManyToOne, ManyToMany.
2. **Parent = clé étrangère, sans `mappedBy`**. **Fils = avec `mappedBy`**.
3. En OneToMany/ManyToOne, `mappedBy` est **toujours sur `@OneToMany`**.
4. ManyToMany → table de jointure. OneToMany **uni** → table de jointure aussi.
5. Cascade : rien par défaut. `ALL` = tout.
6. ToOne = EAGER, ToMany = LAZY.

## 🧠 Petit test
1. Entre Agence (`@OneToMany`) et Vehicule (`@ManyToOne`), qui est le parent ?
2. Que crée Hibernate pour une relation ManyToMany ?
3. Le fetch par défaut de `@OneToMany` ?
4. Lis ce code : uni ou bi ? Qui est le parent ? Que crée Hibernate en base ?

```java
@Entity class Reservation { @ManyToOne private Client client; }
@Entity class Client { @OneToMany(mappedBy = "client") private List<Reservation> reservations; }
```

### Réponses
1. Vehicule (`@ManyToOne`), car c'est lui qui a la clé étrangère.
2. Une table de jointure.
3. LAZY.
4. C'est **bidirectionnel** (les deux classes ont un attribut). Le **parent est Reservation** (`@ManyToOne`, sans `mappedBy`). En base : une colonne `client_id_client` dans la table `reservation`.

---
[← Cours précédent](04_Entites_JPA.md) · [Sommaire](../README.md) · [Cours suivant →](06_Repository_et_Keywords.md)
