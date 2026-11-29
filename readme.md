# Jungle Pacman — Projet Java / JavaFX

> Projet universitaire de jeu d'arcade réalisé en Java, avec interface JavaFX, système de menus, scènes et tests JUnit. Travail de groupe : contributions individuelles à documenter.

## Présentation

Ce dépôt contient une implémentation pédagogique d'un jeu de type Pac-Man, avec une interface graphique JavaFX et différentes scènes (menu, jeu, paramètres, écran de victoire/défaite). Il a été développé dans le cadre d'un projet informatique.

Ce projet est principalement utile pour illustrer la **programmation orientée objet**, la structuration de logiciels Java, les interfaces graphiques et le travail sur un projet collectif ; il ne constitue pas un projet de cybersécurité.

## Technologies

- **Java 17**, **JavaFX 21** (UI et médias).
- **Gradle 8.3** via le wrapper inclus.
- **JUnit 5** pour une partie des tests.
- Code source : `src/main/java`.
- Ressources du jeu : `src/main/resources`.
- Tests : `src/test/java`.

## Compiler et lancer

Prérequis : JDK 17 et un environnement prenant en charge JavaFX et l'affichage graphique.

```bash
git clone https://github.com/Paul9061/PACMAN.git
cd PACMAN
./gradlew build
./gradlew run
```

Sur Windows, utiliser `gradlew.bat`.

**Note de maintenance :** le script Gradle et la configuration JavaFX proviennent d'un ancien environnement de cours. La compilation n'a pas été revalidée sur une installation vierge pour cette présentation ; des ajustements peuvent être nécessaires.

## Organisation

| Dossier | Rôle |
| --- | --- |
| `src/main/java/model/` | Logique du jeu et entités |
| `src/main/java/gui/` | Interface JavaFX, scènes et contrôleurs |
| `src/main/java/config/` | Configuration |
| `src/main/java/geometry/` | Structures géométriques |
| `src/main/resources/` | Images, thèmes et ressources |
| `src/test/java/` | Tests JUnit |
| `gradle/wrapper/` | Wrapper Gradle |

## Tests et limites

```bash
./gradlew test
```

La présence de tests ne garantit pas à elle seule leur réussite : les sorties doivent être validées dans une CI ou sur une machine propre. Les dossiers générés par Gradle ne sont plus destinés à être suivis dans Git.

Les ressources multimédias doivent être vérifiées avant toute republication, notamment pour les droits d'auteur. Le projet conserve son contexte pédagogique et doit mentionner les contributions des membres de l'équipe.

## Démonstration

Une vidéo de présentation du projet est référencée ici : https://youtu.be/0knIP1q6Q6w

## Points à améliorer

- Vérifier la compilation et les tests sur une configuration Java 17 / Gradle 8.3 reproductible.
- Nettoyer les dépendances Gradle dépréciées.
- Documenter les contributions et les limites fonctionnelles.
- Vérifier les licences et autorisations sur les ressources graphiques et sonores.
