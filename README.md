[README.md](https://github.com/user-attachments/files/37051558/README.md)
<div align="center">

<img src="assets/icon.png" width="120" alt="Arix">

# Arix

**Open, preview, edit and build Marvel Rivals mods, all in one app.**

[![Version](https://img.shields.io/github/v/release/booda7mX/Arix?style=for-the-badge&label=version&color=2668b8)](https://github.com/booda7mX/Arix/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/booda7mX/Arix/total?style=for-the-badge&color=228b3a)](https://github.com/booda7mX/Arix/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-444?style=for-the-badge)

### [⬇️ Download the latest version](https://github.com/booda7mX/Arix/releases/latest)

No installer. Just open the `.exe`.

</div>

---

> [!NOTE]
> The mods you open are never changed, and the game's own files are only ever read.

## ✨ What it does

### 📦 Mods
- Opens `.utoc` / `.ucas` / `.pak` mods, folders of them, and `.zip`, `.7z` and `.rar` archives. Drag and drop works.
- Shows every asset in a clear tree, with pictures of the heroes and skins on their folders.
- Rename, move, copy, delete and add files, with undo.
- Open several mods together and combine them into one. Files that are in more than one mod are marked.
- Give a texture a picture of your own from a PNG.

### 👁️ Preview
- Meshes in 3D with their colours, materials, and textures.
- Sounds: `.wem`, everything in a `.bnk`, and the sounds an event plays, with their real names.
- Any asset as JSON.

### 🎮 Game files
- **Browse characters:** pick a hero and a skin, and get just that skin's files. Choose whether its sounds and VFX come along. `PS` marks skins that are a recolour of another one.
- **Open game files:** look through everything in the game, and export from it.

### 📤 Export

| | Formats |
|---|---|
| Textures | PNG, JPG, TGA, DDS |
| Sounds | WAV, MP3, WEM |
| Models | PSK, with materials and textures if you want them |
| Anything | JSON, raw data |

## 🚀 Getting started

1. Download `Arix_x.x.x.exe` from [Releases](https://github.com/booda7mX/Arix/releases). There's nothing to install. Keep it in a folder of its own.
2. Open it, and go to **Settings > Files**. Press **Reload** to get the AES key and the mappings.
3. Pick the game's `Paks` folder there too:
   `...\MarvelRivals\MarvelGame\Marvel\Content\Paks`
4. Drop a mod on the window, or press **Browse characters**.
5. When you're done, press **Build mod**. It can go straight into the game's `~mods` folder.

Your open mods and edits are saved as you go, and are there again next time.

## ⌨️ Shortcuts

| Keys | |
|---|---|
| `Ctrl + B` | Build mod |
| `Ctrl + N` | Start new |
| `Ctrl + Z` | Undo |
| `Ctrl + F` | Search |
| `Ctrl + M` | Move to folder |
| `Ctrl + A` | Select all |
| `F2` / `Del` | Rename / delete |
| `Ctrl + R` | Restart Arix, even if it's stuck |
| `Space` | Play or pause a sound |
| `Shift` | Next sound |

## 🔄 Updates

When there's a new version, a green button appears at the top. Press it, and Arix downloads the new version, opens it with your mods and edits, and removes the old one. Your settings stay.

## 🔒 Internet and privacy

Arix needs an internet connection. It asks its server whether it's available when it starts and while it's open, and the owner can turn it off for everyone. If that happens while you're using it, your edits are saved first.

The owner can see a code for your PC, which copy of Arix it is, its version, and when and how often it was used. The code can't be turned back into anything about your PC. Names, files and mods are never sent. Arix tells you this before it sends anything.

## 🐛 Found a bug?

[Open an issue](https://github.com/booda7mX/Arix/issues/new) and tell me:

- your Arix version (it's at the top of the window)
- what you did, and what happened
- a screenshot, or the text from the **Logs** button at the bottom of the window

## 🛠️ Build it yourself

You need [Rust](https://rustup.rs), a C compiler, and `UAssetTool.dll` in the `assets` folder.

```
cargo build --release
```

## 📄 License

GPL-3.0. See [LICENSE](LICENSE).

Arix includes these, whose licenses ask to be named:

- [UAssetToolRivals](https://github.com/XzantGaming/UAssetToolRivals) by XzantGaming (GPL-3.0)
- [LAME](https://lame.sourceforge.io) (LGPL-3.0)
- [rar-reader](https://crates.io/crates/rar-reader), made from libarchive (BSD-2-Clause)
- [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) (OFL-1.1)
- The Rust libraries listed in `Cargo.toml`, under their own licenses

---

<div align="center">

Developed by [**booda7mX**](https://github.com/booda7mX)

<sub>Not affiliated with NetEase or Marvel.</sub>

</div>
