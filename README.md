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

Premiers essais sur Steam Deck : le jeu démarre, le menu titre et les dialogues s'affichent.
**La partie complète n'a pas été testée.** Les retours sont les bienvenus.

## Ce qu'il faut

- Le jeu japonais **Ver1.072**, à télécharger sur le [wiki du jeu](https://w.atwiki.jp/dbz_rpg/) (copie propre, non patchée).
- L'archive du patch `DBZ_RPG_FR_v0.9.1.zip`. Elle n'est **pas** dans ce dépôt, qui ne contient aucun fichier du jeu.

Le patch FR contient déjà les données du patch anglais : inutile d'installer celui-ci avant.

## Installation

### Steam Deck / Linux (Konsole)

```bash
mkdir -p ~/Games/dbzrpg && cd ~/Games/dbzrpg
unzip ~/Downloads/DragonBallZ_RPG_Ver1.072.zip
unzip ~/Downloads/DBZ_RPG_FR_v0.9.1.zip
bash DBZ_RPG_FR_v0.9.1/installer.sh "$PWD/DragonBallZ_RPG_Ver1.072"
```

Lancez ensuite `Game.exe` avec Wine ou Proton.

#### Écran noir au démarrage (Linux / Steam Deck)

Sur Steam Deck, le jeu (même sans patch) reste sur un écran noir : il bloque en initialisant
la musique MIDI (DirectMusic). Désactivez ce composant avec la variable
`WINEDLLOVERRIDES="dmusic="`. Une partie de la musique peut alors être muette.

Exemple avec Wine en flatpak, à lancer depuis le dossier du jeu :

```bash
flatpak run --filesystem="$PWD" --env=WINEDLLOVERRIDES="dmusic=" --command=sh org.winehq.Wine -c "cd '$PWD' && wine Game.exe"
```

Pour le mode Jeu, mettez cette commande dans un script, puis ajoutez-le à Steam
(clic droit dessus en mode Bureau, « Add to Steam »).

### Windows

1. Décompressez le jeu dans un chemin court, par exemple `C:\DBZ`.
2. Placez le dossier `DBZ_RPG_FR_v0.9.1` **dans** le dossier du jeu, à côté de `Game.exe`.
3. Lancez `INSTALLER.bat`, puis `Game.exe`.

### Police obligatoire

Le jeu refuse de démarrer sans la police **UmePlus Gothic**, fournie dans `Fonts/umeplus-gothic.ttf`.

- Windows : clic droit sur le fichier, puis **Installer**.
- Proton / Wine : copiez le fichier dans `drive_c/windows/Fonts/` du préfixe du jeu.

## Désinstallation

L'installation renomme l'archive d'origine `Game.rgss2a` en `Game.rgss2a.bak`.
Le plus simple est de repartir d'une copie propre du jeu.

## Captures d'écran

Menu titre :

![Menu titre en français](captures/menu-titre.png)

Boîte de dialogue :

![Dialogue en français](captures/dialogue.png)

Scène avec portraits, sur Steam Deck :

![Scène de dialogue en français avec portraits](captures/scene-dialogue.png)

## Crédits

- Jeu : son auteur, voir le [wiki du jeu](https://w.atwiki.jp/dbz_rpg/).
- Traduction anglaise (v12 et correctif v13) : ses auteurs, sur laquelle ce patch s'appuie.
- Traduction française : **nnnns75**.

*Dragon Ball* appartient à ses ayants droit. Projet de fans sans lien avec eux.
