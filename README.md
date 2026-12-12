# 🏴‍☠️ Simulation One Piece en Java

Projet de **programmation orientée objet** (UE UL2IN002, licence d'informatique, Sorbonne Université), réalisé en binôme.

Le sujet imposait une simulation sur le thème **« la Mer »** : un terrain en 2 dimensions, des ressources et des agents qui se déplacent et agissent. Nous l'avons transposé dans l'univers de **One Piece** : l'équipage des Chapeaux de Paille part à la recherche du trésor légendaire, pendant que la Marine patrouille.

## 🎮 Règles de la simulation

À chaque tour :

- **Les agents se déplacent** d'une case au hasard sur une grille de 5 × 5 :
  - `P:ChapP` : l'équipage des **Chapeaux de Paille** (pirates)
  - `M:MN55` : un soldat de la **Marine**
- **Fruits du Démon** 🍇 : quand un pirate passe sur une case qui contient un fruit, il le mange et le garde. Les fruits restés sur le terrain mûrissent à chaque tour, et un nouveau fruit peut apparaître au hasard (20 % de chances par tour).
- **Combats** ⚔️ : si un pirate et un Marine se retrouvent sur la même case, ils s'affrontent. Le vainqueur pousse son cri de victoire (« Le One Piece sera à nous ! » ou « La Justice a triomphé ! »). Le perdant s'enfuit vers une case au hasard et, si c'est un pirate, **il fait tomber au sol tous les fruits qu'il a mangés**.
- **One Piece** 💰 : si un pirate trouve le trésor, un message spécial s'affiche (« J'AI TROUVÉ LE ONE PIECE ! JE SERAI LE ROI DES PIRATES ! ») et la simulation s'arrête.

La grille et des statistiques (tour, nombre de combats, fruits présents, One Piece trouvé ou non) sont affichées à chaque étape. La partie dure au maximum 10 tours.

### Exemple de sortie

```
--- Étape 6 ---
ChapeauxDePaille navigue vers (4,1)
!!!! ChapeauxDePaille : J'AI TROUVÉ LE ONE PIECE ! !!!!
JE SERAI LE ROI DES PIRATES !
MarineN55 patrouille en 4,1

 COMBAT en (4,1)
MarineN55: La Justice a triomphé !
 ! Un fruit est tombé au sol pendant la fuite !

======= STATISTIQUES =======
Tour n° : 6
Combats enregistrés : 2
Fruits présents : 2
One Piece trouvé : OUI
============================
```

## 🧱 Architecture

| Classe / interface | Rôle |
|---|---|
| `Agent` (abstraite) | Position sur le terrain, déplacement, distance, méthode abstraite `action()` |
| `EquipagePirate` (abstraite) | Pirate : récolte des Fruits du Démon et du One Piece |
| `ChapeauxDePaille` | Équipage concret, se déplace au hasard et récolte |
| `UniteMarine` (abstraite) | Unité de la Marine (nom, grade) |
| `MarineN55` | Soldat concret, patrouille au hasard |
| `Combattant` (interface) | `crierVictoire()`, implémentée par les pirates et la Marine |
| `FruitDuDemon`, `OnePiece` | Ressources (héritent de `Ressource`) ; le fruit a un constructeur de copie et mûrit |
| `Simulation` | Singleton : initialisation, tours, combats, apparition des fruits, statistiques, affichage |
| `Config` | Classe utilitaire `final` : constantes et méthodes statiques (taille de la grille, hasard) |
| `SimulationException` | Exception personnalisée |
| `TestSimulation` | Point d'entrée (`main`) |

**Notions mises en œuvre :** héritage, classes abstraites, interfaces, polymorphisme (`instanceof`, transtypage), constructeur de copie, membres statiques, design pattern Singleton, exceptions, `ArrayList`.

## ▶️ Lancer la simulation

Le code final se trouve dans le dossier `NotreCode/`. Les classes `Terrain` et `Ressource` sont fournies par l'équipe pédagogique, sous forme de fichiers `.class` dans l'archive `UL2IN002-projet2026fev.tgz` : copiez `Terrain.class` et `Ressource.class` dans `NotreCode/`, puis :

```bash
cd NotreCode
javac *.java
java TestSimulation
```

La documentation Javadoc générée est dans `NotreCode/doc/`.
