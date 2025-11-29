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
public interface Observer {
    void update(EventType eventType, double value);
}

public interface Subject {
    void registerObserver(Observer o);
    void removeObserver(Observer o);
    void notifyObservers(String eventType, int value);
}
```

* **Les listes d'objets** : Le sujet doit stocker une liste d'Observer (souvent de type ```List<Observer>```)
```java
private List<Observer> observers = new ArrayList<>();
```
* **Les appels de méthodes** : Quand le sujet change, il appelle la méthode update() des observateurs.
```java
public void notifyObservers(String eventType, int value) {
    for (Observer o : observers) {
        o.update(eventType, value);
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

![ObserverExempleMinecrat](https://github.com/user-attachments/assets/7f4606f4-5fc5-47fb-9a63-2c6e5bc7b5ee)

Ici quand le personnage Steve va tombé, il va perdre des points de vies.<br>
* Ceci aura pour conséquence de lancer la méthode ```void setHealth(int value)``` qui se trouve dans la classe ```Player``` par exemple.
* Dans la méthode ```void setHealth(int value)``` on executer une autre méthode appelé ```void notifyObserver(String eventType, int value)```.
* Cette méthode ```notifyObserver(String eventType, int value)``` est définie dans la classe ```Player```.
* Le rôle de cette méthode est d'aller regarder chaqu'un des ```Observer``` qui sont stocker dans une ```List<Observer>``` et d'executer la méthode ```update()``` de chaque ```Observer```.
* Lors de cette execution, on va faire une vérification et voir si le type d'evenement correspond à la chaine de caractère passer en paramètre de ```void notifyObserver(String eventType, int value)```.
* Si le type correspond, ici par exemple ```"setHealth"```, on va afficher une chaine de caractère.
```java
if (eventType.equals("setHealth")) {
    System.out.println("Point de vie mise à jour : " + value);
}
```
# Exemple du code Minecraft

Voici maintenant une implémentation complète et propre du pattern Observer, appliquée à un joueur (Subject), un HUD (Observer) et un système sonore (Observer).

## Interface observateur

``` java 
package interfaces;

public interface Observateur {
    void update(String eventType, double value);
}
```
## Interface Subject

``` java
package interfaces;

public interface Subject {
    void registerObserver(Observateur o);
    void removeObserver(Observateur o);
    void notifyObservers(String eventType, double value);
}
```
## Classe Player (le Sujet)

``` java
package classes;

import interfaces.Observateur;
import interfaces.Subject;

import java.util.ArrayList;
import java.util.List;

public class Player implements Subject {

    private List<Observateur> observers = new ArrayList<>();

    private int health;
    private double xp;

    @Override
    public void registerObserver(Observateur o) {
        observers.add(o);
    }

    @Override
    public void removeObserver(Observateur o) {
        observers.remove(o);
    }

    @Override
    public void notifyObservers(String eventType, double value) {
        for (Observateur o : observers) {
            o.update(eventType, value);
        }
    }

    // Methods that changes the stat

    public void setHealth(int health) {
        this.health = health;
        notifyObservers("HEALTH", health);
    }

    public void setXP(double xp) {
        this.xp = xp;
        notifyObservers("XP", xp);
    }
}
```

## Classe HUD (Observer)

``` java
package classes;

import interfaces.Observateur;

public class HUD implements Observateur {
    @Override
    public void update(String eventType, double value) {
        if (eventType.equals("HEALTH")) {
            System.out.println("[classes.HUD] Point de vie mise à jour : " + value);
        }

        if (eventType.equals("XP")) {
            System.out.println("[classes.HUD] XP mise à jour : " + value);
        }
    }
}
```

## Classe SoundSystem (Observer)

``` java
package classes;

import interfaces.Observateur;

public class SoundSystem implements Observateur {
    @Override
    public void update(String eventType, double value) {
        if (eventType.equals("HEALTH")) {
            System.out.println("[classes.SoundSystem] bruit de dégât de chute");
        }

        if (eventType.equals("XP")) {
            System.out.println("[classes.SoundSystem] bruit de gain xp");
        }
    }
}
```

## Utilisation dans Main : 

**La classe MinecraftGame illustre comment utiliser le pattern Observer dans un cas pratique inspiré de Minecraft.
Elle met en place un joueur, des observateurs, puis simule des événements du jeu (perte de vie, gain d’XP).** <br>

``` java 
import classes.HUD;
import classes.Player;
import classes.SoundSystem;

public class MinecraftGame {
    public static void main(String[] args) {
        Player steve = new Player();

        HUD mainHud = new HUD();
        SoundSystem son = new SoundSystem();

        steve.registerObserver(mainHud);
        steve.registerObserver(son);

        System.out.println("--- Début de la partie ---");

        // Steve prend des dégâts de chute
        System.out.println("\n Steve tombe de haut");
        steve.setHealth(2);

        // Steve gagne de l'expériences
        System.out.println("\n Steve mine du charbon de haut");
        steve.setXP(0.90);
    }
}
```
## Résultat attendu dans le terminal

```
--- Début de la partie ---

 Steve tombe de haut
[classes.HUD] Point de vie mise à jour : 2.0
[classes.SoundSystem] bruit de dégât de chute

 Steve mine du charbon de haut
[classes.HUD] XP mise à jour : 0.9
[classes.SoundSystem] bruit de gain xp
```