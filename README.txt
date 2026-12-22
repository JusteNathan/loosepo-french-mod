LOOSEPO - TRADUCTION FRANCAISE
==============================

Traduction francaise des textes du jeu LOOSEPO : les messages affiches en fin de
partie et les panneaux en lettres pixel qui indiquent le niveau.

Le mod remplace un seul fichier du jeu (data.win) et sauvegarde l'original avant
de le toucher. La desinstallation restaure exactement le fichier d'origine.


CE QUI EST TRADUIT
------------------
- "HIGH LEVEL" (ecran-titre, avant le numero de record) -> "NIVEAU MAX".
- "LEVEL" (panneau du niveau) -> "NIVEAU".
- "You unlocked unlimited mode! It's harder" -> "Tu as debloque le mode
  illimite ! C'est plus dur".
- "More challenges, still under development... / Loosepo loves you!" ->
  "Plus de defis, toujours en developpement... / Loosepo vous aime !".
- "Your body has gained health and you are a qualified ass!" -> "Ton corps a
  gagne en sante et tu es un cul qualifie !".
- "God, you beat the smoking lung." -> "Mon Dieu, tu as battu le poumon
  fumant !".

Les messages affiches a l'ecran contenaient aussi une ligne en chinois ;
elle est remplacee par une ligne de sous-titre en francais.

Non traduits (ce ne sont pas des textes) : le logo LOOSEPO, les nombres, les
icones des menus, les dessins et les images du jeu.


COMMENT ACTIVER LE FRANCAIS
---------------------------
Le jeu n'a qu'une seule langue : les textes sont directement remplaces par
leur version francaise. Rien a regler dans le jeu, rien a changer dans les
options ni dans la sauvegarde.


INSTALLATION - WINDOWS
----------------------
1. Decompressez l'archive du mod dans un dossier, par exemple Documents\LOOSEPO-FR.
2. Fermez LOOSEPO s'il est ouvert.
3. Double-cliquez sur Traduction-Francaise.bat.
4. Tapez 1 puis Entree pour installer.
5. Lancez le jeu.

Le script detecte tout seul le dossier du jeu via Steam. Si le jeu est sur un
autre disque et n'est pas trouve :

  Traduction-Francaise.bat install --path "D:\SteamLibrary\steamapps\common\LOOSEPO"

Installation manuelle (si le script echoue) :
1. Dans Steam : clic droit sur LOOSEPO > Gerer > Parcourir les fichiers locaux.
2. Copiez le fichier data.win du dossier mod dans le dossier LOOSEPO, en
   remplacant l'original.
3. Lancez le jeu.


INSTALLATION - LINUX / STEAM DECK
---------------------------------
1. Decompressez l'archive du mod.
2. Ouvrez un terminal dans ce dossier.
3. Fermez le jeu, puis lancez :

  bash Traduction-Francaise.sh

4. Tapez 1 puis Entree pour installer.
5. Lancez le jeu.

Sans menu :

  bash Traduction-Francaise.sh install
  bash Traduction-Francaise.sh uninstall
  bash Traduction-Francaise.sh status

Chemin manuel si besoin :

  bash Traduction-Francaise.sh install --path "/chemin/.../steamapps/common/LOOSEPO"


DESINSTALLER
------------
Relancez le script et choisissez 2 (Desinstaller). Le data.win d'origine est
restaure depuis LOOSEPO/data.win.orig-FR et la copie de sauvegarde est supprimee.

Si la sauvegarde d'origine a ete perdue : Steam > LOOSEPO > Proprietes >
Fichiers installes > Verifier l'integrite des fichiers du jeu.


VERIFIER L'INSTALLATION
-----------------------
Choisissez 3 (Etat). Le script affiche pour data.win :
- "installe (identique au mod)" : tout va bien.
- "original (mod non installe)" : le fichier d'origine est en place.
- "different du mod (original, ou jeu mis a jour)" : une mise a jour Steam a
  change le jeu ; le mod doit etre reconstruit.

Il affiche aussi la presence de la sauvegarde d'origine.


FICHIERS MODIFIES
-----------------
LOOSEPO/data.win

Sauvegarde : LOOSEPO/data.win.orig-FR (creee par l'installateur)

Aucune sauvegarde du jeu n'est modifiee : game.ini et setting.ini restent tels
quels.


PROBLEMES FREQUENTS
-------------------
Les textes sont toujours en anglais
- Fermez le jeu et verifiez que data.win a bien ete remplace : option 3 (Etat)
  du script, ou poids du fichier (environ 10,3 Mo pour la version francaise).

"Le jeu est lance"
- Fermez completement LOOSEPO et relancez le script.

"Jeu introuvable automatiquement"
- Passez le dossier LOOSEPO avec --path "chemin complet".

Apres une mise a jour Steam
- Choisissez 3 (Etat). Si data.win est "different du mod", desinstallez puis
  reinstallez ; si le jeu a vraiment change, le mod doit etre refait.
- La verification d'integrite des fichiers dans Steam remet aussi le jeu en
  anglais.


BON A SAVOIR
------------
- Aucun fichier d'origine n'est perdu : il est copie en data.win.orig-FR avant
  remplacement.
- Le mod ne change que les textes ; il ne touche ni au son, ni aux controles,
  ni a la progression.
- Le dossier mod peut etre copie tel quel de Windows vers Linux et inversement.
