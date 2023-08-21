# File
`.png` format.

# Path 
## `\data\com.danmemo\files\contents\3\files\character`
The ```3\files\character``` folder contains these subfolders:

### `character\draw`
These images are usually shown on the daily login bonus board, with 11 files in total.

#### Filename Scheme
![](https://media.discordapp.net/attachments/1106922465533366343/1142416331799531540/image.png)

* red: no meaning
* blue: character number(see [appendix](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Card-Portraits#appendix) at the bottom)

### `character\lottery`
Consists of images for all drawable adventurers and assistants. Note that some of the card files may locate in `1\files\character\lottery` or `2\files\character\lottery`.

#### Filename Scheme
![](https://media.discordapp.net/attachments/1106922465533366343/1142393929514364928/image.png)
* gray: says it's a image set for drawable cards (**gac**ha)
* red: no meaning
* orange: adventurer or assistant
    * `1` = adventurer
    * `2` = assistant
* green: character number
* blue: which card of the character

For a single drawable card, it may contain 9, 10 or 11 files:

![](https://media.discordapp.net/attachments/1106922465533366343/1142398499221151777/image.png)

* `all_rectangle`: the full view of the card
* `bustup_s`
* `hex`: the image with hexagon mask. used for bonds to limit break a card at 6★ rank
* `lottery`
* `lottery_upcut`: shows the card partially when you draw and don't skip the progress
* `status_l`
* `thumbnail_gacha`
* `thumbnail_rectangle`: the image shows when you put the character into a unit without an assistant
* `thumbnail_square`
* `thumbnail_square2`
* `white`

### `character\portrait`
Consists of folders for all characters.

#### Filename Scheme
![](https://media.discordapp.net/attachments/1106922465533366343/1142407354676166758/image.png)

* gray: says it's a image set for character when **tal**king to each other
* red: no meaning
* blue: character number

These folders include 4 image files and a correspond `.plist` file for configuring the properties of the images.

![](https://cdn.discordapp.com/attachments/1106922465533366343/1142425076021608578/image.png)

* `loginbonus`: the image used on daily login screen(as far as I know, only Liliruca has this login bonus image)
* `shadow`: the silhouette of the texture(some of the characters don't have this)
* `texture`: the full view of the character. Shows when  talking to each other on the street and feeding CP items. It's also used on `INTERACT` section and the official japanese walkthrough website (`https://danmemo.boom-app.wiki/entry/characters-xxx`)
* `thumbnail_square`

If you want to see portraits with different outfits, check [`novel_portrait`](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Card-Portraits/#2filescharacternovel_portrait) 

### `character\special_attack_label`
These images are shown when you use special attacks in a battle.

#### Filename Scheme
![](https://media.discordapp.net/attachments/1106922465533366343/1142408698443083796/image.png)

* red: no meaning
* blue: character number
* green: which card of the character

## Miscellaneous
### `2\files\character\novel_portrait`
Consists of folders for all characters with a variety of outfits. These image files are used when watching a story.

#### Filename Scheme
![](https://media.discordapp.net/attachments/1106922465533366343/1142814351049379982/image.png)
* red: character (three English letters with lower case, which the structure is the same as [the voice file](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Voice-Files))
* blue: outfit (inconsistent and trivial)

It consists of several image files and a a correspond `.plist` file for configuring the properties of the images.

![](https://media.discordapp.net/attachments/1106922465533366343/1142816015969964085/image.png)

* `character_outfit.body`: the full view of the portrait (only displays at half-length and most of them don't have facial details)
* `character_outfit.!body`: all available expressions for this portrait focusing on the face only

If you want to use a specific portrait with individual expressions, it's better to cover the images manually.

# ⚠️Note
* Some of `.png` files may be contained as `RIFF` format(you can find it through the preview in PowerISO or read it via notepad). If you want to modify the image with RIFF header, convert it to a real .png file to get rid of the gray background if using PhotoShop CS6. (ignore this if using GIMP)<br>
![](https://media.discordapp.net/attachments/1106922465533366343/1142822656341704714/image.png)

# Appendix
## Character Number Table
| Hundreds<br> and<br> Tens |  0   |  1   |  2   |  3   |  4   |  5   |  6   |  7   |  8   |  9   |
|-------------------------:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| 00                        | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413417077014558/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413417546797247/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413418096230430/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413418800877608/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413419350327337/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413419820093551/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413420226957322/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413420797362176/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413421405540392/thumbnail_square.png) |
| 01                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142413421879513141/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456783017885696/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456783953207306/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456784448127017/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456784947265679/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456785417019542/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456785924522034/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456786419466330/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456786939551965/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456787350585414/thumbnail_square.png) |
| 02                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142456787736477696/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457470564962304/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457471013748837/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457471374475344/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457471739367516/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457472146210867/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457472540491806/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457472930549841/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457473329004695/thumbnail_square.png) |
| 03                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142457473689731092/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473154451746866/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473154825044008/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473155177369631/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473155714232350/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473156163031160/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473156620202054/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473157194829966/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473157601669181/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473157987549304/thumbnail_square.png) |
| 04                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142473158398595284/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474227929317546/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474228386512906/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474228826914826/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474229435093112/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474229984526426/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474233872662588/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474234216587335/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474234686341220/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474235114176613/thumbnail_square.png) |
| 05                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142474235550367815/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482353751609445/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482354309435452/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482354749853797/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482355114741891/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482355630653530/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482356129763328/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482356561788968/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482356926697552/thumbnail_square.png) |
| 06                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482357299986544/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482783583875253/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482784376586341/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482785328693258/thumbnail_square.png) | ❌ | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482785848799232/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142482786691842199/thumbnail_square.png) | ❌ | ❌ |
| 07                        | ❌ | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483203790217307/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483204209643581/thumbnail_square.png) | ❌ | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483204654243850/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483205098844220/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483205514072134/thumbnail_square.png) |
| 08                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483205866397747/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483754254860350/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483754695274607/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483755118891090/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483755529941083/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483755907416135/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483756360413283/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483756733694023/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483757358649364/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483757991985152/thumbnail_square.png) |
| 09                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142483758436585653/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669496306368582/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669496784539709/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669497250095174/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669497665323028/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669498126716928/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669498495803453/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669498940412035/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669499351433226/thumbnail_square.png) |
| 10                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142669499833798816/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670141943984168/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670142308880445/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670142686371851/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670143089029161/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670143504257064/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670143969828864/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670144343126116/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670144695439450/thumbnail_square.png) |
| 11                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670145030987927/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670853474099201/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670854338134016/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670854828855426/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670855227318373/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670855747420180/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670856082952192/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670856498192384/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670856909242419/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670857374797864/thumbnail_square.png) |
| 12                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670857764872202/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672820053233755/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672820434899046/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672820837568584/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672821282148352/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672821743538237/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672822678851726/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672823274450954/thumbnail_square.png) |
| 13                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672824088154193/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673477334220971/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673477665562814/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673478026268754/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673478366019684/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673478735110234/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673479083233352/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673479494287370/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673479825629204/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673480169558057/thumbnail_square.png) |
| 14                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673480526086217/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673930675564615/thumbnail_square.png) | ❌ | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673931145314355/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673931552174100/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673932021923890/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673932462338078/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673932957253762/thumbnail_square.png) |
| 50                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675040039604315/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675040480002058/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675041000112270/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675041469857792/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675041834778674/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675042182893679/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675042497478737/thumbnail_square.png) |
| 51                        | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675667461349396/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675667847221318/thumbnail_square.png) | ❌ | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675668291825664/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675668681891911/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675669080346725/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675669466230794/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675669839519826/thumbnail_square.png) |
| 52                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675670221197353/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677179122069525/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677179554091078/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677179977699338/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677180338417735/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677180690747402/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677181026275349/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677181596717067/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677181990973462/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677182372663316/thumbnail_square.png) |
| 53                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677182750134403/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677926677073980/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677927130042378/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677927557877780/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677927943733270/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677928317046884/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677928757432411/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677929164275722/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677929550155906/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677929956999269/thumbnail_square.png) |
| 54                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677930305146990/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142678363895496784/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142678364260405360/thumbnail_square.png) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |