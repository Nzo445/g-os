<div align="center">

<img src="images/demarrage.gif" width="820" alt="Animation de démarrage : un nuage de points blancs se rassemble et forme le mot GAMES, puis un point rouge s'allume">

# GAMES

**A different way to play.**

Une petite console à 20 €, une interface entièrement refaite.<br>
Son système s'appelle **G-OS**.

### 🔴 Bientôt disponible

[Avant / après](#avant--après) · [Pour les développeurs](#pour-les-développeurs) · [English version](README.en.md)

</div>

<br>

<img src="images/avant-apres-fr.png" alt="20€. Et pourtant. La console X9 penchée, son écran coupé en deux : interface d'origine à gauche, G-OS à droite">

## Le projet

La X9 est une console portable chinoise vendue une vingtaine d'euros. Elle fait tourner beaucoup de jeux rétro, mais ses menus sont criards, mal traduits et mal alignés.

J'ai gardé la console et refait tout ce qu'on voit à l'écran : accueil, listes, réglages, menu en jeu, musique, démarrage. Tout est en points, en noir, blanc et rouge.

Je veux rendre ce travail **public, gratuit et libre pour la communauté**. Il n'y a encore rien à télécharger : je termine les essais sur ma propre console.

## Avant / après

À gauche, des photos de ma X9 telle qu'elle est vendue. À droite, G-OS.

| Avant | Après |
| :---: | :---: |
| <img src="images/avant-accueil.jpg" alt="Accueil d'origine : vignettes colorées et fond bleu"> | <img src="images/apres-accueil.png" alt="Nouvel accueil : rangée de consoles en points et bouton Reprendre"> |
| **L'accueil** | **Un accueil clair, et ta partie prête à reprendre** |
| <img src="images/avant-liste.jpg" alt="Liste de jeux d'origine : tableau gris et orange"> | <img src="images/apres-liste.png" alt="Nouvelle liste : manette en points et jeux dans des cartes"> |
| **La liste des jeux** | **Une vraie page pour chaque console** |
| <img src="images/avant-pause.jpg" alt="Menu en jeu d'origine : quelques lignes de texte sur fond noir"> | <img src="images/apres-pause.png" alt="Nouveau menu Pause : grands boutons, image du jeu et volume en points"> |
| **Le menu en jeu** | **Un menu Pause lisible, avec l'image du jeu** |
| <img src="images/avant-reglages.jpg" alt="Réglages d'origine : icônes anciennes et textes coupés"> | <img src="images/apres-reglages.png" alt="Nouveaux réglages : cartes sombres et barres rouges"> |
| **Les réglages** | **Des réglages alignés, avec de vraies barres** |

## Ce qui change tout

### ▶ Reprendre, en un bouton

Tu quittes un jeu, son image reste sur l'accueil. Tu rallumes la console, tu appuies sur **Reprendre**, et tu repars là où tu en étais. Ton temps de jeu s'affiche aussi pour chaque console.

<img src="images/accueil.gif" alt="Visite du nouvel accueil, console par console, puis musique et réglages">

### 🕹 Un décor pour chaque console

Les jeux ne sont plus étirés. Ils gardent leur format d'origine, sur toute la hauteur, et un décor en points remplit les côtés : croix, boutons, ou joystick pour l'arcade.

<img src="images/cadres.png" alt="Huit décors : NES, Super Nintendo, Mega Drive, Game Boy, Game Boy Color, Game Boy Advance, arcade horizontale et arcade verticale">

Tu préfères le plein écran ? Un réglage suffit.

### 📼 Un lecteur cassette

Mets ta musique sur la carte : elle se joue dans une cassette dessinée point par point.

<img src="images/cassette.png" alt="Lecteur de musique avec une grande cassette blanche, noire et rouge">

### Et aussi

- **Une animation de démarrage** avec son propre son
- **Deux écrans d'accueil** au choix : Pulse et Épure
- **Trois emplacements de sauvegarde** par jeu, depuis le menu Pause
- **Une seule police pixel** dans toute l'interface
- **Français et anglais**, avec les noms européens des consoles
- **Aucun jeu préinstallé** : tu mets les tiens, et rien d'autre

## Les consoles prises en charge

NES · Super Nintendo · Mega Drive · Game Boy · Game Boy Color · Game Boy Advance · Arcade

Ce sont les émulateurs déjà présents dans la X9. G-OS change l'interface autour, pas la puissance de la console.

## Mon matériel

Tout est conçu et essayé sur **une seule console : la mienne**.

| | |
| --- | --- |
| Modèle | **X9** |
| Version d'origine | `2611201722 500S-LD` |
| Carte électronique | `G20i_X9_NEW500_V15`, datée du 24/10/2026 |
| Puce | Marquée `STJ-6`, très probablement de la famille Allwinner F1C |
| Cœur | ARM926EJ-S, 648 MHz demandés au démarrage |
| Système d'origine | Melis |
| Écran | 854 × 480 |
| Stockage | microSD accessible de l'extérieur, indispensable au démarrage |

<img src="images/carte-x9.jpg" width="420" alt="Carte électronique de ma X9 : puce noire marquée STJ-6 et inscription G20i_X9_NEW500_V15">

Le modèle exact de la puce n'est pas confirmé. Son boîtier fait penser aux F1C100s et F1C200s, et le « 500 » des noms à une F1C500s. Si tu as déjà ouvert ta X9, compare le nom imprimé sur la carte au mien.

> [!WARNING]
> **Aucune garantie sur les autres consoles.** Des modèles vendus sous le même nom peuvent contenir des composants ou un logiciel différents. Compare ta version à la mienne dans **Réglages → Système → Informations** avant d'essayer quoi que ce soit.

G-OS s'installera sur une **deuxième carte microSD**. Ta carte d'origine reste intacte : il suffira de la remettre pour retrouver la console d'usine.

## Pour les développeurs

Tu veux adapter G-OS à ta console, changer l'interface ou créer la tienne ? Tu peux le faire **à la main** ou avec un assistant de code comme **Claude Code** ou **Codex**. C'est d'ailleurs avec Claude Code que ce projet est fait.

> [!NOTE]
> Mes outils et mon code seront publiés ici avec la première version. En attendant, voici ce que j'ai appris sur la X9, pour commencer dès maintenant avec **ta propre carte**.

### Ce que tu peux modifier

| Envie | Où regarder | Difficulté |
| --- | --- | :---: |
| Changer les images et les icônes | `apps/theme.bin` | ●○○ |
| Traduire ou corriger les textes | `apps/lang.bin` | ●○○ |
| Changer la police | `res/fonts/*.sft` | ●●○ |
| Déplacer un élément, changer une couleur | `apps/*.axf` | ●●○ |
| Ajouter une fonction | `apps/*.axf`, `mod/*.mod` | ●●● |
| Adapter à un autre modèle | Tout comparer d'abord | ●●● |

### Comment la X9 est faite

<details>
<summary><b>La carte microSD</b></summary>

<br>

Elle contient deux zones. L'ordinateur ne montre que la deuxième.

| Zone | Format | Position sur ma carte |
| --- | --- | --- |
| Système | FAT16 | octet `20972544` |
| Jeux et médias | FAT32 | octet `67109888` |

Ces positions viennent de ma carte. Vérifie les tiennes avant toute écriture.

</details>

<details>
<summary><b>Copier la carte et extraire le système sur Mac</b></summary>

<br>

Sur ma X9, la microSD est **accessible de l'extérieur** : rien à démonter. Éteins la console, sors la carte et branche-la au Mac avec un lecteur. Ouvre ensuite le **Terminal** et lance les commandes une par une.

**1. Trouver la carte**

```bash
diskutil list
```

Repère le disque `external, physical` qui a la taille de ta carte, environ 8 Go pour la mienne. Dans la suite, remplace `diskN` par son nom, par exemple `disk6`. Ce numéro change d'un branchement à l'autre.

Si macOS dit que le disque n'est pas lisible, choisis **Ignorer**. Ne clique jamais sur **Initialiser**.

**2. Copier toute la carte**

```bash
diskutil unmountDisk /dev/diskN
sudo dd if=/dev/rdiskN of="$HOME/Desktop/original.img" bs=4m
diskutil eject /dev/diskN
```

Le mot de passe reste invisible quand tu le tapes. La copie ne montre rien pendant plusieurs minutes : **Ctrl + T** affiche où elle en est. Ensuite, range la carte d'origine.

> ⚠️ **Attention.** Dans `dd`, `if=` est ce qu'on lit et `of=` ce qu'on écrit. Les inverser effacerait ta carte. Aucune commande de cette page n'écrit sur une carte.

**3. Extraire seulement le système, sans les jeux**

```bash
cd ~/Desktop
dd if=original.img of=systeme.img bs=512 skip=40962 count=90112
```

`systeme.img` doit faire exactement `46137344` octets :

```bash
stat -f %z systeme.img
```

**4. Ouvrir les fichiers du système**

Avec [Homebrew](https://brew.sh) et 7-Zip :

```bash
brew install sevenzip
7zz x systeme.img -osysteme
```

Tu obtiens un dossier `systeme` avec `apps`, `mod`, `res` et le reste.

**5. Garder le démarrage et le système, sans les jeux**

Une image de 67 Mo, bien plus légère que la carte entière :

```bash
dd if=original.img of=sans-jeux.img bs=512 count=131074
```

**6. Remettre un système modifié dans une copie**

```bash
cp sans-jeux.img essai.img
dd if=systeme.img of=essai.img bs=512 seek=40962 conv=notrunc
stat -f %z essai.img
```

`essai.img` doit toujours faire `67109888` octets. Tu peux l'écrire avec [balenaEtcher](https://etcher.balena.io) sur ta **deuxième carte**, déjà copiée depuis l'originale.

Les nombres `40962`, `90112` et `131074` correspondent à ma carte, en blocs de 512 octets. Sur une autre version, vérifie-les d'abord.

</details>

<details>
<summary><b>Les fichiers du système</b></summary>

<br>

| Fichier | Contenu | Format |
| --- | --- | --- |
| `apps/*.axf` | Les applications : accueil, réglages, musique, émulateurs | ELF ARM 32 bits |
| `mod/*.mod` | Les services communs, comme le bureau et l'affichage | ELF ARM 32 bits |
| `apps/theme.bin` | 889 images de l'interface | Table de 64 octets par image à partir de `0x740`, nombre d'images à `0x14` |
| `apps/lang.bin` | 447 textes dans 24 langues | Table par langue : `0x400` anglais, `0x470` français |
| `res/fonts/*.sft` | Les polices, une par taille | Points déjà dessinés |

</details>

<details>
<summary><b>La compression <code>AZ10</code></b></summary>

<br>

Beaucoup d'images et de morceaux de programme commencent par `AZ10`. C'est du LZMA classique avec un en-tête différent :

| Octets | Contenu |
| --- | --- |
| 0 à 3 | `AZ10` |
| 4 à 7 | Taille décompressée |
| 8 à 12 | Réglages LZMA |
| 13 et suivants | Données |

```python
import lzma, struct

def decompresser(b):
    assert b[:4] == b"AZ10"
    taille = struct.unpack_from("<I", b, 4)[0]
    entete = b[8:13] + struct.pack("<Q", taille)
    return lzma.LZMADecompressor(lzma.FORMAT_ALONE).decompress(entete + b[13:], taille)
```

</details>

<details>
<summary><b>Les pièges que j'ai rencontrés</b></summary>

<br>

- **L'écran est tourné.** L'image est affichée en 854 × 480, mais rangée en mémoire en 480 × 854. Un oubli, et tout part d'un quart de tour.
- **La place est comptée.** Dans un `.axf`, un morceau recompressé doit tenir dans l'espace de l'original.
- **Les émulateurs sont séparés.** Il y en a 29 sur ma console. Une modification du menu en jeu est à faire, et à tester, dans chacun.
- **Un écran noir ne veut pas dire que la console est morte.** Elle démarre depuis la microSD : remets ta carte d'origine.

</details>

### À la main

1. **Copie ta carte d'origine** en entier, puis range-la. Travaille toujours sur une deuxième carte.
2. **Note ta version** dans **Système → Informations** et compare-la à la mienne.
3. **Extrais la zone système** de ta copie et ouvre les fichiers. Les commandes pour Mac sont juste au-dessus.
4. **Commence petit** : une image dans `theme.bin` ou un texte dans `lang.bin`.
5. **Vérifie la nouvelle image sur l'ordinateur**, écris-la sur la deuxième carte, puis essaie.

Outils utiles : Python avec Pillow pour les images, Ghidra ou Capstone pour lire les programmes, Unicorn pour les tester sans la console.

### Avec Claude Code ou Codex

Mets la copie de ta carte dans un dossier, ouvre ton assistant dedans et colle ce message. Remplace les parties entre crochets.

```text
Je veux adapter l'interface de ma console portable [X9].
Version affichée dans Système > Informations : [2611201722 500S-LD]
Copie complète de ma carte : [original.img]
Ce que je veux changer : [la couleur de l'accueil]

Lis d'abord la partie « Pour les développeurs » de
https://github.com/Nzo445/g-os

Règles :
- Ne modifie jamais original.img. Travaille sur une copie.
- N'écris jamais sur une carte ou un disque sans mon accord.
- Vérifie les positions et les formats sur MA copie. Ceux du dépôt
  viennent d'une autre console et peuvent être différents.
- Si ma version est différente, compare avant de modifier.
- Fais un seul petit changement à la fois et montre-moi un aperçu.
- Avant chaque essai, contrôle la partition système, la taille des
  fichiers et que rien d'autre n'a changé.
- Dis-moi ce qui est vérifié et ce qui reste à essayer sur la console.

Commence par analyser la copie et me dire ce que tu reconnais.
Ne modifie rien pour l'instant.
```

L'assistant peut se tromper, et il ne voit pas ta console. **Une photo de l'écran après chaque essai** l'aide plus qu'une longue explication.

### Partager ton travail

Une autre version de la X9, une découverte, une idée d'interface ? Ouvre une *issue* avec ton modèle, ta version et une photo.

Ne publie pas la copie de ta carte : elle contient le système du fabricant et des jeux qui ne sont pas libres. Partage plutôt tes outils, tes images et tes explications.

## Où en est le projet

- [x] Nouvel accueil, listes et réglages
- [x] Menu Pause et sauvegardes
- [x] Décors pour chaque console
- [x] Lecteur cassette
- [x] Français et anglais
- [ ] Derniers essais sur la console
- [ ] Guide d'installation
- [ ] Outils et code source
- [ ] Première version publique

Pour être prévenu de la sortie : **Watch → Custom → Releases**, en haut de cette page. Une ⭐ aide aussi le projet à se faire connaître.

## Questions

**Je peux l'installer maintenant ?**<br>
Pas encore. La première version sera publiée ici, avec son guide.

**Il y aura des jeux dedans ?**<br>
Non. Ni jeux, ni liens pour en télécharger.

**Ça marchera sur ma console ?**<br>
Sur une X9 avec la même version que la mienne, c'est le but. Sur une autre, je ne peux rien promettre. Si tu en as une différente, ouvre une *issue* avec le modèle et la version affichée.

---

<sub>Projet personnel, sans lien avec le fabricant de la X9 ni avec les marques citées, qui appartiennent à leurs propriétaires. Les images « après » sont des rendus de l'interface. Le jeu qu'on y voit, <i>Ville de nuit</i>, est une illustration inventée pour cette page.</sub>
