# Cours 11 : SOLID

**SOLID** = 5 règles pour écrire du code **facile à modifier**, sans tout casser. Chaque lettre correspond à un principe.

## S : Single Responsibility (responsabilité unique)
**Une classe = un seul travail.**

```java
// ❌ une classe qui fait tout
class VehiculeService {
    void ajouter(Vehicule v) { ... }        // métier
    void envoyerEmail(String msg) { ... }   // email
    void genererPdf() { ... }               // PDF
}
// ✅ un travail par classe
class VehiculeService { void ajouter(Vehicule v) { ... } }
class EmailService    { void envoyer(String msg) { ... } }
class PdfService      { void generer() { ... } }
```

👉 Les **couches** (Controller / Service / Repository) appliquent déjà le « S ».

## O : Open / Closed (ouvert / fermé)
**Ouvert à l'extension, fermé à la modification.** Pour ajouter un cas, on **ajoute une classe**, on ne **modifie pas** le code existant.

```java
// ❌ chaque nouveau type oblige à MODIFIER cette méthode
double prix(String type) {
    if (type.equals("STANDARD")) return 80;
    else if (type.equals("LUXE")) return 200;
    // ajouter "SUV" → modifier ici
}
// ✅ un nouveau type = une NOUVELLE classe, sans toucher aux autres
interface Tarif { double prix(); }
class TarifStandard implements Tarif { public double prix() { return 80; } }
class TarifLuxe     implements Tarif { public double prix() { return 200; } }
class TarifSuv      implements Tarif { public double prix() { return 150; } }  // ajout
```

## L : Liskov Substitution (substitution de Liskov)
**Une classe fille doit pouvoir remplacer sa classe mère sans rien casser.**

```java
// ❌ VehiculeElectrique hérite de Vehicule mais casse faireLePlein()
class Vehicule { void faireLePlein() { ... } }
class VehiculeElectrique extends Vehicule {
    void faireLePlein() { throw new UnsupportedOperationException(); }  // surprise !
}
// ✅ on sépare ce qui est différent
interface Rechargeable { void recharger(); }
interface Thermique    { void faireLePlein(); }
```

👉 Si tu dois écrire « cette méthode ne marche pas pour la classe fille », l'héritage est mauvais.

## I : Interface Segregation (séparation des interfaces)
**Plusieurs petites interfaces valent mieux qu'une grosse.** Une classe ne doit pas être obligée d'écrire des méthodes qu'elle n'utilise pas.

```java
// ❌ une grosse interface
interface IGestion { void louer(); void reparer(); void facturer(); }
// le mécanicien doit écrire louer() et facturer() pour rien

// ✅ des petites interfaces
interface ILocation    { void louer(); }
interface IMaintenance { void reparer(); }
interface IFacturation { void facturer(); }
class Mecanicien implements IMaintenance { public void reparer() { ... } }
```

## D : Dependency Inversion (inversion des dépendances) ⭐
**On dépend d'une interface (une abstraction), pas d'une classe concrète.**

```java
private IVehiculeService vehiculeService;        // ✅ dépend du contrat
private VehiculeServiceImpl vehiculeService;     // ❌ dépend d'une classe précise
```

👉 **La DI de Spring** (cours 3) + **les interfaces** = l'application du « D ». C'est la réponse à « pourquoi le contrôleur utilise `IVehiculeService` » (cours 9).

⚠️ Piège d'examen : **DIP** (le principe, le « D » de SOLID) n'est pas la même chose que **DI** (la technique de Spring). La DI **aide à appliquer** le DIP.

## Le tableau résumé
| Lettre | Principe | En une phrase | Dans Spring |
|---|---|---|---|
| **S** | Single Responsibility | Une classe = un travail | Les couches |
| **O** | Open/Closed | Ajouter sans modifier | Une nouvelle implémentation d'une interface |
| **L** | Liskov | La fille remplace la mère sans surprise | Les implémentations respectent le contrat |
| **I** | Interface Segregation | Des petites interfaces | Un service par entité |
| **D** | Dependency Inversion | Dépendre d'une interface | `IVehiculeService` + DI |

> 💡 **À savoir**
> Ton projet Spring applique déjà SOLID sans que tu le saches. Les couches, c'est le **S**. `IVehiculeService` + `@AllArgsConstructor`, c'est le **D**. Pouvoir ajouter `VehiculeServiceImplV2` sans toucher au contrôleur, c'est le **O**. À l'examen, si on te demande « où voyez-vous SOLID dans votre projet ? », c'est la réponse.
> Les principes se **renforcent** : le **D** rend le **O** possible. Comme le contrôleur dépend d'une interface, on peut **ajouter** une implémentation **sans le modifier**.

## ✅ À retenir
**S**ingle (un travail), **O**pen/Closed (ajouter sans modifier), **L**iskov (la fille remplace la mère), **I**nterfaces (petites), **D**ependency (dépendre d'une interface).

## 🧠 Petit test
Quel principe est violé ?

1. `class ReservationService` calcule le prix, enregistre en base **et** envoie des SMS.
2. Pour ajouter un moyen de paiement, il faut modifier un gros `switch`.
3. Le contrôleur contient `private ReservationServiceImpl service;`.

### Réponses
1. **S** : la classe fait trois travaux différents.
2. **O** : il faut modifier le code existant au lieu d'ajouter une classe.
3. **D** : le contrôleur dépend d'une classe concrète au lieu de l'interface `IReservationService`.

---
[← Cours précédent](10_DTO_et_Validation.md) · [Sommaire](../README.md) · [Cours suivant →](12_Design_Patterns.md)
