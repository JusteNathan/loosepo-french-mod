# Traduction française — LOOSEPO

Traduction en français des textes de LOOSEPO (Steam, appid 1581660) : messages affichés en jeu, écran-titre et panneau de niveau.

## Contenu

- **Écran-titre** : `HIGH LEVEL` → `NIVEAU MAX` (avant le numéro de record).
- **Panneau de niveau** : `LEVEL` → `NIVEAU`.
- **Message du mode illimité** : « Tu as débloqué le mode illimité ! C'est plus dur ».
- **Message des défis à venir** : « Plus de défis, toujours en développement… » + « Loosepo vous aime ! » avec le cœur d'origine.
- **Message de santé** : « Ton corps a gagné en santé et tu es un cul qualifié ! ».
- **Message du boss** : « Mon Dieu, tu as battu le poumon fumant ! ».

Les messages contenaient aussi une ligne en chinois ; elle est remplacée par une ligne de sous-titre en français.

Non traduits (ce ne sont pas des textes) : le logo LOOSEPO, les nombres, les icônes des menus, les dessins et les images du jeu.

## Fichiers installés

Le mod remplace un seul fichier du dossier `LOOSEPO` :

| Fichier | Contenu traduit |
|---|---|
| `data.win` | Textures des messages et des panneaux (jeu GameMaker) |

L'installateur copie l'original dans `LOOSEPO/data.win.orig-FR` avant remplacement. La désinstallation le restaure à l'identique.

## Langue

Le jeu n'a qu'une seule langue : les textes sont remplacés sur place. Rien à régler dans le jeu, aucune sauvegarde modifiée.

## Installation

- **Windows** : double-clic sur `Traduction-Francaise.bat`, choix `1`.
- **Linux / Steam Deck** : `bash Traduction-Francaise.sh`, choix `1`.

Détection automatique du dossier Steam. Chemin manuel possible : `--path ".../steamapps/common/LOOSEPO"`.

## Désinstallation

Choix `2` dans le script : restaure `data.win` d'origine.

## Compatibilité

- Jeu GameMaker (Steam, Windows via Proton ou natif).
- Aucun fichier exécutable modifié : uniquement des données du jeu (`data.win`).
- Windows et Linux utilisent le même fichier de mod.
