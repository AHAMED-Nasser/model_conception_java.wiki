# Introduction

Les design patterns sont des solutions éprouvées à des problèmes courants en programmation orientée objet.

L'Observateur est un patron de conception comportemental qui permet à certains objets d'envoyer des notifications concernant leur état à d'autres objets.

# Définition du pattern Observer

Un **Observer** définit une relation entre objets.
* Un objet appelé 'Sujet' détient un état.
* Plusieurs 'Observateurs' veulent être informés des changements de cet état.
* Lorsqu'un changement se produit, le sujet notifie automatiquement ses observateurs.

# Quel problème résout le paterne Observer ?

**Comment peut-on faire pour que plusieurs objets soient automatiquement informés lorsqu'un autre objet change d'état, sans créer de dépendance forte entre eux ?**

# De quelle connaissance se base ce paterne ?

Le paterne Observer se base sur les points suivants :

* **Le couplage** : Le couplage fort se produit lorsque deux classes sont fortement liées et dépendent étroitement l'une de l'autre. On veut éviter ça.
* **L'encapsulation** : Le sujet et les observateurs doivent cacher leurs détails internes et communiquer via des interfaces.
* **Les interfaces** : L’Observer repose presque toujours sur des interfaces comme :

```java
interface Observer { void update(); }
interface Subject { void notifyObservers(); }
```

* **Les listes d'objets** : Le sujet doit stocker une liste d'Observer (souvent de type ```List<Observer>```)
```java
private List<Observer> observers = new ArrayList<>();
```
* **Les appels de méthodes** : Quand le sujet change, il appelle la méthode update() des observateurs.
```java
public void notifyObservers() {
    for (Observer o : observers) {
        o.update();
    }
}
```
* **Le principe de responsabilité unique (SRP)** : Stipule qu'une classe ne devrait avoir qu'une seule raison de changer et une seule responsabilité.



# Quand utiliser ce modèle ?

On utilise **Observer** lorsque plusieurs objets doivent réagir automatiquement à un changement.
On veut éviter de faire des appels partout dans le code et en plus, on rend le code plus flexible.

On est proche du modèle MVC (Modèle Vue Contrôleur).

## Exemple (Minecraft)

Imaginons un joueur (moi ou vous) dans Minecraft. Il possède :
* des cœurs de vies
* une barre de faim
* une barre d'XP
* un écran HUD (interface affiche)

Dans Minecraft, quand le joueur
* 👉 perd ou gagne de la vie
* 👉 perd ou gagne de l'XP
* 👉 perd ou gagne des bar de faim...

L'interface HUD se met automatiquement à jours.

C'est exactement le pattern Observer.

### Les rôles Observateur/Sujet dans Minecraft
#### Les Sujet

Le Sujet joueur contient les états:
* Vie
* Faim
* XP

#### Les Observateur

* HUD
* Barre de vie
* Barre d'XP
* Barre de faim
* Effet de potion
* etc...

Chaque Observer veut être avertie quand l'état du joueur change.<br>

**Imaginons la situation suivante !**<br>
Le joueur fait une chute et perd des points de vies.<br>
Il va se passer ceci :<br>
La classe qui gère le joueur va appelé une méthode qui va avertir l'Observer qui surveil les dégat de chutes de mettre à jour la barre de point de vie.