# Cours 7 : JPQL

## 1. Pourquoi JPQL ?
Les Keywords deviennent **illisibles** quand la requête est compliquée :
`findByAgenceVilleAndPrixParJourLessThanAndCarburantOrderByMarqueAsc(...)` 😵

👉 On écrit alors la requête **soi-même**, avec `@Query`.

## 2. JPQL c'est quoi ?
**JPQL** (Java Persistence Query Language) ressemble au SQL, mais :

| SQL | JPQL |
|---|---|
| utilise les noms des **tables** et des **colonnes** | utilise les noms des **classes** et des **attributs Java** |
| `SELECT * FROM vehicule WHERE prix_par_jour < 100` | `SELECT v FROM Vehicule v WHERE v.prixParJour < 100` |

⚠️ En JPQL : `Vehicule` avec une **majuscule** (c'est la classe), `v` est un **alias** obligatoire, et il n'y a **pas de `*`**.

## 3. Les exemples (AutoLoc)
```java
public interface VehiculeRepository extends JpaRepository<Vehicule, Long> {

    // 1. Paramètre nommé :prix, relié par @Param
    @Query("SELECT v FROM Vehicule v WHERE v.prixParJour < :prix")
    List<Vehicule> pasChers(@Param("prix") float prix);

    // 2. Paramètre par position ?1, ?2 (1er paramètre, 2e paramètre)
    @Query("SELECT v FROM Vehicule v WHERE v.marque = ?1 AND v.carburant = ?2")
    List<Vehicule> parMarqueEtCarburant(String marque, TypeCarburant c);

    // 3. Jointure : on suit l'ATTRIBUT de la relation (v.agence), pas une clé étrangère
    @Query("SELECT v FROM Vehicule v JOIN v.agence a WHERE a.ville = :ville")
    List<Vehicule> parVille(@Param("ville") String ville);

    // 4. Fonction d'agrégation
    @Query("SELECT COUNT(v) FROM Vehicule v WHERE v.carburant = :c")
    long compterParCarburant(@Param("c") TypeCarburant c);

    // 5. LIKE
    @Query("SELECT v FROM Vehicule v WHERE v.marque LIKE %:texte%")
    List<Vehicule> marqueContient(@Param("texte") String texte);

    // 6. MODIFIER : @Modifying + @Transactional obligatoires
    @Modifying
    @Transactional
    @Query("UPDATE Vehicule v SET v.prixParJour = v.prixParJour * 1.1 WHERE v.carburant = :c")
    int augmenterPrix(@Param("c") TypeCarburant c);   // renvoie le nombre de lignes modifiées

    // 7. SUPPRIMER
    @Modifying
    @Transactional
    @Query("DELETE FROM Vehicule v WHERE v.agence IS NULL")
    int supprimerSansAgence();

    // 8. SQL NATIF : du vrai SQL, avec les noms des TABLES
    @Query(value = "SELECT * FROM vehicule WHERE prix_par_jour < :prix", nativeQuery = true)
    List<Vehicule> pasChersSql(@Param("prix") float prix);
}
```

## 4. Les règles à retenir
| Règle | Détail |
|---|---|
| Noms | **Classe** et **attributs Java**, jamais les tables |
| Alias | Obligatoire : `FROM Vehicule v` |
| Paramètres | `:nom` + `@Param("nom")`, **ou** `?1`, `?2` dans l'ordre |
| Jointure | `JOIN v.agence a` (on suit l'attribut de la relation) |
| UPDATE / DELETE | `@Modifying` + `@Transactional` |
| Vrai SQL | `nativeQuery = true` (noms des tables et des colonnes) |
| Pas de `INSERT` | JPQL ne fait pas d'INSERT : on utilise `save()` |

## 5. Keywords, JPQL ou SQL natif ?
| | Quand l'utiliser |
|---|---|
| **Keywords** | Requête simple (1 ou 2 conditions) |
| **JPQL** | Requête complexe : jointures, calculs, update/delete |
| **SQL natif** | Une fonction propre à MySQL, que JPQL ne connaît pas |

> 💡 **À savoir**
> L'erreur n°1 en JPQL : écrire `FROM vehicule` (le nom de la table) ou `v.prix_par_jour` (le nom de la colonne). L'application **ne démarre pas** et affiche `Vehicule is not mapped` ou `could not resolve property`. Pense « Java », pas « base de données ».
> Sans `@Modifying`, Spring croit que ta requête UPDATE est un SELECT, et elle plante. Sans `@Transactional`, la modification est refusée (`TransactionRequiredException`).

## ✅ À retenir
1. `@Query` + JPQL = une requête écrite avec **les noms Java**.
2. Paramètres : `:nom` + `@Param`, ou `?1`.
3. Jointure par l'attribut : `JOIN v.agence a`.
4. UPDATE / DELETE → `@Modifying` + `@Transactional`.
5. `nativeQuery = true` → du vrai SQL.

## 🧠 Petit test
Écris la requête JPQL :

1. Les véhicules d'une marque donnée, triés par prix croissant.
2. Les agences qui ont plus de 5 véhicules (`Agence` a l'attribut `Set<Vehicule> vehicules`).

### Réponses
1. `@Query("SELECT v FROM Vehicule v WHERE v.marque = :m ORDER BY v.prixParJour ASC") List<Vehicule> parMarqueTriee(@Param("m") String m);`
2. `@Query("SELECT a FROM Agence a WHERE SIZE(a.vehicules) > 5") List<Agence> grandesAgences();`
   - Autre solution : `SELECT a FROM Agence a JOIN a.vehicules v GROUP BY a HAVING COUNT(v) > 5`

---
[← Cours précédent](06_Repository_et_Keywords.md) · [Sommaire](../README.md) · [Cours suivant →](08_Affectation_et_desaffectation.md)
