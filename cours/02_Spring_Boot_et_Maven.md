# Cours 2 : Spring Boot et Maven

## 1. Spring et Spring Boot : la différence
- **Spring** = une **cuisine** avec tous les outils. Mais avant de cuisiner, tu dois tout brancher et régler toi-même (beaucoup de configuration).
- **Spring Boot** = la même cuisine, **déjà branchée et prête**. Tu arrives et tu cuisines directement.

Spring Boot apporte **3 choses** (question d'examen fréquente) :

| Avantage | En clair |
|---|---|
| **1. Configuration simplifiée** | Tout est réglé automatiquement. Le peu qu'il reste se met dans **un seul fichier** : `application.properties` |
| **2. Serveur embarqué** | Le serveur web (**Tomcat**) est **déjà dans le projet**. Tu cliques sur « Run » et l'application tourne, sans rien installer |
| **3. Les starters** | Une seule dépendance apporte **tout un paquet** de bibliothèques compatibles entre elles |

👉 Un **starter**, c'est comme un **kit repas** : tu demandes « kit pizza », et tu reçois la pâte, la sauce et le fromage, déjà compatibles.

## 2. Maven : c'est quoi ?
Maven est un **outil qui construit ton projet**. Il fait deux grosses choses :

1. **Il télécharge les bibliothèques** dont tu as besoin (les « dépendances », des fichiers `.jar`).
2. **Il compile, teste et emballe** ton projet en un fichier `.jar` prêt à lancer.

Comparaison : Maven, c'est un **robot avec une liste de courses**. La liste de courses, c'est le fichier **`pom.xml`**.

### Où Maven va chercher les bibliothèques ?
- D'abord dans ton **frigo** = le **repository local** (`~/.m2/repository` sur ton PC).
- Si ce n'est pas dans le frigo, il va au **supermarché** = **Maven Central** (sur internet), puis il range une copie dans le frigo.

⚠️ Piège : Maven regarde **toujours le local d'abord**, puis le distant.

## 3. Le fichier `pom.xml` (la liste de courses)
POM = **Project Object Model**. C'est le **cœur** du projet.

```xml
<project>
    <!-- 1. Le "parent" : il gère les versions compatibles pour toi -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.x.x</version>
    </parent>

    <!-- 2. L'identité de TON projet (sa "carte d'identité") -->
    <groupId>tn.esprit</groupId>          <!-- l'organisation -->
    <artifactId>autoloc</artifactId>      <!-- le nom du projet -->
    <version>0.0.1-SNAPSHOT</version>     <!-- la version -->

    <!-- 3. Les dépendances (ce que tu veux utiliser) -->
    <dependencies>
        <dependency>   <!-- pour créer une API REST -->
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>   <!-- pour parler à la base de données -->
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>   <!-- le "câble" vers MySQL -->
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>   <!-- pour écrire moins de code (getters/setters) -->
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
        </dependency>
    </dependencies>
</project>
```

Retiens : **groupId + artifactId + version** = l'adresse unique d'un projet ou d'une bibliothèque.

### Les 4 starters du cours (à connaître)
| Starter | Sert à… |
|---|---|
| **Spring Web** | Créer l'API REST (les contrôleurs) |
| **Spring Data JPA** | Lire et écrire dans la base sans écrire de SQL |
| **MySQL Driver** | Se connecter à MySQL |
| **Lombok** | Générer automatiquement les getters, setters et constructeurs |

### La « portée » (scope) d'une dépendance
C'est **quand** la bibliothèque est utilisée :

- `compile` (par défaut) : partout ;
- `test` : seulement pour les tests ;
- `runtime` : seulement quand l'application tourne (c'est le cas du driver MySQL).

## 4. Le cycle de vie Maven (les étapes du robot)
Les étapes s'exécutent **dans l'ordre** :

```
validate → compile → test → package → verify → install → deploy
```

| Étape | Ce qu'elle fait |
|---|---|
| `validate` | Vérifie que le projet est correct |
| `compile` | Transforme le `.java` en `.class` |
| `test` | Lance les tests |
| `package` | Crée le fichier **`.jar`** |
| `install` | Copie le `.jar` dans ton repository local |
| `deploy` | L'envoie sur un serveur distant |

👉 Si tu demandes `package`, Maven fait **aussi** toutes les étapes d'avant. `mvn clean` vide le dossier `target/`.

## 5. Les dossiers du projet (« convention plutôt que configuration »)
Maven impose **toujours le même rangement**. Pas besoin de le configurer : c'est la **convention over configuration**.

```
autoloc/
├── pom.xml                         ← la liste de courses
├── src/
│   ├── main/
│   │   ├── java/tn/esprit/autoloc/
│   │   │   ├── AutolocApplication.java   ← la classe principale (main)
│   │   │   ├── entities/                 ← les classes = tables (cours 4)
│   │   │   ├── repositories/             ← accès à la base
│   │   │   ├── services/                 ← règles métier
│   │   │   └── controllers/              ← API REST
│   │   └── resources/
│   │       └── application.properties    ← la configuration
│   └── test/java/                  ← les tests
└── target/                         ← le résultat (.class, .jar), créé par Maven
```

