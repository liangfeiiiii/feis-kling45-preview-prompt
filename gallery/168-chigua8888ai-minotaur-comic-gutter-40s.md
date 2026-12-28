# 168｜牛头人一头撞破漫画边框，格子间的留白成了战场 40 秒（@chigua8888ai）

![首帧](../assets/gallery/168-chigua8888ai-minotaur-comic-gutter-40s-firstframe.jpg)

- **原作者**：阿肥AIGC（[@chigua8888ai](https://x.com/chigua8888ai)）
- **原帖与视频直达**：[https://x.com/chigua8888ai/status/2137476378111168762](https://x.com/chigua8888ai/status/2137476378111168762)（2026-12-28 17:10 发布，正文「牛头人一头撞破漫画边框，抄起画着月亮的那一格砸向巨蟹。Kling 4.5 Preview 把格子间的留白变成了战场，连画框都能当武器。完整提示词和做法见评论区。使用网站：Higgsfield」并附推广链接）
- **作者公开提示词的帖子**：自回复 [https://x.com/chigua8888ai/status/2137476860145791285](https://x.com/chigua8888ai/status/2137476860145791285)（17:12 发布，6600 字符，含做法说明、英文原始提示词与中文翻译）
- **热度**：0 赞 / 1 回复（VxTwitter 约 17:50 核查；原帖页面约 22 查看）
- **模型与规格**：作者自述 Higgsfield 选 Kling 4.5 Preview、横向设定图作首帧参考、40 秒、21:9；成片 40.0 秒、2200×940、24fps，带双声道音轨（作者注明作品页标 1080p、2520×1080）
- **核心标签**：`漫画留白战场` · `设定图首帧` · `黑白墨绘` · `18镜连续性剪辑` · `大小人物合力`

> 出处说明：作者在自回复完整公开做法与提示词，下方逐字嵌入全文（以 VxTwitter 原文为准）。原帖带付费合作标注与 Higgsfield 推广链接，已注明。未见具名 IP 参考，牛头人、寄居蟹巨兽与守夜人为原创设定。封面取成片约 5 秒巨钳压制帧裁 4:3，首帧取 0.5 秒原生比例（即作者的横向设定图），均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。与 gallery 152、155、160、163 同作者不同作。

---

## 一、为什么这条值得收（可复用心法）

1. **设定图就是首帧，提示词先声明它不是正片**
   左半边三排角色、右半边漫画页，一张横图同时锁角色和场景。提示词开头写明首帧是参考设定图、不属于正片、展示时静默、硬切入正片后永不再出现。设定图当首帧最怕它被当成开场画面播出来，这段就是解法。
2. **留白当街道，画框当墙和武器**
   黑框分格像墙竖立，格间纯白空隙是巨人交战的街道，两个巨人以黑剪影在白道上打。牛头人撞破边框、扯下画着月亮的一格砸蟹、倒飞撞穿两格留人形洞，漫画的版式本身成了动作设计。
3. **先定方向，再分机位**
   做法说明先讲清：牛头人向右冲、巨蟹向左迎，再把同一个动作分给两个机位，第 5 镜地面仰拍挥钳、第 6 镜侧面跟拍倒飞。EDITING 段把方向锁写进提示词，18 镜硬切、每切从新角度接上一个动作。
4. **严格黑白灰，禁词写在 LOOK 里**
   手绘印度墨、粗笔触、大块纯黑阴影、干刷飞墨、少量灰色淡墨，并明说无彩色、无文字、无对白气泡、无辉光、无闪白帧。风格越极端，越要把不许出现的东西列全。
5. **小人物用道具破局**
   巨人被钳子压住推不动，破局靠小小的守夜人：手电筒照眼柄、希腊语喊一句、绳子绕腿再绕缆桩，最后大小两人同拉一根绳。力量差写到极致，再用工具和杠杆翻盘，叙事比互殴有记忆点。
6. **声音全靠音效，一句对白**
   全片无任何音乐，只留人声、呼吸和音效，手电筒咔哒之前先安静。对白只有守夜人一句希腊语，TALK 段写明只有他说、嘴部跟动、无字幕。
7. **结尾留续集钩子**
   绳子断开、巨蟹重新站起、身后升起黑海水墙，牛头人跨到老人身前压低双角收尾。40 秒打完一场，最后一镜把下一场摆出来。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/chigua8888ai/status/2137476860145791285](https://x.com/chigua8888ai/status/2137476860145791285)

```text
怎么把一页漫画拍成 40 秒的动作戏？

① 在 Higgsfield 的视频生成里选 Kling 4.5 Preview，准备一张横向设定图。左半边分三排，从上到下画牛头人、背着大理石城的寄居蟹和拿手电筒与绳子的守夜人。右半边画月夜港口的漫画页，格子之间留出能容纳两个巨人的白道。
② 把这张图作为首帧参考，粘贴下方原文。作品页标注 1080p、2520×1080（21:9）。下载的成片约 40 秒，实际为 2200×940、24 帧/秒，带双声道音轨。
③ 写打戏时先定方向，牛头人向右冲，巨蟹向左迎。再把同一个动作分给两个机位。比如第 5 镜从地面仰拍巨蟹挥钳，第 6 镜切到侧面跟拍牛头人倒飞。生成后可以对照下面的分镜，检查切镜时动作是否连贯。

完整原始提示词

SOUND. No music of any kind: no score, instruments, drums, singing or drones, first frame to last. Only voices, breathing and sound effects. Stone, roars, splintering wood, creaking rope; silence before the flashlight clicks.

REFERENCE SHEET. The first frame is not part of the film: it is a reference sheet. Left, top row: the bull-headed Minotaur; middle row: the giant hermit crab with a marble city as its shell; bottom row: the old watchman with rope and flashlight. Right: a comic page of the night harbour with wide white gutters. The sheet is silent: no voice is heard until the film has started. Then hard cut to the film; never show the sheet again.

40-second black and white ink comic film, a living comic page: two giants fight in the white gutters between the panels, the Minotaur is pinned down, and a tiny old man with a flashlight and a rope helps him bring Kitos down.

CHARACTERS. MINOTAUR (top row): giant, bull head, two whole horns, long black mane, scars, torn pale kilt; never speaks. KITOS (middle row): crab as tall as he, eyes on stalks, one huge claw, marble city shell. MANOLIS (bottom row): tiny beside them, white moustache, knitted cap, dark coat; a hoarse brave shout. No blood. Nobody else anywhere.

EDITING. 18 shots, hard cuts only, continuity editing: each cut picks up the last move from a new angle. No repeats, fades or black frames. The Minotaur fights left to right, Kitos right to left. Night under a full moon throughout: dark sky.

LOOK. Hand-drawn black India ink on white paper, with the character designs of the sheet: bold brush strokes, large solid black shadows, dry brush, ink splatter, a little grey wash. Black-bordered panels stand like walls; the pure white gutters between them are streets where the giants fight as clear black silhouettes. Strictly black, white and grey. No colour, no text, no captions, no speech balloons, no glow, no flash frames.

SHOTS.

1 (0-2s) Hard cut from the sheet straight into LOW ANGLE, HANDHELD: the Minotaur bursts horns first through a panel border into a wide white gutter, black splinters flying at the camera.

2 (2-4s) WIDE, fast PUSH-IN: in the pure white gutter, two clear black figures far apart; he charges, Kitos scuttles at him, and they slam together in the middle.

3 (4-6s) DUTCH ANGLE MEDIUM: the huge claw swings; he ducks under it and drives his shoulder into the shell.

4 (6-8.5s) HIGH ANGLE WIDE, TRACKING: he rips a whole comic panel off the page with the moon drawn on it and smashes it across Kitos's head. It shatters like a window.

5 (8.5-10.5s) EXTREME LOW ANGLE: Kitos rears up on its back legs and swats him.

6 (10.5-13s) SIDE-ON WIDE, fast TRACKING: he flies backward through one panel, then a second, leaving a hole of his own shape in each.

7 (13-15s) STEEP HIGH ANGLE, CRANE DOWN: he lies on his back in a white gutter; the claw slams down over his chest and pins him.

8 (15-17s) CLOSE: his face, teeth clenched, pushing the claw with both hands; it does not move.

9 (17-19s) FOREGROUND FRAME: at the bottom edge of a panel, tiny Manolis steps over the black border into the white gutter, looks up at the giants, and lifts his flashlight.

10 (19-21s) OVER-THE-SHOULDER past Manolis, fast CRANE UP: a hard white beam shoots up and hits both eyes on stalks; Kitos flinches and the claw springs open.

11 (21-23.5s) MEDIUM on Manolis, HANDHELD: he cups his hand and yells upward. MANOLIS: "Σήκω, θηρίο!"

12 (23.5-26s) TOP-DOWN, TRACKING: Manolis races through the white gutters between the panels, the thick rope unrolling behind him like a black line of ink, winding round Kitos's legs.

13 (26-28s) CLOSE: his old hands whip the rope round an iron bollard drawn in a panel, and pull the knot tight.

14 (28-30s) LOW ANGLE, PUSH-IN: the Minotaur rises to his feet and catches the other end of the rope; one look down at Manolis, a short nod.

15 (30-32.5s) DUTCH ANGLE WIDE: both pull, the giant in front, the tiny man behind him on the same rope, heels sliding; the rope snaps straight.

16 (32.5-35s) EXTREME LOW ANGLE, fast PULL-BACK: Kitos's legs are swept together; it topples and crashes down through a whole row of panels, borders falling like dominoes.

17 (35-37.5s) MEDIUM: Manolis on the pier waves his cap at the giant beside him, laughing; behind them the rope suddenly snaps in two.

18 (37.5-40s) LOW WIDE, fast PUSH-IN: Kitos rises again, huge, eyes fixed on them; behind it a black wall of sea water climbs. The Minotaur steps in front of Manolis, horns down.

TALK. Only the written line, in Greek, by Manolis, mouth moving. Nobody else speaks. No subtitles.

中文翻译

声音。全片从头到尾不用任何音乐，包括配乐、乐器、鼓声、歌声或持续低音。只保留人声、呼吸和音效。石头碰撞、咆哮、木头碎裂、绳索吱嘎作响。手电筒开关咔哒一响之前，先安静下来。

参考设定图。首帧是设定图，不属于正片。左边上排是牛首的米诺陶，中排是背着大理石城当外壳的巨型寄居蟹，下排是带绳子和手电筒的老守夜人。右边是夜港漫画页，格间有宽阔的白色留白。展示设定图时保持静默，正片开始后才能有人声。随后硬切入正片，此后设定图不再出现。

一部 40 秒的黑白墨绘漫画电影，像一页活过来的漫画。两个巨人在分格间的白道上交战，米诺陶被压倒。一位小小的老人用手电筒和绳子帮他扳倒基托斯。

角色。米诺陶（上排）是牛头巨人，双角完好，黑色长鬃，身上有伤疤，穿破旧的浅色短褶裙，全程不说话。基托斯（中排）是和他一样高的寄居蟹，双眼长在眼柄上，有一只巨钳，背着大理石城壳。马诺利斯（下排）在它们身边显得极小，留白胡子，戴针织帽，穿深色外套，喊声沙哑而勇敢。不见血，任何地方都没有其他人。

剪辑。全片 18 镜，只用硬切。采用连续性剪辑，每次切换都从新角度接上前一个动作。没有重复、淡入淡出或黑帧。米诺陶从左往右打，基托斯从右往左打。始终是满月之夜，天空昏暗。

画风。用黑色印度墨在白纸上手绘，角色遵照设定图。粗犷笔触、大块纯黑阴影、干刷、飞墨和少量灰色淡墨。黑框漫画格像墙一样竖立，格间纯白的空隙就是街道。巨人以轮廓清晰的黑色剪影在其中交战。严格限于黑白灰。没有彩色、文字、字幕、对白气泡、辉光或闪白帧。

分镜

1（0–2 秒）从设定图直接硬切到低机位手持镜头。米诺陶双角在前，撞开分格边框，冲进宽阔的白道，黑色碎片飞向镜头。

2（2–4 秒）远景快速推进。两道清晰的黑影在纯白通道上相隔很远。米诺陶冲锋，基托斯横爬迎上，双方在中央猛撞。

3（4–6 秒）倾斜构图的中景。巨钳挥来，米诺陶低头钻过，一肩撞上蟹壳。

4（6–8.5 秒）高角度远景跟拍。他从纸面扯下画着月亮的一整格，抡向基托斯的脑袋。画格像玻璃窗一样碎裂。

5（8.5–10.5 秒）极低角度仰拍。基托斯以后腿直立，一记重击把他拍飞。

6（10.5–13 秒）侧面远景快速跟拍。他向后飞，接连撞穿两个画格，每格都留下一个与他身形相同的洞。

7（13–15 秒）大角度俯拍，摇臂下降。他仰躺在白道里，巨钳猛砸下来，压住他的胸口。

8（15–17 秒）面部特写。他牙关紧咬，双手推钳，巨钳纹丝不动。

9（17–19 秒）前景框式构图。小小的马诺利斯从画格底部跨过黑框，走进白道，抬头看向两个巨人，举起手电筒。

10（19–21 秒）越过马诺利斯肩头，摇臂快速上升。一束刺眼的白光射向上方，照中两根眼柄上的眼睛。基托斯一缩，巨钳弹开。

11（21–23.5 秒）手持中景拍马诺利斯。他拢手朝上大喊：“Σήκω, θηρίο!”（起来，猛兽！）

12（23.5–26 秒）正俯视跟拍。马诺利斯在格间白道上飞奔，粗绳在身后展开，像一道黑色墨线，缠住基托斯的腿。

13（26–28 秒）特写。他用苍老的双手把绳子迅速绕上画格里的铁缆桩，拉紧绳结。

14（28–30 秒）低角度推进。米诺陶站起来，接住绳子的另一端，低头看了马诺利斯一眼，轻轻点头。

15（30–32.5 秒）倾斜构图的远景。巨人在前，小老人在后，两人同时拉同一根绳，脚跟打滑，绳子猛地绷直。

16（32.5–35 秒）极低角度快速拉远。基托斯的腿被绳子拢到一起，失去平衡，倒下时砸穿整排画格。边框像多米诺骨牌一样倒下。

17（35–37.5 秒）中景。码头上，马诺利斯笑着朝身旁的巨人挥帽子。两人身后的绳子突然断成两截。

18（37.5–40 秒）低机位远景快速推进。巨大的基托斯再次起身，双眼盯着他们，身后升起一堵漆黑的海水墙。米诺陶跨到马诺利斯身前，压低双角。

对白。只有马诺利斯用希腊语说出写明的那一句，嘴部跟着发音运动。其他角色都不说话。无字幕。
```
