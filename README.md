# Sakura Taisen 3 : Paris brûle-t-il ? 
patch français (Dreamcast) サクラ大戦3 〜巴里は燃えているか〜

Traduction française non officielle des **disques 1, 2 et 3** de *Sakura Taisen 3 Pari wa Moeteiru ka*
(Sega / Red, Dreamcast, Japon), réalisée directement depuis le japonais. + aide IA

**by nnnns75**

| | |
|:---:|:---:|
| ![Menu principal](captures/menu-principal.jpg) | ![Carton de l'épisode 1](captures/carton-episode-1.jpg) |
| ![Dialogue à Paris](captures/dialogue-paris.jpg) | ![Dialogue à l'ambassade](captures/dialogue-ambassadeur.jpg) |
| ![Vidéo sous-titrée : le prologue](captures/video-prologue.jpg) | ![Vidéo sous-titrée : Paris](captures/video-paris.jpg) |
| ![Vidéo sous-titrée : le générique](captures/video-generique.jpg) | ![Vidéo sous-titrée : le titre](captures/video-titre.jpg) |
| ![Choix de la carte mémoire](captures/carte-memoire.jpg) | ![Liste des fichiers](captures/liste-fichiers.jpg) |

Captures prises dans l'émulateur Flycast.

## Ce qui est traduit

- **Dialogues** de l'aventure, répliques doublées, choix et dialogues de combat.
- **Menus et messages système** : carte mémoire, sauvegardes, options, menu Start, noms des lieux.
- **Images** : menu principal, interface des combats, mini-jeux et casino, écran de l'équipe, bonus,
  cartons de titre des épisodes.
- **Vidéos** : 22 vidéos sous-titrées sur le disque 1, 12 sur le disque 2,
  15 sur le disque 3.

**Disque 2** : toutes les répliques (épisodes 6 à 9), les ordres et messages de combat des cartes 7 à 11, l'interface
des combats, les cartons de titre des épisodes 6 à 9 et les annonces du prochain épisode.

**Disque 3** : toutes les répliques, les messages et l'interface des combats des cartes 12 à 17, les cartons
des épisodes 10 et 11 et les cartes de présentation des personnages (CAST).

Les accents français sont pris en charge.

## Ce qui reste en japonais

- Le logo du jeu et les logos du casino.
- Sur le disque 2 : la chanson de H120 et l'ouverture OP2, les vidéos sans parole, les cris d'attaque.
- Sur le disque 3 : les vidéos H122, H142, H154, ERI_G2, l'ouverture OP3 et les cris d'attaque (sans
  sous-titres).
- La chanson du générique d'ouverture et les courtes vidéos de cris d'attaque (sans sous-titres).
- Le navigateur en ligne *Dream Passport* (service fermé).
- Les autres disques du jeu (Movie Disc, Drama Download Disc).

## État des tests

Vérifié en jeu (Flycast) : démarrage, menu principal, carte mémoire, liste des fichiers, prologue,
premier carton d'épisode, premiers dialogues et sous-titres des vidéos.

**Disque 2 : jamais lancé en jeu.** Le patch a été construit et vérifié fichier par fichier (l'image
contient bien tous les fichiers traduits), mais aucun écran n'a été vu dans l'émulateur : affichage des
choix, cartons 6 à 9, combats, vidéos. Les sous-titres de H116, H152, H309, H310 et ERI_G1 viennent d'une
transcription douteuse.

**Disque 3 : jamais lancé en jeu.** Le texte a été relu par décodage de l'image construite, mais aucun écran
n'a été vu dans l'émulateur. Les sous-titres viennent d'une transcription automatique, surtout à surveiller
sur H124 à H128 et H141.

**Pas encore vérifié en jeu (disque 1)** : la plus grande partie de l'aventure j'ai joué à 10%, les cartons 2 à 5, le casino,
les mini-jeux, l'écran de l'équipe et le patch `.dcp`. Le patch n'a pas été essayé sur une vraie
console.

Certains sous-titres viennent d'une transcription automatique de la bande-son : des erreurs de sens
sont possibles. Tout signalement est utile (onglet *Issues*, avec une capture).

## Comment appliquer le patch

> **Télécharger le patch v1 : [page de la Release](https://github.com/nnnns75/sakura-taisen-3-dreamcast_patchfr/releases/tag/patch_fr_v1)**
> (`sakurataisenfr_v1.xdelta`, recommandé, ou `sakurataisenfr_v1.dcp`).
>
> Ce dépôt ne contient **aucun fichier du jeu** : il faut posséder son propre exemplaire et en faire
> soi-même la copie (dump).

### Ce qu'il faut

1. **Le fichier [`sakurataisenfr_v1.xdelta`](https://github.com/nnnns75/sakura-taisen-3-dreamcast_patchfr/releases/download/patch_fr_v1/sakurataisenfr_v1.xdelta)** (213 Mo).
2. **Un dump japonais du disque 1 au format `.cue` / `.bin`**, c'est-à-dire ces quatre fichiers :

   ```
   Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1).cue
   Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1) (Track 1).bin
   Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1) (Track 2).bin
   Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1) (Track 3).bin
   ```

Le patch ne modifie que la **piste 3** (`Track 3`). Il ne fonctionne pas sur un `.chd`, un `.gdi` ou
un `.cdi`, ni sur les autres disques du jeu.

**Avant de commencer, copiez les quatre fichiers dans un nouveau dossier** (par exemple
`Sakura Taisen 3 FR`) et travaillez uniquement sur cette copie. Il faut environ 2,5 Go libres.

### Méthode 1 : Steam Deck (sans terminal)

1. Passez en **mode Bureau**.
2. Ouvrez **Discover**, cherchez **Delta Patcher** et installez-le.
3. Lancez Delta Patcher.
4. **Original file** (fichier d'origine) : choisissez la copie du `... (Track 3).bin`.
5. **XDelta patch** : choisissez `sakurataisenfr_v1.xdelta`.
6. Cliquez sur **Apply patch** et attendez le message de réussite.

Delta Patcher remplace le fichier choisi : c'est pour cela qu'on travaille sur une copie.
La piste patchée doit garder exactement le même nom, sinon le `.cue` ne la trouvera pas.

### Méthode 2 : Windows

Avec [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
(`windows_bin_x86_64.zip`), suivez les étapes 3 à 6 ci-dessus.

Ou en ligne de commande, avec [xdelta3](https://github.com/jmacd/xdelta-gpl/releases)
(`xdelta3-3.1.0-x86_64.exe.zip`, à renommer `xdelta3.exe` et à placer dans le dossier de la copie).
Dans l'**Invite de commandes**, ouverte dans ce dossier :

```bat
set "N=Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1) (Track 3).bin"
xdelta3.exe -d -s "%N%" sakurataisenfr_v1.xdelta piste3_fr.bin
move /y piste3_fr.bin "%N%"
```

### Méthode 3 : Linux ou Steam Deck en terminal

Il faut la commande `xdelta3` (paquet de votre distribution ; elle n'est pas fournie avec SteamOS,
préférez alors la méthode 1). Dans le dossier de la copie :

```bash
N="Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1) (Track 3).bin"
xdelta3 -d -s "$N" sakurataisenfr_v1.xdelta piste3_fr.bin && mv piste3_fr.bin "$N"
```

### Lancer le jeu

Ouvrez le fichier **`.cue`** du dossier patché avec **Flycast** (ou RetroArch avec le cœur Flycast).
Avec EmuDeck, placez le dossier dans `Emulation/roms/dreamcast/`.

Démarrez depuis une **sauvegarde du jeu** (carte mémoire), pas depuis une sauvegarde d'état de
l'émulateur faite avec la version japonaise ou une ancienne version du patch : des lettres
pourraient s'afficher mélangées.

### Si le patch est refusé

C'est presque toujours que la piste 3 n'est pas la bonne. Vérifiez sa taille et sa somme SHA-256 :

| Piste 3 | Taille (octets) | SHA-256 |
|---|---|---|
| Japonaise (avant le patch) | 1 185 760 800 | `2d6964a5bc903fde8d0c0e5438d90b7971e4becb88c723f7409d436316c803fa` |
| Française (après le patch) | 1 185 760 800 | `d15f7629cacf17aab1ed58c4d98dd7154b7a9eeb96dc25552a07b6a78755af4c` |

- Linux et Steam Deck : `sha256sum "nom du fichier"`
- Windows : `certutil -hashfile "nom du fichier" SHA256`

Si la somme avant patch est différente, le dump n'est pas compatible : refaites-le. Si vous avez
déjà appliqué le patch une fois, repartez d'une copie neuve.

Somme du patch `sakurataisenfr_v1.xdelta` :
`6371e19584b9e0a743b5449ecd16e8e48e84a28e672298d8b06533a93c21792f`

### Variante : patch `.dcp`

`sakurataisenfr_v1.dcp` s'applique avec
[Universal Dreamcast Patcher](https://github.com/DerekPascarella/UniversalDreamcastPatcher)
(Windows, Linux, macOS), à un dump au format **GDI** : choisissez le dump, puis le `.dcp`, et
appliquez. **Cette variante n'a pas été testée en jeu** ; préférez le `.xdelta`.

Somme SHA-256 : `6d112a47db5d9b00fc96d07261c8ace8f0c4823c62ad416b6f0834f57c5fc6f1`

## Disque 2 : patch `patch_fr_v2`

> **Télécharger : [page de la Release](https://github.com/nnnns75/sakura-taisen-3-dreamcast_patchfr/releases/tag/patch_fr_v2)**
> (`sakurataisenfr_v1_cd2.xdelta`, recommandé, 137 Mo, ou `sakurataisenfr_v1_cd2.dcp`, 238 Mo).

Même méthode que pour le disque 1, avec le dump japonais du **disque 2** (`... (Disc 2).cue` et ses trois
`.bin`). Le patch ne modifie que la **piste 3** :

```bash
N="Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 2) (Track 3).bin"
xdelta3 -d -s "$N" sakurataisenfr_v1_cd2.xdelta piste3_fr.bin && mv piste3_fr.bin "$N"
```

(ou Delta Patcher, étapes de la méthode 1, avec `sakurataisenfr_v1_cd2.xdelta`.)

| Piste 3 du disque 2 | Taille (octets) | SHA-256 |
|---|---|---|
| Japonaise (avant le patch) | 1 185 760 800 | `11d431e9702b3501b05e5c501fc0a5677e8043390789274f8ab3664e91dacde6` |
| Française (après le patch) | 1 185 760 800 | `bcd31921069ca59c6393dc0bdbc6d345a0bc5b4b1a953fd09bb5e1651448ed21` |

Sommes SHA-256 des patchs :

- `sakurataisenfr_v1_cd2.xdelta` : `f2698f03e3a3575a31fd556daec82a0f6c4f2d043545007a9d5ec4cbfdb1b6e1`
- `sakurataisenfr_v1_cd2.dcp` : `692df50ad5a642fa8ada738d2f1ea342bcbdeea4312173aa611f71906633236a` (non testé en jeu)

Pour jouer, utilisez de préférence une sauvegarde du disque 1 (carte mémoire) : changez de disque quand le jeu le demande.

## Disque 3 : patch `patch_fr_v3`

> **Télécharger : [page de la Release](https://github.com/nnnns75/sakura-taisen-3-dreamcast_patchfr/releases/tag/patch_fr_v3)**
> (`sakurataisenfr_v1_cd3.xdelta`, recommandé, 216 Mo, ou `sakurataisenfr_v1_cd3.dcp`, 334 Mo).

Même méthode que pour le disque 1, avec le dump japonais du **disque 3** (`... (Disc 3).cue` et ses trois
`.bin`). Le patch ne modifie que la **piste 3** :

```bash
N="Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 3) (Track 3).bin"
xdelta3 -d -s "$N" sakurataisenfr_v1_cd3.xdelta piste3_fr.bin && mv piste3_fr.bin "$N"
```

(ou Delta Patcher, étapes de la méthode 1, avec `sakurataisenfr_v1_cd3.xdelta`.)

| Piste 3 du disque 3 | Taille (octets) | SHA-256 |
|---|---|---|
| Japonaise (avant le patch) | 1 185 760 800 | `d4e06cec27fea974eb06b3830d7626874d20f7d10d4932a3e69cebec9f4584be` |
| Française (après le patch) | 1 185 760 800 | `238937821338d1baa556a9145db9680c392e66a8ae3bfe39f7f1df58b3e816a5` |

Sommes SHA-256 des patchs :

- `sakurataisenfr_v1_cd3.xdelta` : `84d0a2b1d5d47d967e301fbc9bbea7e6742445055bac78b5871d5786f3e4d89b`
- `sakurataisenfr_v1_cd3.dcp` : `14f4ad5de0690e6bcbd8142a3b740c35bfae3e8ffea6a19fc978eda324787704` (non testé en jeu)

## Crédits

- Traduction et patch : **nnnns75**.
- Polices de remplacement : Noto Sans et Noto Serif (licence OFL).
- Transcription des vidéos : faster-whisper.
- *Sakura Taisen* appartient à **SEGA**. Ce projet de fan est gratuit et n'est affilié ni à SEGA ni
  à Red.
