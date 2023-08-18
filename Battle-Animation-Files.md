# Files
Consists of 3 files: `.png`, `.atlas` and `.skel`.
* `.png`: the image of the costume separated by its parts.
* `.atlas`: configures the movements and position of the separated costume parts. Can be opened via notepad.
* `.skel`: spine-exclusive file in [XML format](https://dartsim.github.io/skel_file_format.html). Cannot be opened via notepad nor binary viewer.

# Paths
## Path: `\data\com.danmemo\files\contents\4\files\spine`
The `4\files\spine` folder contains these subfolders:

### `spine\characterSpine`
Contains battle animation files for all controllable characters. The filename structure is the same as `3\files\character`'s.

### `spine\enemySpine`
Contains basic battle animation files from enemies. 

### `spine\realCharacterSpine`
Contains 2D animation files used in `INTERACT` section and the profile. 

![](https://media.discordapp.net/attachments/1106922465533366343/1142045314040205424/image.png?width=854&height=480)


The filename structure is the same as `3\files\character`'s with additional png files associated with the costume(which the filename ended with `2` or `3` for extended costume files).

![](https://cdn.discordapp.com/attachments/1106922465533366343/1142048890661650472/image.png)

Unfortunately, however, these files are not applicable to this tutorial.

## `\data\com.danmemo\files\contents\5\files\spine\enemySpine`
Contains extended battle animation files from enemies.