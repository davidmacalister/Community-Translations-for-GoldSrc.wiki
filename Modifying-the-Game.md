To modify the game, we have automated some tasks, such as applying textures to WADs and BMPs. You will need to manually apply the translation to the following files: gfx.wad and the models.
### BMPs, WADs, and applying the project to the game
You will have 3 main options:

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Compilator2.png">

``1. Compile everything`` - Compiles all `.wad` and `.bsp` files for all games and places them in the Compilation folder.

``2. Compile game`` - Compiles all `.wad` and `.bsp` files for a specific game and places them in the Compilation folder.

> [!NOTE]
> In the list of games to compile, when the game's name is green, it means that this game has the language you are working on added; when it is red, it means the language is not included.
>
> <img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Compilator3.png">

``3. Mount`` - Creates all the necessary symbolic links for the project.

> [!TIP]
> If your game folders are not on the `C:` drive, you can change the path to your game in the script settings.

Just select a function and that's it; the textures will be applied to the game.

### Models
You will need the [Half-Life Asset Manager](https://github.com/SamVanheer/HalfLifeAssetManager/releases/tag/HLAM-V3.0.0). Open the model you want to translate, which will be in `valve_addon` inside the language folder. In this example, I took `barney.mdl`. Upon opening the model, go to the <kbd>Textures</kbd> tab *[1]*. There is a section with the text "Textures"; click on the selector or scroll *[2]*. Once you have selected the texture you want to translate, click on <kbd>Import Texture</kbd> *[3]* and select the BMP. In this case, use the `mdl/models` folder. Now, save the model with <kbd>Ctrl</kbd> + <kbd>s</kbd>.

<details>
  <summary><b>Images</b></summary>

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Model0.png">
<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Model1.png">
</details>

### Gfx.wad
Open GfxWad.exe, select the `gfx` folder for your language, and click OK. This will generate the gfx.wad in the selected `gfx` folder; move it to the `valve_addon` folder of your compilation.

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Gfx1.png" width="40%"> <img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Gfx2.png" width="29%">

To add your alphabet, you need to edit `conchars.txt` and `creditsfont.txt` respectively. They contain the font information, where you must provide the character [font], the number of pixels from the left border to the first pixel of the character in the image [x], the number of pixels from the top to the start of the character in the image [y], and the width of the character in pixels [width].

<img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-GoldSrc/refs/heads/main/Docs/img/Gfx0.png" width="40%"> <img src="https://raw.githubusercontent.com/source-br/Community-Translations-for-Half-Life/refs/heads/main/Original/wad/gfx/conchars.bmp" width="50%"> 

> [!NOTE]
> This is no longer necessary for the Steam version; the Steam version fonts are TrueType. This is only necessary for it to work in mods or engines without TrueType support, such as Xash3D in its current state.

##

<div align="center">

**Documentation**

[← How to Translate](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki/How-to-Translate) &nbsp;|&nbsp; [Submitting the translation to the project →](https://github.com/source-br/Community-Translations-for-GoldSrc/wiki/Submitting-a-Translation-to-the-Project)

</div>