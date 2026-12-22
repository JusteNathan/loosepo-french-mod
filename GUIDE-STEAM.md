# Traduction française — LOOSEPO

[FR] Traduction des textes de LOOSEPO en français : messages affichés en jeu, écran-titre et panneau de niveau. Installation en une minute, désinstallation propre, fichier d'origine sauvegardé.

**Téléchargement :** [LIEN DU MOD — à coller ici]

---

## Ce que contient le mod

Un seul fichier, à placer dans le dossier `LOOSEPO` du jeu :

- `data.win`

L'installateur sauvegarde le `data.win` d'origine dans `LOOSEPO/data.win.orig-FR` avant de le remplacer. La désinstallation le restaure à l'identique.

Le jeu n'a qu'une seule langue : les textes sont remplacés directement par leur version française. Rien à régler dans les options, aucune sauvegarde modifiée.

---

## Ce qui change dans le jeu

| Avant (anglais) | Après (français) |
|---|---|
| `HIGH LEVEL` (écran-titre) | `NIVEAU MAX` |
| `LEVEL` (panneau de niveau) | `NIVEAU` |
| You unlocked unlimited mode! It's harder | Tu as débloqué le mode illimité ! C'est plus dur |
| More challenges, still under development... | Plus de défis, toujours en développement... |
| Loosepo loves you! | Loosepo vous aime ! |
| Your body has gained health and you are a qualified ass! | Ton corps a gagné en santé et tu es un cul qualifié ! |
| God, you beat the smoking lung. | Mon Dieu, tu as battu le poumon fumant ! |

Les messages affichaient aussi une ligne en chinois ; elle est remplacée par une ligne de sous-titre en français.

Non traduits (ce ne sont pas des textes) : le logo LOOSEPO, les nombres, les icônes des menus, les dessins et les images du jeu.

---

## Installation — Windows (recommandé)

1. Décompressez l'archive du mod dans un dossier, par exemple `Documents\LOOSEPO-FR`.
2. Fermez LOOSEPO s'il est ouvert.
3. Double-cliquez sur **`Traduction-Francaise.bat`**.
4. Le script détecte tout seul le dossier du jeu. Tapez **`1`** puis **Entrée** pour installer.
5. Lancez le jeu.

« Traduction francaise installee dans : ... » = c'est bon.

### Installation manuelle (si le script échoue)

1. Dans Steam : clic droit sur **LOOSEPO** → **Gérer** → **Parcourir les fichiers locaux**.
2. Copiez le `data.win` du dossier `mod` dans le dossier `LOOSEPO`, en remplaçant l'original.
3. Lancez le jeu.

### Le jeu est sur un autre disque ?

Le script lit les bibliothèques Steam et trouve le jeu où qu'il soit. S'il ne le trouve pas, lancez :

```
Traduction-Francaise.bat install --path "D:\SteamLibrary\steamapps\common\LOOSEPO"
```

---

## Installation — Linux / Steam Deck

1. Décompressez l'archive du mod.
2. Ouvrez un terminal dans ce dossier.
3. Fermez le jeu, puis lancez :

```
bash Traduction-Francaise.sh
```

4. Tapez **`1`** puis **Entrée** pour installer.
5. Lancez le jeu.

Sans menu :

```
bash Traduction-Francaise.sh install
bash Traduction-Francaise.sh uninstall
bash Traduction-Francaise.sh status
```

Chemin manuel si besoin :

```
bash Traduction-Francaise.sh install --path "/chemin/.../steamapps/common/LOOSEPO"
```

---

## Désinstallation

Relancez le script et choisissez **`2`** (Désinstaller). Le `data.win` d'origine est restauré depuis `LOOSEPO/data.win.orig-FR`.

Si la sauvegarde d'origine a été perdue : **Steam → LOOSEPO → Propriétés → Fichiers installés → Vérifier l'intégrité des fichiers du jeu**.

---

## Vérifier l'installation

Choix **`3`** (État). Le script affiche pour `data.win` :

- « installe (identique au mod) » : tout va bien.
- « original (mod non installe) » : le fichier d'origine est en place.
- « different du mod (original, ou jeu mis a jour) » : une mise à jour Steam a changé le jeu ; le mod doit être refait.

---

## En cas de problème

**Les textes sont toujours en anglais**
- Fermez le jeu et vérifiez l'état avec le script (choix 3), ou le poids de `data.win` : environ 10,3 Mo pour la version française.

**« Le jeu est lance »**
- Fermez complètement LOOSEPO et relancez le script.

**« Jeu introuvable automatiquement »**
- Passez le dossier LOOSEPO avec `--path "chemin complet"`.

**Après une mise à jour Steam**
- Vérifiez l'état (choix 3). Si le fichier est « different du mod », désinstallez puis réinstallez. La vérification d'intégrité des fichiers dans Steam remet aussi le jeu en anglais.

---

## Bon à savoir

- Aucun fichier d'origine n'est perdu : il est copié en `data.win.orig-FR` avant remplacement.
- Le mod ne change que les textes : ni le son, ni les contrôles, ni la progression.
- Aucun fichier exécutable n'est modifié : uniquement `data.win`, la banque de données du jeu.
