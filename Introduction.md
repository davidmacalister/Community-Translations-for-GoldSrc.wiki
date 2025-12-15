### Downloading the Repository
> [!WARNING]
> Do not download the repository using the GitHub .zip file.

You first need to have the repository downloaded on your computer. Install [Git](https://git-scm.com/install/windows) and paste the command below into your CMD (use the `cd` command to navigate to the desired folder) or clone via VSCode.

<details>
  <summary><h4>Image</h4></summary>

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Explorer0.png">
</details>

```
git clone https://github.com/source-br/Community-Translations-for-GoldSrc.git
```
<details>
  <summary><h4>Image</h4></summary>

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Cmd0.png">
</details>

The repository stores the projects in submodules. To download all submodules, use the command below (inside the repository folder):

> [!NOTE]
> The Half-Life submodule is necessary for any project you want to translate, as its contents are used in all GoldSrc games.

```
git submodule update --init --recursive
```
<details>
  <summary><h4>Image</h4></summary>

![](https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Cmd1.png)
</details>

To download a specific submodule, use the command below (inside the repository folder):

```
git submodule update --init \<submodule name\>
```

for example `valve`:

<details>
  <summary><h4>Which submodule belongs to which project?</h4></summary>

| Folder | Project | 
| ----- | ---- |
| `bshift` | Community Translations for Half-Life: Blue Shift |
| `cstrike` | Community Translations for Counter-Strike |
| `czero` | Community Translations for Counter-Strike: Condition Zero |
| `czeror` | Community Translations for Counter-Strike: Condition Zero Deleted Scenes |
| `dmc` | Community Translations for Deathmatch Classic |
| `dod` | Community Translations for Day of Defeat |
| `gearbox` | Community Translations for Half-Life: Opposing Force |
| `ricochet` | Community Translations for Ricochet |
| `tfc` | Community Translations for Team Fortress Classic |
| `valve` | Community Translations for Half-Life |

</details>

```
git submodule update --init valve
```

Now that you have the repository and the submodule for the game project you wish to translate.

##

### General Project Information

<details>
  <summary><b>Half-Life</b></summary>

### Textures
**Total Textures:** **427**

| Folder / File | Quantity |
| --------------- | ---------- |
| `decals.wad` | 18 |
| `halflife.wad` | 362 |
| `logos` | 6 |
| `models` | 26 |
| `models_hd` | 10 |
| `gfx.wad` | 3 |
| `spraypaint.wad` | 2 |

</details>
<details>
  <summary><b>Ricochet</b></summary>

### Textures
**Total Textures:** **2**

| File | Quantity |
| ------- | ---------- |
| `cached.wad` | 2 |

</details>

The projects are composed of:

- [`.wad`](https://developer.valvesoftware.com/wiki/WAD) — Files that contain textures
- [`.mdl`](https://developer.valvesoftware.com/wiki/MDL_(GoldSrc)) — Models with embedded textures
- [`.bsp`](https://developer.valvesoftware.com/wiki/BSP_(GoldSrc)) — Maps, which may also contain internal textures
- [`.wav`](https://developer.valvesoftware.com/wiki/WAV) — Audios, which contain the game's voice lines
- `.txt` — Interface and titles texts.

##

<div align="center">

**Documentation**

[← Documentation](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki) &nbsp;|&nbsp; [How to navigate the repository →](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki/How-to-Navigate-the-Repository)

</div>