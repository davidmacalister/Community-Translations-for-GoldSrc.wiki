### Repository Structure:
```
Community-Translations-for-GoldSrc/
├── bshift/
├── cstrike/
├── czero/
├── czeror/
├── dmc/
├── Docs/
│   ├── img/
│   |   ├── logos/
│   |   └── readme/
│   └── Readmes/
├── dod/
├── gearbox/
├── ricochet/
├── tfc/
├── Tools/
│   ├── Compilator/
│   ├── Linux/
│   |   ├── Newsbsp/
│   |   └── Wadmaker/
│   ├── src/
│   └── Windows/
│       ├── Newsbsp/
│       └── Wadmaker/
├── UI/
│   └── Translations/
│       └── GoldSrc/
│           ├── valve/
│           │   ├── Original/
│           │   └── Original/
│           └── ricochet/
│               ├── Original/
│               └── Original/
│              
└── valve/
```
### Submodule Structure
The organization of the submodules consists of the root containing a folder for each language, a folder for the extracted original content, one for the PSDs, and one for documentation:

- **`Docs/`** — Documentation and explanatory files
- **`Original/`** — Files extracted from the game (only content that can be translated)
- **`PSDs/`** — Editable files in the `.psd` (Photoshop) format
- **`PT-BR/ etc...`** — Folders with files translated into the language (such as the BMPs of the translated textures)

### Structure within Language Folders
Each language has two main folders:

- **`Compilation`** — Files ready to be placed in the game
- **`Translation`** — Translation content, such as `.bmp` textures

The general structure of the submodules follows the patterns below:

<details>
  <summary><b>Half-Life</b></summary>

```
valve/
├── Original/
│   ├── bsp/
│   │   ├── hldemo2/
│   │   ├── hldemo3/
│   │   └── rocket_frenzy/
│   ├── logos/
│   ├── mdl/
│   │   ├── models/
│   │   │   └── player/
│   │   │       ├── barney/
│   │   │       ├── bbbbarney/
│   │   │       └── ivan/
│   │   └── models_hd/
│   └── wad/
│       ├── cached/
│       │   └── rest/
│       ├── decals/
│       │   └── rest/
│       ├── gfx/
│       ├── halflife/
│       └── spraypaint/
│       │   └── rest/
├── PSDs/
│   ├── bsp/
│   │   ├── hldemo2/
│   │   ├── hldemo3/
│   │   └── rocket_frenzy/
│   ├── logos/
│   ├── mdl/
│   │   ├── models/
│   │   │   └── player/
│   │   │       ├── barney/
│   │   │       ├── bbbbarney/
│   │   │       └── ivan/
│   │   └── models_hd/
│   └── wad/
│       ├── cached/
│       ├── decals/
│       ├── gfx/
│       ├── halflife/
│       └── spraypaint/
```

### Language structure:
```
PT-BR/
├── Compilation/
│   ├── valve/
│   ├── valve_addon/
│   └── valve_hd/
├── Translation/
│   ├── bsp/
│   │   ├── hldemo2/
│   │   ├── hldemo3/
│   │   └── rocket_frenzy/
│   ├── logos/
│   ├── mdl/
│   │   ├── models/
│   │   │   ├── bmp/
│   │   │   └── player/
│   │   │       ├── barney/
│   │   │       ├── bbbbarney/
│   │   │       └── ivan/
│   │   └── models_hd/
│   └── wad/
│       ├── cached/
│       ├── decals/
│       ├── gfx/
│       ├── halflife/
│       └── spraypaint/
```
</details>

##

<div align="center">

**Documentation**

[← Introduction](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki/Introduction) &nbsp;|&nbsp; [Programs used →](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki/Programs-Used)

</div>