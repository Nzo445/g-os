<div align="center">

<img src="images/demarrage.gif" width="820" alt="Boot animation: a cloud of white dots gathers into the word GAMES, then a red dot lights up">

# GAMES

**A different way to play.**

A €20 handheld with a completely redesigned interface.<br>
Its system is called **G-OS**.

### 🔴 Coming soon

[Before / after](#before--after) · [For developers](#for-developers) · [Version française](README.md)

</div>

<br>

<img src="images/avant-apres-en.png" alt="€20. Seriously. The X9 handheld tilted, its screen split in two: original interface on the left, G-OS on the right">

## The project

The X9 is a Chinese handheld that sells for around €20. It runs plenty of retro games, but its menus are garish, badly translated and misaligned.

I kept the console and redid everything you see on screen: home, lists, settings, in-game menu, music and boot. It is all drawn in dots, in black, white and red.

I want to make this work **public, free and open to the community**. There is nothing to download yet: I am finishing the tests on my own console.

## Before / after

On the left, photos of my X9 as it is sold. On the right, G-OS. The screens are shown in French; the interface is also available in English.

| Before | After |
| :---: | :---: |
| <img src="images/avant-accueil.jpg" alt="Original home: colourful tiles on a blue background"> | <img src="images/apres-accueil.png" alt="New home: a row of dotted consoles and a Resume button"> |
| **Home** | **A clear home, with your game ready to resume** |
| <img src="images/avant-liste.jpg" alt="Original game list: grey and orange table"> | <img src="images/apres-liste.png" alt="New list: dotted controller and games in cards"> |
| **Game list** | **A proper page for each console** |
| <img src="images/avant-pause.jpg" alt="Original in-game menu: a few lines of text on black"> | <img src="images/apres-pause.png" alt="New Pause menu: large buttons, game picture and dotted volume bar"> |
| **In-game menu** | **A readable Pause menu, with a picture of the game** |
| <img src="images/avant-reglages.jpg" alt="Original settings: dated icons and cut-off text"> | <img src="images/apres-reglages.png" alt="New settings: dark cards and red sliders"> |
| **Settings** | **Aligned settings, with real sliders** |

## What makes the difference

### ▶ Resume with one button

When you leave a game, its picture stays on the home screen. Turn the console back on, press **Resume**, and carry on where you left off. Your play time is shown for each console too.

<img src="images/accueil.gif" alt="Tour of the new home screen, console by console, then music and settings">

### 🕹 Artwork for every console

Games are no longer stretched. They keep their original shape at full height, and dotted artwork fills the sides: D-pad, buttons, or a joystick for arcade games.

<img src="images/cadres.png" alt="Eight side designs: NES, Super Nintendo, Mega Drive, Game Boy, Game Boy Color, Game Boy Advance, horizontal arcade and vertical arcade">

Prefer full screen? It is one setting away.

### 📼 A cassette player

Put your music on the card and it plays inside a cassette drawn dot by dot.

<img src="images/cassette.png" alt="Music player with a large white, black and red cassette">

### Also included

- **A boot animation** with its own sound
- **Two home screens** to choose from: Pulse and Épure
- **Three save slots** per game, from the Pause menu
- **One pixel font** across the whole interface
- **French and English**, with the European console names
- **No preinstalled games**: you add your own, and nothing else

## Supported consoles

NES · Super Nintendo · Mega Drive · Game Boy · Game Boy Color · Game Boy Advance · Arcade

These are the emulators already built into the X9. G-OS changes the interface around them, not the power of the console.

## My hardware

Everything is designed and tested on **a single console: mine**.

| | |
| --- | --- |
| Model | **X9** |
| Original version | `2611201722 500S-LD` |
| Circuit board | `G20i_X9_NEW500_V15`, dated 24 October 2026 |
| Chip | Marked `STJ-6`, very likely from the Allwinner F1C family |
| Core | ARM926EJ-S, 648 MHz requested at boot |
| Original system | Melis |
| Screen | 854 × 480 |
| Storage | microSD accessible from the outside, required to boot |

<img src="images/carte-x9.jpg" width="420" alt="Circuit board of my X9: black chip marked STJ-6 and the text G20i_X9_NEW500_V15">

The exact chip model is not confirmed. Its package resembles the F1C100s and F1C200s, and the "500" in the names suggests an F1C500s. If you have already opened your X9, compare the name printed on the board with mine.

> [!WARNING]
> **No guarantee on other consoles.** Models sold under the same name may contain different parts or software. Compare your version with mine in the system information screen before trying anything.

G-OS will be installed on a **second microSD card**. Your original card stays untouched: put it back in to return to the factory console.

## For developers

Want to adapt G-OS to your console, change the interface or build your own? You can do it **by hand** or with a coding assistant such as **Claude Code** or **Codex**. This project is itself made with Claude Code.

> [!NOTE]
> My tools and code will be published here with the first version. Until then, here is what I learned about the X9, so you can start now with **your own card**.

### What you can change

| Goal | Where to look | Difficulty |
| --- | --- | :---: |
| Change images and icons | `apps/theme.bin` | ●○○ |
| Translate or fix text | `apps/lang.bin` | ●○○ |
| Change the font | `res/fonts/*.sft` | ●●○ |
| Move an element, change a colour | `apps/*.axf` | ●●○ |
| Add a feature | `apps/*.axf`, `mod/*.mod` | ●●● |
| Adapt to another model | Compare everything first | ●●● |

### How the X9 is built

<details>
<summary><b>The microSD card</b></summary>

<br>

It holds two areas. A computer only shows the second one.

| Area | Format | Position on my card |
| --- | --- | --- |
| System | FAT16 | byte `20972544` |
| Games and media | FAT32 | byte `67109888` |

These positions come from my card. Check yours before writing anything.

</details>

<details>
<summary><b>Copying the card and extracting the system on a Mac</b></summary>

<br>

On my X9, the microSD card is **accessible from the outside**: nothing to take apart. Turn the console off, take the card out and connect it to the Mac with a card reader. Then open **Terminal** and run the commands one at a time.

**1. Find the card**

```bash
diskutil list
```

Look for the `external, physical` disk that matches the size of your card, about 8 GB for mine. From here on, replace `diskN` with its name, for example `disk6`. This number changes each time you plug the card in.

If macOS says the disk is not readable, choose **Ignore**. Never click **Initialize**.

**2. Copy the whole card**

```bash
diskutil unmountDisk /dev/diskN
sudo dd if=/dev/rdiskN of="$HOME/Desktop/original.img" bs=4m
diskutil eject /dev/diskN
```

Your password stays invisible as you type it. The copy shows nothing for several minutes: **Ctrl + T** displays its progress. Then put the original card away.

> ⚠️ **Careful.** In `dd`, `if=` is what you read and `of=` is what you write. Swapping them would erase your card. No command on this page writes to a card.

**3. Extract only the system, without the games**

```bash
cd ~/Desktop
dd if=original.img of=systeme.img bs=512 skip=40962 count=90112
```

`systeme.img` must be exactly `46137344` bytes:

```bash
stat -f %z systeme.img
```

**4. Open the system files**

With [Homebrew](https://brew.sh) and 7-Zip:

```bash
brew install sevenzip
7zz x systeme.img -osysteme
```

You get a `systeme` folder with `apps`, `mod`, `res` and the rest.

**5. Keep the boot area and the system, without the games**

A 67 MB image, much lighter than the full card:

```bash
dd if=original.img of=sans-jeux.img bs=512 count=131074
```

**6. Put a modified system back into a copy**

```bash
cp sans-jeux.img essai.img
dd if=systeme.img of=essai.img bs=512 seek=40962 conv=notrunc
stat -f %z essai.img
```

`essai.img` must still be `67109888` bytes. You can write it with [balenaEtcher](https://etcher.balena.io) to your **second card**, already copied from the original.

The numbers `40962`, `90112` and `131074` match my card, in blocks of 512 bytes. On another version, check them first.

</details>

<details>
<summary><b>The system files</b></summary>

<br>

| File | Content | Format |
| --- | --- | --- |
| `apps/*.axf` | Applications: home, settings, music, emulators | 32-bit ARM ELF |
| `mod/*.mod` | Shared services, such as the desktop and display | 32-bit ARM ELF |
| `apps/theme.bin` | 889 interface images | Table of 64 bytes per image from `0x740`, image count at `0x14` |
| `apps/lang.bin` | 447 texts in 24 languages | One table per language: `0x400` English, `0x470` French |
| `res/fonts/*.sft` | Fonts, one per size | Pre-drawn dots |

</details>

<details>
<summary><b><code>AZ10</code> compression</b></summary>

<br>

Many images and program sections start with `AZ10`. It is standard LZMA with a different header:

| Bytes | Content |
| --- | --- |
| 0 to 3 | `AZ10` |
| 4 to 7 | Decompressed size |
| 8 to 12 | LZMA properties |
| 13 onwards | Data |

```python
import lzma, struct

def decompress(b):
    assert b[:4] == b"AZ10"
    size = struct.unpack_from("<I", b, 4)[0]
    header = b[8:13] + struct.pack("<Q", size)
    return lzma.LZMADecompressor(lzma.FORMAT_ALONE).decompress(header + b[13:], size)
```

</details>

<details>
<summary><b>Traps I ran into</b></summary>

<br>

- **The screen is rotated.** The picture is shown at 854 × 480 but stored in memory as 480 × 854. Forget it and everything turns by 90 degrees.
- **Space is tight.** In an `.axf`, a recompressed section must fit in the space of the original.
- **Emulators are separate.** There are 29 on my console. A change to the in-game menu has to be made, and tested, in each one.
- **A black screen does not mean a dead console.** It boots from the microSD card: put your original card back in.

</details>

### By hand

1. **Copy your whole original card**, then put it away. Always work on a second card.
2. **Note your version** in the system information screen and compare it with mine.
3. **Extract the system area** from your copy and open the files. The Mac commands are just above.
4. **Start small**: one image in `theme.bin` or one text in `lang.bin`.
5. **Check the new image on your computer**, write it to the second card, then try it.

Useful tools: Python with Pillow for images, Ghidra or Capstone to read the programs, Unicorn to test them without the console.

### With Claude Code or Codex

Put the copy of your card in a folder, open your assistant there and paste this message. Replace the parts in brackets.

```text
I want to adapt the interface of my handheld console [X9].
Version shown on the system information screen: [2611201722 500S-LD]
Full copy of my card: [original.img]
What I want to change: [the colour of the home screen]

First read the "For developers" section of README.en.md in
https://github.com/Nzo445/g-os

Rules:
- Never modify original.img. Work on a copy.
- Never write to a card or disk without my approval.
- Check positions and formats on MY copy. Those in the repository come
  from another console and may differ.
- If my version is different, compare before changing anything.
- Make one small change at a time and show me a preview.
- Before each test, check the system partition, the file sizes, and that
  nothing else has changed.
- Tell me what is verified and what still has to be tried on the console.

Start by analysing the copy and telling me what you recognise.
Do not change anything yet.
```

The assistant can be wrong, and it cannot see your console. **A photo of the screen after each test** helps it more than a long explanation.

### Share your work

Another version of the X9, a discovery, an interface idea? Open an issue with your model, your version and a photo.

Do not publish the copy of your card: it contains the manufacturer's system and games that are not free to share. Share your tools, images and explanations instead.

## Where the project stands

- [x] New home, lists and settings
- [x] Pause menu and saves
- [x] Artwork for each console
- [x] Cassette player
- [x] French and English
- [ ] Final tests on the console
- [ ] Installation guide
- [ ] Tools and source code
- [ ] First public release

To hear about the release: **Watch → Custom → Releases**, at the top of this page. A ⭐ also helps people find the project.

## Questions

**Can I install it now?**<br>
Not yet. The first version will be published here, with its guide.

**Will it include games?**<br>
No. No games, and no links to download any.

**Will it work on my console?**<br>
On an X9 with the same version as mine, that is the goal. On anything else, I cannot promise. If yours is different, open an issue with the model and the version it displays.

---

<sub>A personal project, not affiliated with the maker of the X9 or with the brands mentioned, which belong to their owners. The "after" images are renders of the interface. The game they show, <i>Ville de nuit</i>, is an illustration made up for this page.</sub>
