# Cours 4 : les entités JPA

## 1. L'idée en une phrase
**Une classe Java = une table** dans la base. **Un objet = une ligne** de cette table.

```
Classe Vehicule      →  table vehicule
attribut marque      →  colonne marque
objet new Vehicule() →  une ligne
```

## 2. Comment on est arrivé là (la chaîne à connaître)
| Outil | C'est quoi | Problème ou avantage |
|---|---|---|
| **JDBC** | Tu écris le SQL **à la main** en Java | Long, répétitif, erreurs fréquentes |
| **ORM** | **Object-Relational Mapping** : l'**idée** de relier les objets aux tables, automatiquement | Plus de SQL à écrire |
| **JPA** | La **norme** pour faire de l'ORM en Java : elle définit les **annotations** et les **règles** (comment enregistrer, comment chercher) | Ce n'est qu'une norme, elle ne fait rien seule |
| **Hibernate** | L'**outil** qui applique JPA (l'implémentation) | C'est lui qui génère le SQL |
| **Spring Data JPA** | Une couche au-dessus de JPA et Hibernate | Tu n'écris même plus les requêtes simples (cours 6) |

⚠️ Piège d'examen : **JPA = la norme**, **Hibernate = l'implémentation**, **ORM = l'idée**.

## 3. Une entité complète (AutoLoc)
```java
@Entity                                   // cette classe est une table
@Table(name = "vehicule")                 // nom de la table (optionnel)
@Getter @Setter                           // Lombok : génère les getters et setters
@NoArgsConstructor @AllArgsConstructor    // Lombok : constructeur vide et constructeur complet
public class Vehicule {

    @Id                                                   // clé primaire
    @GeneratedValue(strategy = GenerationType.IDENTITY)   // auto-incrément MySQL
    private Long idVehicule;

    @Column(name = "immat", unique = true, nullable = false, length = 20)
    private String immatriculation;       // colonne avec contraintes

    private String marque;                // sans @Column : colonne "marque" créée quand même

    private float prixParJour;

    @Enumerated(EnumType.STRING)          // enregistre "DIESEL" (texte), pas 0 (numéro)
    private TypeCarburant carburant;

    @Temporal(TemporalType.DATE)          // date seule, sans l'heure (pour java.util.Date)
    private Date dateMiseEnService;

    @Transient                            // PAS de colonne en base (calculé en Java)
    private int age;
}

public enum TypeCarburant { ESSENCE, DIESEL, ELECTRIQUE }
```

## 4. Les annotations à connaître
| Annotation | Rôle |
|---|---|
| `@Entity` | La classe devient une table (**obligatoire**) |
| `@Id` | La clé primaire (**obligatoire**) |
| `@GeneratedValue` | La valeur de l'id est générée automatiquement |
| `@Table(name=...)` | Change le nom de la table |
| `@Column(...)` | Règle la colonne : `name`, `unique`, `nullable`, `length` |
| `@Enumerated(EnumType.STRING)` | Enregistre un enum sous forme de **texte** |
| `@Temporal` | Le type de date : `DATE`, `TIME`, `TIMESTAMP` |
| `@Transient` | **Pas** enregistré en base |

### Les stratégies de `@GeneratedValue`
| Stratégie | En clair |
|---|---|
| `IDENTITY` ✅ | Auto-incrément de MySQL (1, 2, 3…), celle du cours |
| `AUTO` | Hibernate choisit tout seul (valeur par défaut) |
| `SEQUENCE` | Utilise une séquence (Oracle, PostgreSQL) |
| `TABLE` | Une table spéciale garde le compteur (lent) |

### `EnumType.STRING` ou `ORDINAL` ?
- `ORDINAL` (par défaut) enregistre la **position** : ESSENCE = 0, DIESEL = 1. Si tu ajoutes une valeur au milieu de l'enum, **toutes les données deviennent fausses** ❌.
- `STRING` enregistre le **nom**, `"DIESEL"`. C'est sûr ✅.

## 5. Lombok (moins de code)
| Annotation | Génère |
|---|---|
| `@Getter` / `@Setter` | Les getters et setters |
| `@NoArgsConstructor` | Le constructeur vide (**JPA en a besoin**) |
| `@AllArgsConstructor` | Le constructeur avec tous les attributs |
| `@ToString` | La méthode `toString()` |
| `@Data` | Getter, Setter, ToString, EqualsAndHashCode, RequiredArgsConstructor |
| `@Builder` | Une création lisible : `Vehicule.builder().marque("Kia").build()` |

## 6. Ce qui se passe au démarrage
Avec `ddl-auto=update` (cours 2), Hibernate lit tes `@Entity` et **crée les tables tout seul**. Avec `show-sql=true`, tu vois le SQL dans la console :

```sql
create table vehicule (id_vehicule bigint not null auto_increment,
    immat varchar(20) not null, marque varchar(255), ... primary key (id_vehicule))
```

👉 Remarque : Spring transforme `idVehicule` en `id_vehicule` (camelCase → snake_case).

> 💡 **À savoir**
> **Pourquoi `@NoArgsConstructor` ?** Hibernate crée l'objet vide, puis le remplit avec les données de la base. Sans constructeur vide, la lecture plante.
> **Évite `@Data` sur une entité avec des relations** (cours 5). Son `toString()` appelle les objets liés, qui rappellent le premier… C'est une boucle infinie, qui finit en `StackOverflowError`. Utilise plutôt `@Getter @Setter`.

## ✅ À retenir
1. Classe = table, objet = ligne, attribut = colonne.
2. JDBC (SQL à la main) → ORM (l'idée) → **JPA (la norme)** → **Hibernate (l'outil)** → Spring Data JPA.
3. Obligatoires : `@Entity` et `@Id`.
4. `IDENTITY` = auto-incrément MySQL. `EnumType.STRING` plutôt que `ORDINAL`.
5. `@Transient` = pas de colonne.

## 🧠 Petit test
1. JPA ou Hibernate : lequel est la norme ?
2. Un attribut `age` est calculé en Java. Comment éviter qu'il crée une colonne ?
3. Pourquoi `EnumType.STRING` est-il plus sûr ?

### Réponses
1. JPA est la norme. Hibernate est l'implémentation.
2. Avec `@Transient`.
3. Il enregistre le nom de la valeur. Si tu changes l'ordre de l'enum, les données restent justes.

---
[← Cours précédent](03_IoC_et_Injection_de_dependances.md) · [Sommaire](../README.md) · [Cours suivant →](05_Relations_entre_tables.md)
