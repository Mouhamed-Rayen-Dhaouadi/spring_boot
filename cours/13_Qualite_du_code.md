# Cours 13 : la qualité du code

## 1. Pourquoi c'est important ?
Du code qui **marche** n'est pas forcément du **bon code**. S'il est mal écrit, chaque modification prend plus de temps et crée de nouveaux bugs.

👉 La **qualité** se mesure avec des **outils** et des **chiffres** (les métriques).

## 2. Les problèmes que les outils trouvent
| Type | C'est quoi | Exemple |
|---|---|---|
| **Bug** | Une erreur qui va **mal fonctionner** | `findById(id).get()` sans vérifier → crash si l'id n'existe pas |
| **Vulnérabilité** | Une **faille de sécurité** | Un mot de passe écrit en clair dans le code |
| **Security Hotspot** | Un endroit **sensible** à vérifier par un humain | Une requête SQL construite à la main |
| **Code Smell** (mauvaise odeur) | Ça marche, mais c'est **mal écrit** et difficile à maintenir | Une méthode de 200 lignes, une variable inutilisée, un `System.out.println` oublié |

## 3. Les outils
| Outil | Rôle | Où |
|---|---|---|
| **SonarLint** | Analyse **pendant que tu codes** et souligne les problèmes | Un **plugin** de l'IDE (IntelliJ, VS Code) |
| **SonarQube** | Analyse **tout le projet** et affiche un tableau de bord | Un **serveur** (pour l'équipe) |
| **JaCoCo** | Mesure la **couverture de tests** | Un plugin Maven |
| **JUnit / Mockito** | Écrire les **tests unitaires** / créer de **faux objets** pour tester | Des bibliothèques |
| **JMeter** | Tester la **performance** : beaucoup d'utilisateurs en même temps | Un logiciel à part |

👉 L'image : **SonarLint** = le **correcteur d'orthographe** de Word (pendant que tu écris). **SonarQube** = le **professeur** qui corrige toute la copie à la fin.

## 4. Les métriques à connaître ⭐

### a) La couverture de code (JaCoCo)
Le **pourcentage du code exécuté par les tests**. Avec 80 % de couverture, 20 % du code n'est jamais testé.

### b) La complexité cyclomatique
Le **nombre de chemins différents** dans une méthode.

**La formule simple :** le nombre de **décisions** (`if`, `else if`, `for`, `while`, `case`, `&&`, `||`, `?:`) **+ 1**.

```java
public double prix(int jours, boolean weekend) {   // départ : 1
    double p = jours * 80;
    if (jours > 7) {                               // +1 → 2
        p = p * 0.9;
    }
    if (weekend && jours < 3) {                    // if +1, && +1 → 4
        p = p * 1.2;
    }
    return p;
}
// complexité cyclomatique = 4
```

👉 Plus elle est **élevée**, plus la méthode est **difficile à comprendre et à tester**. Elle donne aussi le **nombre minimum de tests** pour couvrir tous les chemins.

### c) La complexité cognitive
Elle mesure à quel point le code est **difficile à lire pour un humain**. Contrairement à la cyclomatique, elle **pénalise l'imbrication** : un `if` dans un `for` dans un `if` coûte plus cher que 3 `if` à la suite.

### d) La duplication
Le **pourcentage de code copié-collé**. Si tu corriges un bug dans une copie, tu oublies l'autre.

### e) La dette technique
C'est le **temps qu'il faudrait pour corriger tous les problèmes**. SonarQube l'affiche, par exemple « 3 jours ».

👉 L'image : comme un **prêt**. Chaque raccourci rapide (code sale pour aller vite) est un **emprunt**. Plus tu attends, plus les **intérêts** montent : chaque modification devient plus lente.

### f) Les notes de A à E
SonarQube donne une note de **A** (très bien) à **E** (très mauvais) pour la **fiabilité** (bugs), la **sécurité** (vulnérabilités) et la **maintenabilité** (code smells et dette).

### g) Le Quality Gate (la « porte de qualité »)
Un **ensemble de conditions minimales** pour que le projet soit accepté. Par exemple : couverture ≥ 80 %, 0 bug grave, duplication < 3 %. Si une condition échoue, le projet est **refusé** (« Failed »).

## 5. Les tests de performance (JMeter)
**JMeter** simule **beaucoup d'utilisateurs** qui appellent ton API en même temps (par exemple 500 requêtes sur `GET /vehicule/all`). Il mesure :

- le **temps de réponse** (combien de millisecondes) ;
- le **débit** (combien de requêtes par seconde) ;
- le **taux d'erreur** (combien de requêtes échouent).

| Test | Question |
|---|---|
| **Charge** | Ça tient avec le nombre normal d'utilisateurs ? |
| **Stress** | À partir de quand ça casse ? |

## 6. Les corrections les plus fréquentes en Spring
| Problème signalé | Correction |
|---|---|
| `Optional.get()` sans vérifier | `.orElseThrow(...)` ou `.orElse(null)` |
| `System.out.println` | Un logger : `@Slf4j` puis `log.info(...)` |
| Injection par champ `@Autowired` | Injection par constructeur (cours 3) |
| Variable ou import inutilisé | Le supprimer |
| Méthode trop longue ou trop complexe | La découper en petites méthodes |
| Mot de passe dans le code | Le mettre dans `application.properties` ou une variable d'environnement |

> 💡 **À savoir**
> SonarLint signale **tout seul** plusieurs choses vues dans les cours précédents : l'injection par champ (cours 3), `Optional.get()` (cours 8), `@Data` sur une entité (cours 4). Les règles de qualité sont **les bonnes pratiques du module, vérifiées par une machine**.
> **Une couverture élevée ne veut pas dire que le code est bon.** Un test peut exécuter une ligne sans vérifier son résultat (sans `assert`). La couverture dit « ce code a été exécuté », pas « ce code est juste ».

## ✅ À retenir
1. 4 types de problèmes : **Bug, Vulnérabilité, Security Hotspot, Code Smell**.
2. **SonarLint** (dans l'IDE, en direct), **SonarQube** (serveur, tout le projet), **JaCoCo** (couverture), **JMeter** (performance).
3. Complexité cyclomatique = nombre de décisions **+ 1**.
4. Complexité cognitive = la difficulté de **lecture** (elle pénalise l'imbrication).
5. Dette technique = le **temps pour tout corriger**.
6. Quality Gate = les **conditions minimales** pour accepter le projet.

## 🧠 Petit test
1. Quelle est la complexité cyclomatique de ce code ?

```java
if (a > 0) { ... } else if (a < 0) { ... } else { ... }
for (int i = 0; i < n; i++) { ... }
```

2. Une variable déclarée mais jamais utilisée : est-ce un bug, une vulnérabilité ou un code smell ?
3. Quel outil utiliser pour savoir si l'API tient avec 1000 utilisateurs ?

### Réponses
1. **4** : `if` (+1), `else if` (+1), `for` (+1), plus 1 au départ. Le `else` ne compte pas : ce n'est pas une nouvelle décision.
2. Un **code smell** : ça marche, mais c'est mal écrit.
3. **JMeter**.

---
[← Cours précédent](12_Design_Patterns.md) · [Sommaire](../README.md) · [Cours suivant →](14_Spring_Scheduler.md)
