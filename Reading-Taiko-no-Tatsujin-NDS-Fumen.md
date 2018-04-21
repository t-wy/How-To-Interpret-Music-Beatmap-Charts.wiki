**This is not complete. If you can find any match of any other parameters with other properties, welcome to give suggestions.**<br>
**This may not be applicable with Wii, PSP, Mobile Apps, etc., so don't rely on this post completely.**
**As this is not complete, there is still not applicable to modify and to repack again.**
# Contents
-- [Background Information](#background-information)<br>
-- [How to obtain the fumen](#how-to-obtain-the-fumen)<br>
---- [ドロロン one](#ドロロン-one)<br>
---- [Others](#others)<br>
-- [How to read the fumen](#how-to-read-the-fumen)<br>
---- [File name](#file-name)<br>
---- [File format](#file-format)<br>
---- [Headers](#headers)<br>
# Background Information
There is a total of 4 Available NDS ROMs till now (21/4/2018), and they are listed below:
* 太鼓の達人DS タッチでドコドン！ (Taiko no Tatsujin DS - Touch de Dokodon!) (ID=1235)
* 太鼓の達人DS タッチでドコドン！(v01) (Taiko no Tatsujin DS - Touch de Dokodon! (v01)) (ID=1413) (A fixed version of the ROM above)
* めっちゃ！太鼓の達人DS 7つの島の大冒険 (Meccha! Taiko no Tatsujin DS - 7 Tsu no Shima no Daibouken) (ID=2250)
* 太鼓の達人 DS ドロロン！ヨーカイ大決戦！！ (Taiko no Tatsujin DS - Dororon! Yokai Daikessen!!) (ID=5049)
# How to obtain the fumen
## ドロロン one
Just use a simple NDS extraction tool to obtain the files. The fumens are stored in "**data\sheet\sht**" (.bin files)
## Others
A simple NDS extraction tool can extract the files, but there is a further "DATA.000" files storing all the useful information. So the tool cannot be used to obtain the fumens. To fully extract the data, you can use 
[this](https://github.com/oct0xor/taiko_no_tatsujin_ds_custom_songs/tree/master/rom_tool).<br>
The fumens are stored in "**data.000\fumen**" (sht files (without extension))
# How to read the fumen
They are binary files, storing the information of the timings of each note.
## File name
The file name is composed of some parts.<br>
`<code><player><difficulty><extra>`<br>
`<code>`: the code of the specific set of fumen and is the same for all versions of Taiko no Tatsujin on every platform.<br>
`<player>`: usually `1p`, which is the player number. When there are different fumen for different player, it may be shown as `2p`.<br>
`<difficulty>`: the difficulty of a specific fumen.<br>
* `_e`: Easy = Kantan(かんたん・簡単)
* `_n`: Normal = Futsuu(ふつう・普通)
* `_h`: Hard = Muzukashi(むずかしい・難しい)
* `_m`: Master = Oni(おに・鬼)
`<extra>`: For some fumens, there are split fumens (譜面分岐) for a single difficulty. Therefore, there are different `difficulty` code corresponding to these fumens.<br>
**The only fumen with extra parameter in NDS is butou8's(百鬼夜行's) Oni fumen**
* ``: No Split・分岐譜面なし（分岐譜面があるとき、普通譜面を付いた全譜面です）(When there is split fumen, the whole fumen with Futsuu Fumen route is displayed here.)
* `_e`: Futsuu Fumen・普通譜面
* `_o`: Kurouto Fumen・玄人譜面
* `_k`: Tatsujin Fumen・達人譜面
## File format
The first 16 bytes are headers.
Each set of 140 bytes afterwards describes each bar of the map.
Each set 16 bytes further afterwards describes every note in the map.
## Headers