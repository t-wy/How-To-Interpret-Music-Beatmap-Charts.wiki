<s>**This is not complete. If you can find any match of any other parameters with other properties, welcome to give suggestions.**</s><br>
**This may not be applicable with Wii, PSP, Mobile Apps, etc., so don't rely on this post completely.**<br>
<s>**As this is not complete, there is still not applicable to modify and to repack again.**</s><br>
**This is a complete guide now and can be used for NDS fumens.**
# Contents
-- [Background Information](#background-information)<br>
-- [How to obtain the fumen](#how-to-obtain-the-fumen)<br>
---- [ドロロン one](#ドロロン-one)<br>
---- [Others](#others)<br>
-- [How to obtain the music](#how-to-obtain-the-music)<br>
---- [ドロロン one-](#ドロロン-one-)<br>
---- [Others-](#others-)<br>
-- [How to read the fumen](#how-to-read-the-fumen)<br>
---- [File name](#file-name)<br>
---- [File format](#file-format)<br>
---- [Header](#header)<br>
---- [Bars](#bars)<br>
---- [Notes](#notes)<br>
-- [References](#references)<br>
---- [Ref1: Note id](#ref1-note-id)<br>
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
# How to obtain the music
## ドロロン one-
Just use a simple NDS extraction tool to obtain the files. The music files are stored in "**data\Sound**" (.dsb files)
## Others-
A simple NDS extraction tool can extract the files, but there is a further "DATA.000" files storing all the useful information. So the tool cannot be used to obtain the fumens. To fully extract the data, you can also use 
[this](https://github.com/oct0xor/taiko_no_tatsujin_ds_custom_songs/tree/master/rom_tool).<br>
The music files are stored in "**data.000\siren**" (s14 extension)<br>
As the extension and the folder name suggests, the music is in Siren14 codec. To convert the file to common wav file, you can use [this](https://github.com/oct0xor/taiko_no_tatsujin_ds_custom_songs/tree/master/taiko_music).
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

`<extra>`: For some fumens, there are split fumens (譜面分岐) for a single difficulty. Therefore, there are different `difficulty` code corresponding to these fumens. (However, some fumens with split part still shares the same file, so it is not a good idea to determine whether a fumen has split parts by its filename.)<br>
**The only fumen with extra parameter in NDS is butou8's(百鬼夜行's) Oni fumen**
* ` `: No Split・分岐譜面なし（分岐譜面があるとき、普通譜面を付いた全譜面です）(When there is split fumen, the whole fumen with Futsuu Fumen route is displayed here.) There can also be split fumen in this file without the below files.
* `_e`: Futsuu Fumen・普通譜面
* `_o`: Kurouto Fumen・玄人譜面
* `_k`: Tatsujin Fumen・達人譜面
## File format
The first 16 bytes are headers.<br>
Each set of 140 bytes afterwards describes each bar of the map.<br>
Each set 16 bytes further afterwards describes every note in the map.<br>
Unless specified, the values below are in Little Endian (the most significant figure comes after the less one)<br>
Some basic ideas come from [taiko_no_tatsujin_ds_custom_songs](https://github.com/oct0xor/taiko_no_tatsujin_ds_custom_songs/tree/master/) and [Fumen Viewer](https://sites.google.com/site/kairera0467/index/jiro/dataextract/note) ([Wayback Machine URL](https://web.archive.org/web/20210126013416if_/https://sites.google.com/site/kairera0467/index/jiro/dataextract/note)).<br>
## Header
The Header (16 Bytes) is composed of these things, telling about the numbers involved in this sheet.<br>
`<bar_count><offset><size><split>`<br>
`<bar_count>` (4 Bytes): specifying the number of bars.<br>
`<offset>` (4 Bytes): specifying the location where the notes record part start.<br>
`<size>` (4 Bytes): specifying the number of notes in the notes record.<br>
`<split>` (4 Bytes): specifying if split fumen exist.<br>
## Bars
Each bar (140 Bytes) consists of simple details with pointers specifying the location where the notes are.<br>
`<p0><p1><p2>...<p33><p34>` (all 4 bytes)<br>
`<p0>`: the start time of the bar (in ms, single). (The time it appears at the right. The actual time should have 240000/BPM added to it)<br>
`<p1>`: The tempo (in BPM) of the bar in float (single), should keep the same in each bar if the tempo has not been changed. (a bar, no matter what BPM it is, occupy the screen (from the hitting point to the right edge) in 4 beats)<br>
`<p2>`: specifying whether the bar line should be drawn. (if it is not drawn, you can recognize the bar as an extension to the previous bar)<br>
`<p3>`: If that bar is in go-go-time.<br>
`<p4>`: If that bar has any item (usually branch start).<br>
`<p5>~<p10>`: (for split fumen) the condition to go the kurouto/tatsujin fumen in terms of the sum of hit. (a simple note = 20, a renda = 30) (order: (from fuutsu to kurouto, from fuutsu to tatsujin, stay in kurouto, from kurouto to tatsujin, from tatsujin to kurouto, stay in tatsujin))<br>
`<p11>~<p16>`: scroll rate (NDS machine use scroll times bpm as the overall moving speed, while other machine only use the bpm) (the order comes as (1P fuutsu, 1P kurouto, 1P tatsujin, 2P fuutsu, 2P kurouto, 2P tatsujin))<br>
`<p17>~<p34>`: split into 6 tracks as `<t1>~<t6>`, each track contains 3 parts representing in the order same as the above (scroll rate): <br>
`<note_offset><note_count><note_left>`<br>
`<note_offset>`: specifying the location where the notes in this bar start. (As 1 note occupies 16 bytes (see below), the actual position can be calculated as `<offset>(in the header) + 16 * <note_offset>`)<br>
`<note_count>`: specifying the number of notes in the bar.<br>
`<note_left>`: specifying the number of notes left in this track.<br>

## Notes
Following bars, each notes (16 Bytes) has detail about a single note. (All 4-byte integer)<br>
`<id><offset><amount><time>`<br>
`<id>` (4 Bytes): specifying the type of notes (see ref1 below)<br>
`<offset>` (4 Bytes): specifying the actual time of the notes in the bar, should be no more than 48 (4 beats),<br>
the actual time can be calculated as `<the actual starttime of the bar> + 5000 * <offset> / <bpm of the bar>`<br>
`<amount>` (4 Bytes, should use unsigned integer to store): specifying how many times a note has to be hit (for rendas)<br>
`<time>` (4 Bytes): Record the time limit of a slider note (rendas) (in ms)<br>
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