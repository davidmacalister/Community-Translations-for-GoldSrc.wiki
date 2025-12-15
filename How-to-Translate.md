### UI Texts
The interface texts are located in the `UI` folder of the repository, separated by game and by language. You can translate the table into your language.

### Textures
All textures have their editable version in `.psd` format in the PSDs folder. Open the folder, choose the PSD, and start translating the textures; first, see how the PSDs are organized.

> [!NOTE]
> Some textures are not fully reproducible faithfully with fonts, so we use **rasterized versions** when necessary.

### Standard PSD Structure

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/psdlayers.png">

The layer structure follows this standard:

| Folder/Layer | Function |
| ------------ | ------ |
| **Translations** | Where all translations and, if present, the recreation of the original texture are located |
| **PT-BR / RU / etc...** | Content translated into the folder's language |
| **Rasterized** | Rasterized text → **cannot** be edited |
| **Stylized** | Version with a font more suitable for the country (real official signs, etc.) |
| **Semi-editable** | Has **both** rasterized and editable parts |
| **Editable** | Fully editable text and elements |
| **Overlay** | Dirt and details reused from the original texture (no clipping mask) |
| **Fx** | Effect layers with a clipping mask |
| **Text** | All used texts and typographies |
| **Recriation** | Best possible recreation of the original texture |
| **No text** | Clean texture → without text |
| **Original** | The game's original texture |

> [!NOTE]
> The project started as a translation for Portuguese (Brazil). Therefore, many `.psd` files **still do not have an original recreation**. If the `Recriation` folder is missing inside the `.psd`, use `PT-BR` as a base.

Simply copy the PT-BR or Recriation folder, rename it to your language's acronym in uppercase (e.g., `RU`), and start the translation and save the changes to the PSD.

## How to add a new language to the project
Have [Python](https://www.python.org/downloads/) installed and run the `main.py` script. When you run it for the first time, a language selection screen will appear — for both the interface and the project. In the selection part, you can choose an existing language or add a new language.

> [!TIP]
> It is possible to change the language or add a new one later in the settings.

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Compilator0.png">

When selecting to add a new language, you must choose which project you want to add the language to, for example, `valve` (Half-Life) *[1]*, and then fill in the acronym of the language you want to translate to, for example: `RU` *[2]*. Then fill in the requested fields and press enter. If the language you typed already has the data, it will show a warning and the data will appear; they are inside the brackets *[3]*. Just press enter without filling anything, and it will use the saved data.

<details>
  <summary><b>Project List</b></summary>

| Folder | Game | 
| ----- | ---- |
| `bshift` | Half-Life: Blue Shift |
| `cstrike` | Counter-Strike |
| `czero` | Counter-Strike: Condition Zero |
| `czeror` | Counter-Strike: Condition Zero Deleted Scenes |
| `dmc` | Deathmatch Classic |
| `dod` | Day of Defeat |
| `gearbox` | Half-Life: Opposing Force |
| `ricochet` | Ricochet |
| `tfc` | Team Fortress Classic |
| `valve` | Half-Life |
</details>

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Compilator1.png">

After this, a folder will be generated with the desired language, with the contents copied from `Original`. From there, copy the translated textures from the PSDs and overwrite the original BMPs in the generated language folder (e.g., `RU`).

## Adding PSD textures to the language you added
Now that you have translated the PSD textures into your language, it is time to apply them to the BMPs, which will be the textures used for compilation. Open Photoshop with the PSD of the texture you translated *[1]* and the same texture in BMP that is inside the language folder (in this example, I used `generic69` which is in the `wad/halflife` folder). Now, you must only turn on the visibility for the language folder you want to apply to the BMP *[2]*, right-click on the `Translations` folder *[3]*, and merge the folder *[4]*. Press <kbd>Ctrl</kbd> + <kbd>a</kbd> and copy the merged layer <kbd>Ctrl</kbd> + <kbd>c</kbd>, go to the BMP you opened *[5]*, paste the texture <kbd>Ctrl</kbd> + <kbd>v</kbd>, and save the BMP with <kbd>Ctrl</kbd> + <kbd>s</kbd>.

> [!WARNING]
> Do not save the PSD after merging the group; close it without saving, or you will render the PSD useless. If you are already translating the PSDs and applying them to the BMPs, save the PSD when you finish translating, and only then apply it to the BMP.

> [!NOTE]
> **Why not just export as BMP?** The texture has a defined 8-bit color palette. When exporting as a BMP, a BMP with a different color palette will be generated, which is why you need to paste over the original, as it will preserve the texture's original palette.

> [!TIP]
> If, when pasting the translated image over the original, the colors look noticeably different or bugged, try doing it using LibreSprite.

<details>
  <summary><b>Images</b></summary>

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Apply0.png">
<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Apply1.png">
<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Apply2.png">
<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Apply3.png">
</details>

Now that you have translated and applied the changes to the BMPs, you can apply the translation in the game.

##

<div align="center">

**Documentation**

[← Fonts Used](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki/Fonts-Used) &nbsp;|&nbsp; [Modifying the game →](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki/Modifying-the-Game)

</div>