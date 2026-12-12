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

## Installation

> Les fichiers de patch ne sont pas encore publiés.
> Ce dépôt ne contient **aucun fichier du jeu** : il faut posséder son propre exemplaire et en faire
> soi-même la copie (dump).

Version actuelle : **v1**.

| Fichier | SHA-256 |
|---|---|
| `sakurataisenfr_v1.xdelta` | `6371e19584b9e0a743b5449ecd16e8e48e84a28e672298d8b06533a93c21792f` |
| `sakurataisenfr_v1.dcp` | `6d112a47db5d9b00fc96d07261c8ace8f0c4823c62ad416b6f0834f57c5fc6f1` |

### Patch `.xdelta` (Steam Deck, Linux, Windows)

Le patch s'applique à la **piste 3** d'un dump `.cue` / `.bin` japonais du disque 1 :

```
Fichier : Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1) (Track 3).bin
Taille  : 1 185 760 800 octets
SHA-256 : 2d6964a5bc903fde8d0c0e5438d90b7971e4becb88c723f7409d436316c803fa
```

Il faut l'outil `xdelta3` (absent de SteamOS par défaut) ou une interface comme xdelta UI.

1. Copier tout le dump dans un nouveau dossier, pour garder l'original intact.
2. Dans ce dossier, appliquer le patch :

   ```bash
   N="Sakura Taisen 3 - Paris wa Moeteiru ka (Japan) (Disc 1) (Track 3).bin"
   xdelta3 -d -s "$N" sakurataisenfr_v1.xdelta piste3_fr.bin
   mv piste3_fr.bin "$N"
   ```

3. Ouvrir le fichier `.cue` de ce dossier dans Flycast (ou RetroArch avec le cœur Flycast).

### Patch `.dcp` (Universal Dreamcast Patcher)

Il est prévu pour un dump au format GDI, avec
[Universal Dreamcast Patcher](https://github.com/DerekPascarella/UniversalDreamcastPatcher).
Cette méthode n'a pas été testée en jeu.

### Après une mise à jour

Démarrer depuis une **sauvegarde du jeu** (carte mémoire), pas depuis une sauvegarde d'état de
l'émulateur faite avec une version précédente : des lettres pourraient s'afficher mélangées.

## Crédits

- Traduction et patch : **nnnns75**.
- Polices de remplacement : Noto Sans et Noto Serif (licence OFL).
- Transcription des vidéos : faster-whisper.
- *Sakura Taisen* appartient à **SEGA**. Ce projet de fan est gratuit et n'est affilié ni à SEGA ni
  à Red.
