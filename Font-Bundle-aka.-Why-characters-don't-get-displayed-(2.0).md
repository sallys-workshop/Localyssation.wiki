# What for?
Sometimes you might find that some characters in your language displayed as "□", especially for *Chat boxes, Chat bubbles, Player names, and Items on the ground*. This is a **font problem**. That is, some vanilla font does not contains characters from your language. Or, you are not satisfied to the way ATLYSS displays characters from your language. Here Localyssation provides a solution called **"Font Bundle"**.

# What is it? And how it works?
A font bundle is an "Asset Bundle" file mainly providing fonts, with `.fontbundle` as its file name suffix. The only thing it does is to provide Localyssation loadable `Font`s and `TMP_FontAsset`s. Mostly, characters displayed as "□" are because they are used in a `TMPro_Text` type text box provided by Unity, and unfortunately they are using a font not compatible to your language. `TMPro_Text` type text boxes are used in ATLYSS to display "text-in-world", which means text boxes that come with entities such as NPC, dropped item, players and so on. This special type of text box only accept `TMP_FontAsset` as their font type, which is basically a piece of pre-rendered texture of all possible textures, thus not very compatible for different languages.

# How to make a Font Bundle?
## Step 1: Learn how to pack an AssetBundle with UnityEditor
First you download and install a Unity editor. Here we suggest using Unity 2022.3.60 f1 (Consistent with ATLYSS Unity version). Any version near is OK.

As for creating a Unity AssetBundle? There are plenty of lessons and tutorials on Internet. You can DOT IT! We believe in you!

## Step 2: Adding fonts to Font Bundle
Suppose you have gotten one or more preferred font files in TTF/OTF format. And at least one character set of your target language.
1. Create an empty Unity project, or existing ones, they all work. 
  1. Install TextMeshPro Package if you haven't had it.
2. Add your TTF/OTF font files to the Unity project.
3. Click `Window` on top bar menu, select `TextMeshPro` --> `Font Asset Creator`. There should be a small tool window appearing, entitled "Font Asset Creator" <img width="339" height="858" alt="图片" src="https://github.com/user-attachments/assets/2c0d49a2-ad6f-4443-b98a-859356298d26" />
4. Set Source Font File to your target font file
  1. Adjust `Sampling Point Size` to a proper size, I suggest no less than 36. The bigger the clearer your characters are, but take up more area for single character in atlas.
  2. If you have a character file, set `Character Set` to `Characters from file`. If you can enumerate all characters you need, set to `Custom Characters` and type them inside the text input box below.
  3. Click on `Generate Font Atlas` and wait till it's done.
  4. Check the output below. If `Characters excluded from packing` is not empty, that means you have rather too big `Sampling Point Size` or too small `Atlas Resolution` (how big the pre-rendered font picture is). Adjust them till there is nothing left in your `Characters excluded from packing`.
  5. Click `Save` or `Save as...` to save your newly created `TMP_FontAsset`.
5. Pack the font TTF/OTF file and `TMP_FontAsset`(suffix `.asset`) you just created into an AssetBundle
6. Find the assetbundle and append `.fontbundle` to its file name
## Step 3: put it in anywhere under your `BepInEx/plugins`
Any where under that folder is OK. Subfolders are OK. As long as it keeps `.fontbundle` as its name suffix.

However, if you are a language pack author, I suggest you put and publish the Font Bundle with your language pack.

## Step 4: edit your language descriptor file `localyssationLanguage.json` to apply fonts.

Replace value of `fontName` in `chatFont` with the `TMP_FontAsset` filename you included in your Font Bundle. Restart the game. Now these annoying squares should be gone. 

If you want to replace other fonts in game, use `fontReplacement` field. Note that inside these you can only use the ordinary `Font` type of font as `fontName`. For example, 
```json
"CENTAUR": {
  "fontName": "Arial",
  "fontScale": 1.0
}
```
means to replace all `CENTAUR` fonts in game with `Arial` (if provided by your bundle).

# Disclaimer
The only font this project provide is [*unifont*](https://www.unifoundry.com/unifont/index.html), an open-source font with GNU GPLv2+ with the GNU Font Embedding Exception and the SIL Open Font License version 1.1, as a base font for as much characters as possible.

When creating and using of Font Bundles, users should pay attension to **copyright of fonts**. (Lots of fonts provided by Windows and Adobe are limited and should not be used for embedding.) We are not responsible for any problems caused by copyright of other fonts that users use. We do not encourage users to use any fonts or Font Bundles that are violating copyrights.
