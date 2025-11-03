# Système de Gestion du Temps - TP Design Pattern Observer

## Réalisé par:
- **Nom:** Halimi Mohamed Salah Eddine
- **Spécialité:** SIAD (Systèmes d'Information et Aide à la Décision)
- **École:** École Militaire Polytechnique (EMP)
- **TP:** Design Pattern Observer - Module Architecture Logicielle

## Objectifs du Projet

Ce projet implémente un système de gestion du temps utilisant le Design Pattern Observer avec une architecture modulaire Maven. L'application démontre les principes SOLID et les bonnes pratiques de conception orientée objet.

## Architecture du Projet

### Structure Multi-Modules Maven

```
tp_02/
├── timer-service/              # Interfaces du service de temps
├── time-service-impl/          # Implémentation du service
├── timer-service-client/       # Clients (Horloges & Comptes à rebours)
├── lookup/                     # Service de lookup (Injection de dépendances)
├── launcher/                   # Application principale
└── pom.xml                     # Configuration Maven principale
```

## Composants Techniques

### 1. Interfaces Principales (timer-service)
- `TimerService` - Service principal de gestion du temps
- `TimeChangeProvider` - Contrat pour les observables
- `TimerChangeListener` - Contrat pour les observateurs (étend PropertyChangeListener)

### 2. Implémentation (time-service-impl)
- `DummyTimeServiceImpl` - Implémentation avec Timer et PropertyChangeSupport

### 3. Clients (timer-service-client)
- `Horloge` - Horloge analogique avec interface graphique Swing
- `HorlogeNumerique` - Horloge numérique affichant HH:MM:SS
- `CompteARebours` - Compte à rebours console avec désinscription automatique

### 4. Injection de Dépendances (lookup)
- `Lookup` - Pattern Singleton pour la gestion des services

## Fonctionnalités Implémentées

### Exigences du TP

1. **Pattern Observer** - Implémentation complète avec PropertyChangeSupport
2. **Horloges multiples** - 2 horloges analogiques et 1 horloge numérique synchronisées
3. **Comptes à rebours** - 11 comptes avec valeurs fixes et aléatoires
4. **Désinscription automatique** - Quand les comptes atteignent 0
5. **Abstraction** - Dépendances via interfaces uniquement
6. **Thread-safe** - Gestion sécurisée de la concurrence

### Bonus
- **Interface graphique** - Horloges analogiques et numérique animées avec Swing
- **Architecture modulaire** - Séparation claire des responsabilités
- **Lookup pattern** - Injection de dépendances légère

## Technologies Utilisées

- **Java 8** - Langage de programmation
- **Maven** - Gestion des dépendances et build
- **Swing** - Interface graphique
- **PropertyChangeSupport** - Implémentation thread-safe du pattern Observer

## Installation et Exécution

### Prérequis
- Java JDK 8 ou supérieur
- Apache Maven 3.6+

### Compilation
```bash
cd tp_02
mvn clean compile
```

### Installation des modules
```bash
mvn clean install
```

### Exécution de l'application

#### Option 1: Depuis le module launcher
```bash
cd launcher
mvn exec:java
```

#### Option 2: Depuis la racine
```bash
mvn exec:java -pl launcher
```

#### Option 3: Avec durée spécifique (30 secondes)
```bash
mvn exec:java -pl launcher -Dexec.args="30"
```

#### Option 4: JAR exécutable
```bash
cd launcher
mvn clean package
java -jar target/launcher-0.0.1-jar-with-dependencies.jar
```

## Utilisation

1. **Lancez l'application** - Deux fenêtres d'horloge analogique et une horloge numérique apparaissent
2. **Observez la console** - Les comptes à rebours s'affichent et décrémentent
3. **Fonctionnalités automatiques** :
    - Actualisation horaire chaque seconde
    - Désinscription des comptes terminés
    - Synchronisation de tous les composants

## Composants Graphiques

### Horloge Analogique
- Affichage circulaire avec aiguilles des heures, minutes et secondes
- Marques des heures visibles
- Aiguilles de différentes couleurs et épaisseurs
- Centre rouge marquant le pivot

### Horloge Numérique
- Affichage digital au format HH:MM:SS
- Police Arial 32px en gras
- Texte bleu sur fond noir
- Mise à jour en temps réel

### Comptes à Rebours
- Affichage console uniquement
- Décrémentation automatique chaque seconde
- Désinscription automatique à 0
- Valeurs initiales fixes et aléatoires



### Principes SOLID Respectés
- **S** - Ségrégation des interfaces
- **O** - Ouvert/fermé via l'observable
- **L** - Substitution de Liskov
- **I** - Interfaces spécifiques
- **D** - Inversion de dépendances

### Design Patterns Implémentés
- **Observer** - Notification des changements de temps
- **Singleton** - Service Lookup
- **Dependency Injection** - Injection des services
- **Factory** - Création des composants

## Résultats Attendus

À l'exécution, vous devriez voir :

1. 2 fenêtres d'horloge analogique fonctionnelles
2. 1 fenêtre d'horloge numérique affichant HH:MM:SS
3. Sortie console avec 11 comptes à rebours
4. Décrémentation automatique chaque seconde
5. Désinscription automatique à 0
6. Gestion propre de la concurrence

## Points Techniques Remarquables

- **Gestion de la concurrence** via PropertyChangeSupport
- **Séparation stricte** abstraction/implémentation
- **Architecture extensible** pour nouveaux composants
- **Code maintenable** et bien documenté
- **Synchronisation parfaite** entre tous les observateurs

## Extension du Projet

Le projet peut être étendu en ajoutant :
- D'autres types d'observateurs (chronomètres, minuteurs)
- Persistance des données
- Interface web en plus de l'interface desktop
- Notifications sonores
- Gestion de fuseaux horaires

## Conclusion

Ce projet démontre une maîtrise complète du Design Pattern Observer dans un contexte d'architecture logicielle modulaire. L'implémentation respecte les principes de conception orientée objet et offre une base solide pour des extensions futures. La combinaison d'interfaces analogiques et numérique montre la flexibilité du pattern Observer pour différents types d'affichage.

Réalisé par Halimi Mohamed Salah Eddine - SIAD - École Militaire Polytechnique