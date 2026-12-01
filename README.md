# Jeu de labyrinthe en Java

Projet d'intro à la programmation objet.

Le joueur se déplace dans un donjon avec les flèches du clavier. Des personnages se déplacent dans le labyrinthe et doivent atteindre la sortie, tandis que des monstres circulent. Le terrain est lu depuis un fichier texte (`laby1.txt`, `laby2.txt`).

Organisation des classes :

- `Case` → `CaseLibre`, `CaseTraversable`, `CaseIntraversable`, `Sortie`
- `Entite` → `EntiteMobile` → `Personnage`, `Monstre`, `Joueur` ; `Obstacle`
- `Terrain` lit le fichier, `Jeu` gère les tours, `FenetreJeu` fait l'affichage en Swing, `Donjon` lance la partie

## Lancer

```bash
javac *.java
java Donjon
```

Une version compilée est aussi dans `moutons.jar`.
