# Sakura Taisen 3 : Paris brûle-t-il ? 
patch français (Dreamcast) サクラ大戦3 〜巴里は燃えているか〜

Traduction française non officielle du **disque 1** de *Sakura Taisen 3 Pari wa Moeteiru ka*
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
  cartons de titre des épisodes 1 à 5.
- **Vidéos** : 22 vidéos sous-titrées.

Les accents français sont pris en charge.

## Ce qui reste en japonais

- Le logo du jeu et les logos du casino.
- La chanson du générique d'ouverture et les courtes vidéos de cris d'attaque (sans sous-titres).
- Le navigateur en ligne *Dream Passport* (service fermé).
- Les autres disques du jeu (CD2 à CD4, Movie Disc, Drama Download Disc).

## État des tests

Vérifié en jeu (Flycast) : démarrage, menu principal, carte mémoire, liste des fichiers, prologue,
premier carton d'épisode, premiers dialogues et sous-titres des vidéos.

**Pas encore vérifié en jeu** : la plus grande partie de l'aventure j'ai joué à 10%, les cartons 2 à 5, le casino,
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

## Crédits

- Traduction et patch : **nnnns75**.
- Polices de remplacement : Noto Sans et Noto Serif (licence OFL).
- Transcription des vidéos : faster-whisper.
- *Sakura Taisen* appartient à **SEGA**. Ce projet de fan est gratuit et n'est affilié ni à SEGA ni
  à Red.
