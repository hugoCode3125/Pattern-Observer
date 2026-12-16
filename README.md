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

## Diagramme de classes

```mermaid
classDiagram
    class Observable {
        <<interface>>
        +subscribe(observer)
        +unsubscribe(observer)
        +notifyObservers()
    }
    class Observer {
        <<interface>>
        +update(obs)
    }
    class ObservableImpl {
        -int state
        -List~Observer~ observers
        +subscribe(observer)
        +unsubscribe(observer)
        +notifyObservers()
        +setState(state)
    }
    class ObserverImpl {
        +update(obs)
    }
    class ObserverImpl2 {
        -List~Integer~ history
        +update(obs)
    }
    class Main {
        +main(args)
    }
    ObservableImpl ..|> Observable
    ObserverImpl ..|> Observer
    ObserverImpl2 ..|> Observer
    ObservableImpl o-- Observer
    Observer ..> Observable
    Main ..> ObservableImpl
    Main ..> ObserverImpl
    Main ..> ObserverImpl2
```

`ObservableImpl` est le sujet qui garde la liste des observateurs et les notifie à chaque changement d'état. `ObserverImpl` affiche la valeur reçue, `ObserverImpl2` en garde l'historique et affiche la moyenne.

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
