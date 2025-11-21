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

## Exemple