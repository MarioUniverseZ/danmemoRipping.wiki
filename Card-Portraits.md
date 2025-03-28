# File
`.png` format.

# Path 
## `\data\com.danmemo\files\contents\3\files\character`
The ```3\files\character``` folder contains these subfolders:

### `character\draw`
These images are usually shown on the daily login bonus board, with 11 files in total.

#### Filename Scheme
![image](https://github.com/user-attachments/assets/fc81ddb8-2e88-49e9-880a-db3fb88cc5ec)
* red: no meaning
* blue: character number(see [appendix](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Card-Portraits#appendix) at the bottom)

### `character\lottery`
Consists of images for all drawable adventurers and assistants. Note that some of the card files may locate in `1\files\character\lottery` or `2\files\character\lottery`.

#### Filename Scheme
![image](https://github.com/user-attachments/assets/d4096163-3425-44c9-ab68-d6ec0bfa4569)
* gray: says it's a image set for drawable cards (**gac**ha)
* red: no meaning
* orange: adventurer or assistant
    * `1` = adventurer
    * `2` = assistant
* green: character number
* blue: which card of the character

For a single drawable card, it may contain 9, 10 or 11 files:

![image](https://github.com/user-attachments/assets/948969c7-7029-4e4b-9a91-fb895ade1b73)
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
![image](https://github.com/user-attachments/assets/0ea308da-d742-4da1-90eb-af91bc2c1348)
* gray: says it's a image set for character when **tal**king to each other
* red: no meaning
* blue: character number

These folders include 4 image files and a correspond `.plist` file for configuring the properties of the images.

![image](https://github.com/user-attachments/assets/a138534c-fe41-4940-8dce-95f9b0aa0342)
* `loginbonus`: the image used on daily login screen(as far as I know, only Liliruca has this login bonus image)
* `shadow`: the silhouette of the texture(some of the characters don't have this)
* `texture`: the full view of the character. Shows when  talking to each other on the street and feeding CP items. It's also used on `INTERACT` section and the official japanese walkthrough website (`https://danmemo.boom-app.wiki/entry/characters-xxx`)
* `thumbnail_square`

If you want to see portraits with different outfits, check [`novel_portrait`](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Card-Portraits/#2filescharacternovel_portrait) 

### `character\special_attack_label`
These images are shown when you use special attacks in a battle.

#### Filename Scheme
![image](https://github.com/user-attachments/assets/b276ccb4-1ebc-4969-abf2-310ddd3ad0a3)
* red: no meaning
* blue: character number
* green: which card of the character

## Miscellaneous
### `2\files\character\novel_portrait`
Consists of folders for all characters with a variety of outfits. These image files are used when watching a story.

#### Filename Scheme
![image](https://github.com/user-attachments/assets/0c23efa9-1aa8-47c6-8892-89d0191b7d71)
* red: character (three English letters with lower case, which the structure is the same as [the voice file](https://github.com/MarioUniverseZ/danmemoRipping/wiki/Voice-Files))
* blue: outfit (inconsistent and trivial)

It consists of several image files and a a correspond `.plist` file for configuring the properties of the images.

![image](https://github.com/user-attachments/assets/658e2c7c-7d86-4e1f-9e7e-b371ee3a5dee)
* `<character>_<outfit>.body`: the full view of the portrait (only displays at half-length and most of them don't have facial details)
* `<character>_<outfit>.<other>`: all available expressions for this portrait focusing on the face only

If you want to use a specific portrait with individual expressions, it's better to cover the images manually.

# ⚠️Note
* Some of `.png` files may be contained as `RIFF` format(you can find it through the preview in PowerISO or read it via notepad). If you want to modify the image with RIFF header, convert it to a real .png file to get rid of the gray background if using PhotoShop CS6. (ignore this if using GIMP)<br>
![image](https://github.com/user-attachments/assets/20c58af0-f5e1-4c3d-93b1-429c560b00c4)

# Appendix
## Character Number Table
| Hundreds<br> and<br> Tens |  0   |  1   |  2   |  3   |  4   |  5   |  6   |  7   |  8   |  9   |
|-------------------------:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| 00                        | ❌ | ![image](https://github.com/user-attachments/assets/6faa6449-4876-4fea-b4b6-37fe22b59898) | ![image](https://github.com/user-attachments/assets/543007d6-b2ff-48d0-848c-daf962ae8fe4) | ![image](https://github.com/user-attachments/assets/e327e157-3130-4fbf-ba04-bc71e3d4317e) | ![image](https://github.com/user-attachments/assets/8d88a1b0-3043-4e56-b14d-628063b8d526) | ![image](https://github.com/user-attachments/assets/bc9182ff-914b-4084-af43-5449b1fa4d42) | ![image](https://github.com/user-attachments/assets/d343144a-06a5-4cbe-ba99-dd09e4644212) | ![image](https://github.com/user-attachments/assets/e0b8d707-5df3-4331-bc80-3e9dba9860c9) | ![image](https://github.com/user-attachments/assets/74ead2a5-4e14-4845-8364-116464187df0) | ![image](https://github.com/user-attachments/assets/e2dc09f2-71bf-42d2-89c6-980c6e81647a) |
| 01                        | ![image](https://github.com/user-attachments/assets/1045aab3-a64a-4273-ab78-daca08a8a937) | ![image](https://github.com/user-attachments/assets/8351b357-6091-46fa-966f-0eed3e2b4081) | ![image](https://github.com/user-attachments/assets/7596a262-8c5d-474f-ba56-68e4c3fefb88) | ![image](https://github.com/user-attachments/assets/eff4f1ae-f5b5-417f-a47c-d7380d8e6d0b) | ![image](https://github.com/user-attachments/assets/5239d093-3116-4f90-a76a-ce55d843a7a1) | ![image](https://github.com/user-attachments/assets/9ee46958-cb91-4112-aa1b-083f53232277) | ![image](https://github.com/user-attachments/assets/66f8885d-7c2a-4cb8-8e15-116ea1099f6e) | ![image](https://github.com/user-attachments/assets/bf961a26-427e-4a22-96f0-4735d8f084d1) | ![image](https://github.com/user-attachments/assets/b62d68ed-bc15-40d9-9e47-c36980827b62) | ![image](https://github.com/user-attachments/assets/f2b0a65c-2a64-405c-8fd7-99957d4c3c7d) |
| 02                        | ![image](https://github.com/user-attachments/assets/5d3ec201-2be7-4edb-a6cf-00533501f35c) | ![image](https://github.com/user-attachments/assets/8b096020-5696-4157-b423-88180462a816) | ![image](https://github.com/user-attachments/assets/80e5f1af-0b95-481c-87e5-bdc044ca4454) | ❌ | ![image](https://github.com/user-attachments/assets/41a8988e-3d77-4336-928e-2d3c975a0e42) | ![image](https://github.com/user-attachments/assets/0e4b69b6-a600-401c-b870-6099b5940b8d) | ![image](https://github.com/user-attachments/assets/f87bc50c-54cb-45fa-9f27-176b48b181fb) | ![image](https://github.com/user-attachments/assets/ed155664-444b-41be-8bf3-82e5484d52fc) | ![image](https://github.com/user-attachments/assets/a1711aad-012b-4084-865e-0630ddcd8ec5) | ![image](https://github.com/user-attachments/assets/1834ce1e-e0d4-4e84-9a86-3fe19e6308f5) |
| 03                        | ![image](https://github.com/user-attachments/assets/61db121a-35ef-4354-bb5b-d196ec90cd53) | ![image](https://github.com/user-attachments/assets/86454ddb-0921-4f4a-a4d8-83dfb9eb2118) | ![image](https://github.com/user-attachments/assets/48ece64c-06fe-402a-b529-eab2266ed940) | ![image](https://github.com/user-attachments/assets/4e06d5d6-cb80-4136-8000-054e37013061) | ![image](https://github.com/user-attachments/assets/8c22efa5-aa3d-4978-80b0-8548a5f800ed) | ![image](https://github.com/user-attachments/assets/e65e7a6e-2aed-4006-8333-17552be9292a) | ![image](https://github.com/user-attachments/assets/702251ad-ff21-4429-b9a1-3160063f3bd1) | ![image](https://github.com/user-attachments/assets/a4f2988a-c30f-4820-af71-e3c7fcf23670) | ![image](https://github.com/user-attachments/assets/14976806-c752-47a9-9cec-c0ae3ac008fb) | ![image](https://github.com/user-attachments/assets/31197587-59f8-410f-b4b8-3b9129bc7cc3) |
| 04                        | ![image](https://github.com/user-attachments/assets/511f9def-9f7d-4d1c-9248-8783d51716e2) | ![image](https://github.com/user-attachments/assets/92c7a2b6-69a8-4b51-9b63-3e35f7d8d1f4) | ![image](https://github.com/user-attachments/assets/46e19ffb-7a37-4712-9d03-4f8981a9814d) | ![image](https://github.com/user-attachments/assets/3d4b5846-065e-42cf-8840-89ecfdbf1ad7) | ![image](https://github.com/user-attachments/assets/8250d0fd-1d41-4f1a-b9a9-8dc13c4daed6) | ![image](https://github.com/user-attachments/assets/ed457493-0a70-4117-90c4-389188ca3c6e) | ![image](https://github.com/user-attachments/assets/d031373b-31ea-4a60-995b-b8dfb924cc8d) | ![image](https://github.com/user-attachments/assets/63d24763-1cf6-42aa-9fe5-94879d703282) | ![image](https://github.com/user-attachments/assets/cbfda6d4-9f08-4ea0-ac0a-4d86b238e669) | ![image](https://github.com/user-attachments/assets/8b08cb04-0452-42a7-adc1-b86777df0224) |
| 05                        | ![image](https://github.com/user-attachments/assets/4174e1ef-612a-46bb-8dd6-cf7f80dd994d) | ![image](https://github.com/user-attachments/assets/6f5bf048-7d7a-4e70-b913-f9c605a1d208) | ![image](https://github.com/user-attachments/assets/e7572ab1-2415-4e4d-a7c7-a58aafb0cd02) | ![image](https://github.com/user-attachments/assets/8901bd22-90ba-4ae2-a676-ee0fca4bb941) | ![image](https://github.com/user-attachments/assets/dd4fd1e1-1c6f-4662-a1a1-108e9fc39760) | ❌ | ![image](https://github.com/user-attachments/assets/c90b8870-acc2-4858-8ffc-2f60055e3d24) | ![image](https://github.com/user-attachments/assets/c213339a-a24b-415d-98e1-abc56920a464) | ![image](https://github.com/user-attachments/assets/99abe575-12e2-4dd0-899f-3f83d631ba84) | ![image](https://github.com/user-attachments/assets/78cede7e-85b3-45f8-8cbc-e4f5a96469a1) |
| 06                        | ![image](https://github.com/user-attachments/assets/5e567540-cda9-444f-b5de-399b3c701029) | ![image](https://github.com/user-attachments/assets/4be6bcbc-4476-449f-84d7-f08f37975955) | ![image](https://github.com/user-attachments/assets/95dc1dd9-dfa2-432a-add5-54f454c50fac) | ![image](https://github.com/user-attachments/assets/4df3b7f3-2f71-4eba-b4cf-6bf6c6f86dae) | ❌ | ❌ | ![image](https://github.com/user-attachments/assets/265dd690-21bd-4415-b20d-69ca29484bb1) | ![image](https://github.com/user-attachments/assets/3f5800a9-30be-4393-b4de-b2acd83c6df3) | ❌ | ❌ |
| 07                        | ❌ | ❌ | ![image](https://github.com/user-attachments/assets/601eccde-e481-4fa4-a619-28437d099c90) | ![image](https://github.com/user-attachments/assets/c84206a9-d4db-4c89-85c5-3e75114c63e0) | ❌ | ❌ | ![image](https://github.com/user-attachments/assets/ff059881-b4bd-494d-b0ad-e230793bde47) | ❌ | ![image](https://github.com/user-attachments/assets/24df512d-af74-4c40-8902-c5dab76922ad) | ![image](https://github.com/user-attachments/assets/9e1a7496-856c-46ed-ba98-cac9e8feec9b) |
| 08                        | ![image](https://github.com/user-attachments/assets/fadb9dee-9673-47b1-b79f-54b135180cb4) | ![image](https://github.com/user-attachments/assets/d5e8fe25-9d6e-4fe2-ae86-2ba0995fcc49) | ![image](https://github.com/user-attachments/assets/3a99a52a-4129-4bb7-ad87-3e4cf67db657) | ![image](https://github.com/user-attachments/assets/5d31239b-af8c-4632-8421-d7144dd859c9) | ![image](https://github.com/user-attachments/assets/93b8002a-2123-433b-9ed9-5da6ee1a0153) | ![image](https://github.com/user-attachments/assets/65446c51-4da9-477b-8575-6f6337664a28) | ![image](https://github.com/user-attachments/assets/c66b8456-8d50-484d-978e-db0451ab1025) | ![image](https://github.com/user-attachments/assets/211a39de-b1a3-4e09-b779-8077c3dbac42) | ![image](https://github.com/user-attachments/assets/621b8623-75e3-44f0-8abf-d25c7108937c) | ![image](https://github.com/user-attachments/assets/4cf4d41d-5811-47d1-bd75-0a9e9d65673d) |
| 09                        | ![image](https://github.com/user-attachments/assets/84c6daa1-af1c-43f6-b95a-20ea60305a2b) | ![image](https://github.com/user-attachments/assets/3f00a257-767a-4eec-aea4-383e8d3bdc11) | ![image](https://github.com/user-attachments/assets/f658a009-b02d-4a1c-8591-d2f1c5e063ea) | ![image](https://github.com/user-attachments/assets/484bcb72-450e-40ca-bd5a-7c7ac72cb17e) | ![image](https://github.com/user-attachments/assets/913e896e-2c31-496b-9ce6-7a693cfb3072) | ![image](https://github.com/user-attachments/assets/36a7ad14-fbd1-45d7-9481-dfe401552c83) | ![image](https://github.com/user-attachments/assets/99e8edab-c20b-4078-bd06-9cddc0637128) | ❌ | ![image](https://github.com/user-attachments/assets/61d979de-f707-4a23-ac2f-ee1936f6a362) | ![image](https://github.com/user-attachments/assets/2ef24be4-5d35-421d-b52d-85835f4f6bb6) |
| 10                        | ![image](https://github.com/user-attachments/assets/4405f395-cd96-4152-956a-41a8512f8f60) | ![image](https://github.com/user-attachments/assets/d1ceccdf-9e25-46d4-a8ae-9e4c603aca11) | ![image](https://github.com/user-attachments/assets/0b745769-eb50-4906-bfce-0340e391e89c) | ![image](https://github.com/user-attachments/assets/634456de-e2a8-460d-b106-a65794fb691f) | ![image](https://github.com/user-attachments/assets/7988f283-2dbd-41be-8327-b1575d58ea4e) | ![image](https://github.com/user-attachments/assets/dce90a7b-cf0a-46a4-9577-e79cfea8605e) | ![image](https://github.com/user-attachments/assets/f67ca165-b553-4679-8dc2-f2566028d8ed) | ❌ | ![image](https://github.com/user-attachments/assets/42e4feb6-bdf7-4487-aafb-c82b1d2df4b5) | ![image](https://github.com/user-attachments/assets/bb87f585-6dc6-498d-82c1-4627b0b4ced6) |
| 11                        | ![image](https://github.com/user-attachments/assets/8d9f4de6-4dde-4990-ab8d-ad099fb4ca52) | ![image](https://github.com/user-attachments/assets/b41984ab-d22f-4ab3-8f88-45dbe2c13c61) | ![image](https://github.com/user-attachments/assets/7ec63ba5-6fcb-4450-b4b9-103ee44af09a) | ![image](https://github.com/user-attachments/assets/fe4c934d-81f0-4821-8854-8b2508fc1ecd) | ![image](https://github.com/user-attachments/assets/f4547a99-eb52-4726-b43d-ef63a158bfbc) | ![image](https://github.com/user-attachments/assets/60b2632d-1cae-4898-a31c-58ff71d0d885) | ![image](https://github.com/user-attachments/assets/09a475d7-3fb3-49be-9e64-7fbe78efdc0d) | ![image](https://github.com/user-attachments/assets/b4bc1e9f-44b3-4661-ab3e-cbf67a35edfb) | ![image](https://github.com/user-attachments/assets/d0f02233-7737-43d9-9a1e-e6d11ea5a88d) | ![image](https://github.com/user-attachments/assets/51ea5033-2db5-416d-94bc-0d65d0d73530) |
| 12                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142670857764872202/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672820053233755/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672820434899046/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672820837568584/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672821282148352/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672821743538237/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672822678851726/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672823274450954/thumbnail_square.png) |
| 13                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142672824088154193/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673477334220971/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673477665562814/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673478026268754/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673478366019684/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673478735110234/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673479083233352/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673479494287370/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673479825629204/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673480169558057/thumbnail_square.png) |
| 14                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673480526086217/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673930675564615/thumbnail_square.png) | ❌ | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673931145314355/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673931552174100/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673932021923890/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673932462338078/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142673932957253762/thumbnail_square.png) |
| 50                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675040039604315/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675040480002058/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675041000112270/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675041469857792/thumbnail_square.png) | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675041834778674/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675042182893679/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675042497478737/thumbnail_square.png) |
| 51                        | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675667461349396/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675667847221318/thumbnail_square.png) | ❌ | ❌ | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675668291825664/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675668681891911/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675669080346725/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675669466230794/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675669839519826/thumbnail_square.png) |
| 52                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142675670221197353/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677179122069525/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677179554091078/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677179977699338/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677180338417735/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677180690747402/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677181026275349/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677181596717067/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677181990973462/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677182372663316/thumbnail_square.png) |
| 53                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677182750134403/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677926677073980/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677927130042378/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677927557877780/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677927943733270/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677928317046884/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677928757432411/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677929164275722/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677929550155906/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677929956999269/thumbnail_square.png) |
| 54                        | ![](https://media.discordapp.net/attachments/1106922465533366343/1142677930305146990/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142678363895496784/thumbnail_square.png) | ![](https://media.discordapp.net/attachments/1106922465533366343/1142678364260405360/thumbnail_square.png) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |