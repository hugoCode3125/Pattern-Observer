# Pattern-Observer

Implémentation du design pattern Observer avec un sujet observable et deux observateurs concrets.

## Fonctionnalités

- Interface `Observable` et son implémentation `ObservableImpl` qui gère une liste d'observateurs.
- Méthodes `subscribe`, `unsubscribe` et `notifyObservers` appelée à chaque `setState`.
- Interface `Observer` avec la méthode `update(Observable)`.
- `ObserverImpl` qui affiche la nouvelle valeur de l'état.
- `ObserverImpl2` qui conserve l'historique des états et affiche leur moyenne.
- `Main` qui abonne les deux observateurs, change l'état puis désabonne le premier.

## Stack technique

- Java 25
- Maven

## Architecture

Le code est dans le package `ma.horse.obs`. `ObservableImpl` stocke un entier `state` et une liste d'`Observer`. `setState` met à jour la valeur puis notifie chaque observateur avec une référence vers le sujet. Les observateurs lisent l'état via `getState`.

## Installation et lancement

Prérequis : Java 25 et Maven.

Compiler le projet :

```bash
mvn compile
```

Exécuter la classe `ma.horse.Main` depuis l'IDE ou avec la commande :

```bash
mvn exec:java -Dexec.mainClass=ma.horse.Main
```

## Auteur

Hugues Ouedraogo, élève-ingénieur ENSET Mohammedia
