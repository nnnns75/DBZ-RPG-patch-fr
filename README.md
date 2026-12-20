# Dragon Ball Z RPG (Ver1.072) — Patch FR

Traduction française **non officielle** du jeu de fan *Dragon Ball Z RPG* (RPG Maker VX),
d'après le patch anglais v12 et son correctif v13. Patch FR **by nnnns75**.

Traduction gratuite : **ne pas vendre** (condition posée par l'auteur du jeu).

## État : version 0.9

| Élément | État |
|---|---|
| Dialogues | traduits (sauf trois répliques chantées) |
| Choix de réponse, noms et descriptions | traduits |
| Menus et textes des scripts | traduits |
| Images contenant du texte | non traduites |
| Quelques noms restés en japonais dans le patch anglais | non traduits |
| Relecture | à faire |

**La version n'a pas encore été testée en jeu** (affichage des accents, découpe des lignes,
largeur des menus). Les retours sont les bienvenus.

## Ce qu'il faut

- Le jeu japonais **Ver1.072**, à télécharger sur le [wiki du jeu](https://w.atwiki.jp/dbz_rpg/) (copie propre, non patchée).
- L'archive du patch `DBZ_RPG_FR_v0.9.zip`. Elle n'est **pas** dans ce dépôt, qui ne contient aucun fichier du jeu.

Le patch FR contient déjà les données du patch anglais : inutile d'installer celui-ci avant.

## Installation

### Steam Deck / Linux (Konsole)

```bash
mkdir -p ~/Games/dbzrpg && cd ~/Games/dbzrpg
unzip ~/Downloads/DragonBallZ_RPG_Ver1.072.zip
unzip ~/Downloads/DBZ_RPG_FR_v0.9.zip
bash DBZ_RPG_FR_v0.9/installer.sh "$PWD/DragonBallZ_RPG_Ver1.072"
```

Lancez ensuite `Game.exe` avec Proton (ajout du jeu « non Steam ») ou avec Lutris/Wine.

### Windows

1. Décompressez le jeu dans un chemin court, par exemple `C:\DBZ`.
2. Placez le dossier `DBZ_RPG_FR_v0.9` **dans** le dossier du jeu, à côté de `Game.exe`.
3. Lancez `INSTALLER.bat`, puis `Game.exe`.

### Police obligatoire

Le jeu refuse de démarrer sans la police **UmePlus Gothic**, fournie dans `Fonts/umeplus-gothic.ttf`.

- Windows : clic droit sur le fichier, puis **Installer**.
- Proton / Wine : copiez le fichier dans `drive_c/windows/Fonts/` du préfixe du jeu.

## Désinstallation

L'installation renomme l'archive d'origine `Game.rgss2a` en `Game.rgss2a.bak`.
Le plus simple est de repartir d'une copie propre du jeu.

## Captures d'écran

À venir.

## Crédits

- Jeu : son auteur, voir le [wiki du jeu](https://w.atwiki.jp/dbz_rpg/).
- Traduction anglaise (v12 et correctif v13) : ses auteurs, sur laquelle ce patch s'appuie.
- Traduction française : **nnnns75**.

*Dragon Ball* appartient à ses ayants droit. Projet de fans sans lien avec eux.
