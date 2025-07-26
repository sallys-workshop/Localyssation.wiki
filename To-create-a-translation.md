# How To Install
Same as [TheMysticSword's Guide](https://github.com/TheMysticSword/Localyssation/wiki/For-Translators#setup)

# Turn On Translator Mode
- Open Settings interface
- Go to `Mods` panel
- Find `Translator Mode` and turn it on

## Generate Template Translation Package Files
After `Translator Mode` is on, you can turn on `Create Default Language Files On Load` option. Then you restart game with Localyssation loaded. Localyssation will generate a `defalutLanguage` folder at where you put your `Localyssation.dll`. 

**Do not edit them directly!** Because these files will not be loaded and will be rewritten anytime you start the game with `Create Default Language Files On Load` option on. You should move/copy them to any other places to start your work.

# How to create your own language pack
## Register Your Language With `localyssationLanguage.json`
First step of translation is to create this descriptor file to register your language. This file can be put anywhere under `plugins` folder. But its file name must be `localyssationLanguage.json`. Here we take Simplified Chinese as an example:
```json
{
  "code": "zh-CN",
  "name": "简体中文",
  "autoShrinkOverflowingText": false,
  "chatFont": {
    "fontName": "LiberationSans-ChillGSans SDF"
  },
  "fontReplacement": {
    "Roskell": {
      "fontName": "LiberationSans-ChillGSans"
    }
  },
  "componentSpecifiedFontReplacement": {}
}
```
- `code` is a string of your language code. This field will be used in your translation file name.
- `name` is how it is going to show in in-game language dropdown selection. <img width="446" height="184" alt="图片" src="https://github.com/user-attachments/assets/8f1fbbb3-c29a-486e-8305-5f6bcb3dcf01" />
- `autoShrinkOverflowingText` is whether the mod should shink texts when texts are too long.
- `chatFont` is an object that contains information of the font you want to use to display text. This necessary when your language contains characters/letters that is not ASCII
  - This will replace any `TMP_Text` type of text boxes in game, includes:
    - Chat box and chat bubbles
    - Name of items on-the-ground
    - Name tag of NPCs and players
    - Map name in left top of your UI
  - [How to make this replacement](https://github.com/sallys-workshop/Localyssation/wiki/Font-Bundle-aka.-Why-characters-don't-get-displayed-(2.0)#step-4-edit-your-language-descriptor-file-localyssationlanguagejson-to-apply-fonts). Leave them blank string if you want to use vanilla font.
- `fontReplacement` defines how the language replace fonts in game. For each key-value, key is vanilla font name, which will be shown in log; value is same as `chatFont`
- `componentSpecifiedFontReplacement`: If you want to specify the font of a very text box, use this field. Keys are the path to that `GameObject` (use [Unity Explorer](https://thunderstore.io/c/atlyss/p/LethalCompanyModding/Yukieji_UnityExplorer/) to find out). And value are a font defination same as above.

## Translation Files
In Localyssation 2.x, we introduce YAML format to translation files. It is same format that *Stellaris* uses to storage translations. This format is easier to parse and load by any other tools you may use.

Firstly, rename the `default_language.yml` file to something like `[any name here].<language code>.yml`. `language code` must be the same with what you just defined in `localyssationLanguage.json`. If there is an mismatch that yml file will not be loaded to your language. Now this file can be moved to anywhere you like as long as they are in `plugins` folder of BepInEx.

Now, you can grab a text editor and open that yml file, and start your translation.

**What will happen if there are 2 or more files named in `[any name here].<language code>.yml` format?**

They will be loaded in the order of their file name. For instance, if you have `00_example.zh-CN.yml` and `01_translation.zh-CN.yml`, they both will be loaded. For duplicated translation keys in both file, translation in `01_translation.zh-CN.yml` will be used, because it is loaded later and will overwrite the translation with the same key in `00_example.zh-CN.yml` (For version 2.1+ only. Behaviors of that is undetermined in 2.0.x).

## Legacy Translation File (TSV)
For `strings.tsv` format translation file, please refer to [TheMysticSword's Guide](https://github.com/TheMysticSword/Localyssation/wiki/For-Translators). This is a legacy version of translation file format. **It is compatible**, but we suggest you to use `yml` format with Localyssation 2.x.



