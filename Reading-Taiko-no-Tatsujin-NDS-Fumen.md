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
The first 16 bytes are headers.<br>
Each set of 140 bytes afterwards describes each bar of the map.<br>
Each set 16 bytes further afterwards describes every note in the map.<br>
Unless specified, the values below are in Little Endian (the most significant figure comes after the less one)<br>
Some basic ideas come from [here](https://github.com/oct0xor/taiko_no_tatsujin_ds_custom_songs/tree/master/).<br>
## Header
The Header (16 Bytes) is composed of these things, telling about the numbers involved in this sheet.<br>
`<bar_count><offset><size><unknown>`<br>
`<bar_count>` (4 Bytes): specifying the number of bars.<br>
`<offset>` (4 Bytes): specifying the location where the notes record part start.<br>
`<size>` (4 Bytes): specifying the number of notes in the notes record.<br>
`<unknown>` (4 Bytes): unknown.<br>
## Bars
Each bar (140 Bytes) consists of simple details with pointers specifying the location where the notes are.<br>
`<time1><bpm><flag1><flag2><4_byte><flag3><20_byte><time3><offset><note_count><flag4><60_byte>`<br>
`<time1>`,`<time2>`,`<time3>` (4 Bytes): may be useful in calculating the time.<br>
`<flag1>`,`<flag2>`,`<flag3>`,`<flag4>` (4 Bytes): may be useful in controlling the effects and split parts.<br>
`<bpm>`  (4 Bytes, the 4th to 7th Byte): The tempo (in BPM) of the bar in float (single), should keep the same in each bar if the tempo has not been changed throughout the song.<br>
`<offset>`  (4 Bytes, the 68th to 71th Byte): specifying the location where the notes in this bar start.<br>
`<note_count>`  (4 Bytes, the 72th to 76th Byte): specifying the number of notes in the bar.<br>
## Notes
Following bars, each notes (16 Bytes) has detail about a single note.
`<id><offset><amount><time>`<br>
`<id>` (4 Bytes): specifying the type of notes (see ref1 below)<br>
`<offset>` (4 Bytes, in big-endian): specifying the actual time of the notes in the bar, where a bar is represented in 30000000_16<br>
`<amount>` (4 Bytes, should use unsigned integer to store): specifying how many times a note has to be hit (for rendas)<br>
`<time>` (4 Bytes): unknown, should be somehow related to the time limit of rendas<br>
# References
## Ref1: Note id:
`1`: Small Red, with Don (ドン) as the text below it.<br>
`2`: Small Red, with Do (ド) as the text below it.<br>
`3`: Small Red, with Ko (コ) as the text below it (usually found in the middle note in triplets).<br>
`4`: Small Blue, with Kat (カッ) as the text below it.<br>
`5`: Small Blue, with Ka (カ) as the text below it.<br>
`6`: Small Yellow (Renda), with Renda~~ (連打〜〜) as the text below it.<br>
`7`: Big Red, with Don (ドン) as the text below it.<br>
`8`: Big Blue, with Kat (カッ) as the text below it.<br>
`9`: Big Yellow (Renda), with Renda~~ (連打〜〜) as the text below it.<br>
`A(10)`: Fuusen (Balloon), with Fuusen (ふうせん) as the text below it.<br>
`B(11)`: Big Red, with Don (ドン) as the text below it.<br>
`C(12)`: Imorenda, with Imorenda (イモ連打) as the text below it.<br>
`D(13)`: Big Blue, with Kat (カッ) as the text below it.<br>
`E(14)`: Currently not found.<br>
`F(15)`: Currently not found.<br>