Tu reconnais les **couches du cours 1** : entities, repositories, services, controllers.

## 6. La classe principale
```java
@SpringBootApplication     // la "clé de contact" de l'application
public class AutolocApplication {
    public static void main(String[] args) {
        SpringApplication.run(AutolocApplication.class, args);   // démarre tout (et Tomcat)
    }
}
```

`@SpringBootApplication` regroupe 3 annotations :

- `@Configuration` : cette classe peut contenir de la configuration ;
- `@EnableAutoConfiguration` : Spring règle tout automatiquement ;
- `@ComponentScan` : Spring **cherche tes classes** dans ce package **et ses sous-packages**.

⚠️ Erreur très fréquente : si tu mets une classe **en dehors** du package de la classe principale (par exemple `tn.esprit.autre` au lieu de `tn.esprit.autoloc.services`), Spring **ne la trouve pas**.

## 7. Le fichier `application.properties`, ligne par ligne
```properties
# Adresse de la base. Elle est créée si elle n'existe pas.
spring.datasource.url=jdbc:mysql://localhost:3306/autolocdb?createDatabaseIfNotExist=true
# Identifiants MySQL (XAMPP / WAMP : root sans mot de passe)
spring.datasource.username=root
spring.datasource.password=
# Afficher dans la console le SQL généré (pratique pour comprendre)
spring.jpa.show-sql=true
# Créer et mettre à jour les tables automatiquement à partir des classes Java
spring.jpa.hibernate.ddl-auto=update
# Port du serveur (8080 par défaut)
server.port=8089
# Préfixe de toutes les URL : http://localhost:8089/autoloc/...
server.servlet.context-path=/autoloc
```

`ddl-auto` dit à Spring quoi faire avec les tables :

| Valeur | Effet |
|---|---|
| `update` ✅ (celle du cours) | Crée ou modifie les tables, **garde les données** |
| `create` | Supprime et recrée les tables à chaque démarrage (données perdues) |
| `create-drop` | Comme `create`, et supprime tout à l'arrêt |
| `none` | Ne touche à rien |

## 8. Créer le projet (en pratique)
1. Va sur **start.spring.io** (ou dans IntelliJ : New Project → Spring Boot).
2. Choisis : **Maven**, **Java**, **Jar**, **Java 17**.
3. Remplis **Group** = `tn.esprit` et **Artifact** = `autoloc`.
4. Ajoute les 4 dépendances : **Spring Web, Spring Data JPA, MySQL Driver, Lombok**.
5. Clique sur **Generate**, puis ouvre le projet dans IntelliJ.
6. **Démarre MySQL** (dans XAMPP ou WAMP), puis remplis `application.properties`.
7. Lance la classe principale. Dans la console, tu dois voir `Tomcat started on port 8089`.

### Erreurs classiques au démarrage
| Message | Cause |
|---|---|
| `Communications link failure` | MySQL n'est pas démarré |
| `Port 8089 was already in use` | L'application tourne déjà, ou un autre programme utilise ce port |
| `Failed to configure a DataSource` | Il manque l'URL de la base dans `application.properties` |

> 💡 **À savoir**
> Les 3 avantages de Spring Boot répondent à 3 problèmes de Spring classique : trop de configuration (→ auto-configuration), installer un serveur (→ Tomcat embarqué), chercher des versions compatibles (→ starters + parent).
> `ddl-auto=update` explique pourquoi tes **tables apparaissent toutes seules** dans phpMyAdmin : c'est Hibernate qui les crée à partir de tes classes (cours 4).

## ✅ À retenir pour l'examen
1. Spring Boot = **configuration simplifiée + serveur Tomcat embarqué + starters**.
2. Maven = un outil de **build** et de **gestion des dépendances**, configuré par le **`pom.xml`**.
3. Identité d'un projet : **groupId, artifactId, version**.
4. Repository **local** (`.m2`) d'abord, puis **distant** (Maven Central).
5. Cycle : validate → compile → test → **package** (crée le `.jar`) → install → deploy.
6. Convention over configuration : `src/main/java`, `src/main/resources`, `src/test/java`, `target`.

## 🧠 Petit test
1. Quel fichier contient la liste des dépendances ?
2. Tu ajoutes une dépendance : où Maven la cherche-t-il en premier ?
3. Ton `@Service` est dans `tn.esprit.services`, et ta classe principale dans `tn.esprit.autoloc`. Que se passe-t-il ?
4. Avec `ddl-auto=create`, que deviennent tes données au redémarrage ?

### Réponses
1. Le `pom.xml`.
2. Dans le repository local (`~/.m2`), puis sur Maven Central.
3. Spring ne trouve pas le service, car il cherche seulement dans `tn.esprit.autoloc` et ses sous-packages. L'application plante au démarrage.
4. Elles sont perdues : les tables sont supprimées puis recréées.

---
[← Cours précédent](01_Architecture.md) · [Sommaire](../README.md) · [Cours suivant →](03_IoC_et_Injection_de_dependances.md)
