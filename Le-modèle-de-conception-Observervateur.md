# Introduction

Les design patterns sont des solutions éprouvées à des problèmes courants en programmation orientée objet.

L'Observateur est un patron de conception comportemental qui permet à certains objets d'envoyer des notifications concernant leur état à d'autres objets.

# Définition du pattern Observateur

Un **Observer** définit une relation entre objets.
* Un objet appelé 'Sujet' détient un état.
* Plusieurs 'Observateurs' veulent être informés des changements de cet état.
* Lorsqu'un changement se produit, le sujet notifie automatiquement ses observateurs.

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
#### Sujet

Le Sujet joueur contient les états:
* vie
* faim
* XP

#### Observateur

* HUD, barre de vie, barre d'XP, barre de faim, effet de potion, etc.

Chaque Observer veut être avertie quand l'état du joueur change.