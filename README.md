# Simulation d'écosystème sur une île (Unity)

Projet universitaire (2023) : **Vie artificielle et jeux systémiques** (projet n° 42), Sorbonne Université.

Une île en 2D vue de dessus où cohabitent des **proies**, des **prédateurs**, une **forêt** et un **joueur**. Chaque espèce suit des règles simples (déplacement aléatoire, chasse, reproduction, feux de forêt, saisons) et l'équilibre de l'écosystème émerge de leurs interactions. Le joueur peut chasser, cultiver des tomates et gagner de l'argent, ce qui perturbe cet équilibre.

**Équipe :** Kamel Nehlil (agents) et Abdelalim Mazeghrane (environnement).  
**Encadrants :** Nicolas Bredeche et Yoones Mirhosseini.  
Rapport : [docs/rapport.pdf](docs/rapport.pdf).

## Fonctionnement de la simulation

- **Proies :** marche aléatoire, reproduction avec une certaine probabilité, et un mécanisme anti-extinction quand elles deviennent trop peu nombreuses.
- **Prédateurs :** chassent les proies dans un rayon donné (avec une probabilité de chasser), les tuent en un coup et regagnent de la vie ; ils meurent s'ils ne mangent pas assez.
- **Forêt :** un arbre peut prendre feu avec une probabilité qui dépend du nombre de proies sur le terrain, et le feu se propage aux arbres voisins.
- **Saisons :** un cycle jour/nuit ; tous les 3 jours vient la saison des pluies, pendant laquelle les arbres ne brûlent plus et repoussent, mais les tomates ne poussent pas.
- **Joueur :** se déplace, frappe les proies (qui rapportent dans l'inventaire), plante et récolte des tomates, gagne de l'argent ; il a une barre de vie et une barre d'énergie.
- **Suivi :** chaque jour, le nombre de prédateurs, de proies, d'arbres et l'argent du joueur sont écrits dans `graph.txt`.

## Lancer le projet

Le dépôt ne contient que les scripts et les images : il manque les scènes, les prefabs et les réglages Unity. Le projet complet, versionné à chaque sprint, est sur Google Drive :

1. Installer Unity.
2. Télécharger la version la plus récente sur [ce dossier Google Drive](https://drive.google.com/drive/folders/14nTR-KbM-V7d0s2rnr4ybcyyxs6_djVt?usp=sharing).
3. Ouvrir le projet avec Unity.
4. Appuyer sur Play (les paramètres des agents peuvent être modifiés avant dans l'inspecteur).

## Scripts (`Assets/Scripts/`)

| Script | Rôle |
|---|---|
| `PrayMovement.cs` | Comportement des proies : déplacement, reproduction, dégâts reçus |
| `PredatorMovement.cs` | Comportement des prédateurs : déplacement, chasse, vie |
| `PredatorHit.cs` | Attaque des prédateurs sur les proies |
| `TreeFire.cs` | Départ des feux de forêt (selon le nombre de proies) et repousse sous la pluie |
| `TreeLife.cs` | Propagation du feu d'un arbre à l'autre, animation |
| `SeasonDaySystem.cs` | Cycle des jours, nuits et saisons des pluies |
| `Rain.cs` | Effet visuel de la pluie et de l'automne |
| `TomatoFarm.cs` | Ferme de tomates : pousse, récolte, replantation |
| `PlayerMovement.cs` | Déplacement et animations du joueur |
| `PlayerHit.cs` | Interactions du joueur avec les objets de la carte |
| `PlayerHealth.cs` | Vie, énergie et invincibilité temporaire du joueur |
| `HealthBar.cs`, `EnergyBar.cs` | Affichage des barres de vie et d'énergie |
| `Inventory.cs` | Inventaire et argent du joueur (affichés en haut à droite) |
| `CameraMovement.cs` | Caméra qui suit le joueur |
| `CountGraph.cs` | Écrit chaque jour les effectifs dans `graph.txt` |

## Évolution des populations (`analyse/`)

`graph1.txt` à `graph4.txt` sont des relevés produits par `CountGraph.cs` lors de plusieurs parties. `graph.py` trace l'évolution des prédateurs, des proies, des arbres et de l'argent au fil des jours :

```bash
pip install matplotlib
python analyse/graph.py
```

## Structure

```text
Assets/Scripts/   scripts C# de la simulation
Assets/Art/       images (sprites, tuiles) et crédits
analyse/          relevés de populations et script de graphique
docs/rapport.pdf  rapport du projet
docs/scrum/       product backlogs et sprints, par date
```

## Limites et améliorations possibles

- **Projet Unity incomplet dans le dépôt :** sans les scènes, les prefabs et `ProjectSettings`, il ne s'ouvre pas tel quel ; il faut passer par le Google Drive. Committer le projet Unity complet (avec un `.gitignore` Unity) rendrait le dépôt autonome.
- **Graphique :** les données sont recopiées à la main dans `graph.py` (une seule partie, 110 jours) au lieu d'être lues depuis les fichiers `graph*.txt`.
- **Nommage :** « Pray » est utilisé à la place de « Prey » (proie) dans les noms de classes et de variables.
- **Paramètres :** les probabilités et durées sont réglées dans l'inspecteur Unity, elles ne sont donc pas visibles dans ce dépôt.

## Crédits des images

| Ressource | Auteur | Source |
|---|---|---|
| Farming Stuff | ScratchIO | [opengameart.org](https://opengameart.org/content/2d-vegetables) |
| gfx 2 | ArMM1998 | [opengameart.org](https://opengameart.org/content/zelda-like-tilesets-and-sprites) |
| LPC animals | tapatilorenzo | [opengameart.org](https://opengameart.org/content/lpc-bears-deer-lions-and-more) |
| Visuels EP06, pièce | TUTO UNITY FR | [tutounity.fr](https://www.tutounity.fr/) |
