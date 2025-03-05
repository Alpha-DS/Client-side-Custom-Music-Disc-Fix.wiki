## Set Up Your Resource Pack
### NOTE: This page and the resource pack template will no longer be updated. Please consult online resources to build your pack.
You must have a valid resource pack in order to listen to custom music with this mod. This page will provide a step-by-step guide to creating your own custom resource pack. If you only want to test out this mod, you can simply download and use the template as your resource pack.

1. Download the resource pack template [here](https://github.com/Alpha-DS/Client-side-Custom-Music-Disc-Fix/tree/main/assets/templates). Make sure to select the correct version.
2. Gather your music files. Make sure they are in the .ogg format and in **mono sound**. A stereo sound will not fade away as you move from the jukebox. You may want to use an online converter for these tasks.
3. Determine which discs you want to replace. It is recommended that your new sound file be approximately the same length as the vanilla music. You can view their vanilla lengths on the [Minecraft wiki](https://minecraft.wiki/w/Music_Disc).
4. Rename your sound files to the discs you want to replace. For example, if you want to replace disc 13 with _Never Gonna Give You Up_, make sure your sound file is named 13.ogg.
5. Open the resource pack folder and navigate until you see the `records` directory. Delete all the existing sound files, and replace them with your new ones.
6. Navigate to the `lang` directory. If your game is not in English (US), copy the `en_us.json` file and rename it to [your language code](https://minecraft.wiki/w/Language).json. Inside, you can modify the name of your music discs. If you want to keep the vanilla name, delete the language file.
7. (Optional) You can change the resource pack icon by replacing `icon.png`, the resource pack name by renaming the folder, and the description by editing the `description` field in `pack.mcmeta`.

Your resource pack should be set up at this point, and don't forget to enable it in-game. If you encounter any issues, you can check out this [YouTube tutorial](https://www.youtube.com/watch?v=yVq8O1Ie0hE).