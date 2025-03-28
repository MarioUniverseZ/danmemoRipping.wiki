# Files
Consists of 3 files: `.png`, `.atlas` and `.skel`.
* `.png`: the image of the costume separated by its parts.
* `.atlas`: configures the movements and position of separated costume parts. Can be opened via notepad.
* `.skel`: spine-exclusive file. Cannot be opened neither via notepad nor binary viewer.

# Paths
## `\data\com.danmemo\files\contents\4\files\spine`
The `4\files\spine` folder contains these subfolders:

### `characterSpine`
Contains battle animation files for all controllable characters. The filename structure is the same as [`3\files\character`](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Card-Portraits#character-number-table)'s.

![helga_idle_action](https://github.com/user-attachments/assets/df48aa01-516e-4c73-9aef-e60b4d29ddbc)

### `enemySpine`
Contains basic battle animation files from enemies.

![spider](https://github.com/user-attachments/assets/613f7f4c-9b02-4fa7-b789-164290152f16)

#### Filename Scheme
![image](https://github.com/user-attachments/assets/6958b0db-96d5-491a-a8e0-bf6a829e3378)

* red: no meaning
* blue: enemy type
    * `1` = monsters
    * `2` = enemies in character shape. note that this costume is exclusive when this character is an enemy, you can't get this through the gacha section
    * `3` = enemies in character shape and this skin also exists in `3/character`
* green: enemy number (different from the character number)
* yellow: which species or outfit of the enemy

### `realCharacterSpine`
Contains 2D animation files used in `INTERACT` section and the profile.
![image](https://github.com/user-attachments/assets/e8425ce6-4110-4ee1-8c02-410cfd99d1bd)

#### Filename Scheme
![image](https://github.com/user-attachments/assets/b57819a1-6a56-4ca1-8d75-c37e7327888e)

* red: no meaning
* blue: character number, same as `3\files\character`
* green: the number of the costume of the character
* yellow: extended image files for this costume, ends with `2` or `3`

Unfortunately, however, **these files are not applicable to this tutorial**.(See [⚠️Note](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Battle-Animation-Files#%EF%B8%8Fnote) below)

## `\data\com.danmemo\files\contents\5\files\spine\enemySpine`
Contains extended battle animation files from enemies. (Notice that the number after `contents` is `5` instead of `4`)<br>
![dark](https://github.com/user-attachments/assets/9212edc6-2fef-4c64-9528-c8ad5900fc29)<br>
(yes, this one is in `enemySpine` folder)

Filename scheme is the same as `4\files\spine\enemySpine`'s.

# Exporting animation as image files
## Exporting image with transparent background
### Requirements
- [GIMP](https://www.gimp.org/)

So first extract `.png`, `.atlas` and `.skel` files with the same filename anywhere.(I'm using `【Song of Awakening】Lefiya Viridis` for example)

![image](https://github.com/user-attachments/assets/18effc38-e154-446d-9bc9-15ef0be59ee3)

Then head to https://naganeko.pages.dev/spine-gif/ , scroll down and change the size of the workspace(it caps at 2000x2000) and hit `Regen workspace`. When the website asks to change the workspace or not, click `Confirm`.

![image](https://github.com/user-attachments/assets/b4a71ff4-6cc9-4a79-8ad9-af624177fb19)

Import these 3 files either via the `Add Skeleton` button or drag & drop into the gray area, then you'll see the character(Lefiya) in it.<br>
(If you wanna reopen the file just refresh the website and re-import the files. don't click the `Reload` button, it just duplicates the character)

![image](https://github.com/user-attachments/assets/2c20ddee-2591-44fe-a57a-bf1f3a3d0c92)

![image](https://github.com/user-attachments/assets/467b97d3-78b3-44d3-a416-3a3048a950f1)

![image](https://github.com/user-attachments/assets/1eeb9acd-d60d-4a9f-bbc3-b2e53539fbf6)

The selectable menu next to the `Play` button is the motion menu, you can preview and see the animations you want. Click the `Add Motion` button to add the desired animation into the motion list if you want to export this motion into the image file. (the order matters!)

Once the motions you want are decided, adjust the image scale(the blue rectangle) and the GIF bound to a reasonable size(the red rectangle). Slide the bar above the motion list to check if the sprite/animation fits the GIF bound.

Once done, select the split method as `Delay Per Frame` and adjust the delay(in milliseconds) between frames(I usually use 30ms) then hit `Generate Frame`(in this tutorial I add `variable_chant` then `attack` so it looks like do buff motion first and then attack). The website shows all images frame-by-frame.

![image](https://github.com/user-attachments/assets/6e4e29bc-70cd-41d3-960c-168966cc7b0b)

Then click `Save as a ZIP`(you can check all the images again if some of them over the bound and you didn't notice). Once done, extract all frame-by-frame images anywhere.

Run GIMP, choose `File` -> `Open As Layers`, select all extracted files and hit `Open`(it takes time to read all of them if the amount of images is massive). Once all the images are imported, the GIMP window would look like this:

![image](https://github.com/user-attachments/assets/f09e0b16-b95d-4014-9f85-69b1c4703abf)

Then choose `File` -> `Export As...` and select the file type to `GIF` then hit `Export`. You will see the window below:

![image](https://github.com/user-attachments/assets/e14e9334-a0d1-4672-94d5-c32b6a092ad4)

Leave `As Animation` checked, change delay to 30ms(the number you decided from the spine to gif conversion website just now) and select frame disposal method to `One frame per layer(replace)` then hit `Export`.

The final output would look like this:

![example](https://github.com/user-attachments/assets/5e959d41-6d45-4a50-855e-fdf1fcfead7d)

And nice! You've got the transparent animation GIF files!

## Exporting image with white background(non-transparent)
Once finished configuring the scale and GIF bound, adjust the frame delay to the value you chose and hit `Generate`(it also takes time to process). You will see the preview image with white background.

![image](https://github.com/user-attachments/assets/4e394b5b-9bc2-4904-a260-1ddde28822de)

Once done, hit `Save`.

The final output would look like this:

![1041018024_mix_75_30_20230818-204524](https://github.com/user-attachments/assets/66c7fdcb-a8aa-4437-b9ab-80cb80a459d8)

And that's pretty much it.

# ⚠️Note
* Both transparent and non-transparent images may look buggy at some subtle places, such as character's shoes gets reversed.
* Non-transparent image may lose sprite(s) if it's/they're white(which can be seen on the output with the white background in this tutorial, you can see Lefiya attacks without any motion sprites).
* If you import files from `spine\realCharacterSpine`, you will lose all facial details like this:<br>
![image](https://github.com/user-attachments/assets/aa3724cc-905a-4393-a3d8-2c8ec865f2b9)