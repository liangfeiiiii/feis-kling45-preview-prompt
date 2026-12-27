# 154｜「我没事」第二集：注意到她剪了头发，世界才停下 42 秒（@crea_dei）

![首帧](../assets/gallery/154-creadei-im-fine-part2-42s-firstframe.jpg)

- **原作者**：Crea Dei（[@crea_dei](https://x.com/crea_dei)）
- **原帖与视频直达**：[https://x.com/crea_dei/status/2137202838120124700](https://x.com/crea_dei/status/2137202838120124700)（2026-12-27 23:03 发布，正文「he saved the world by noticing her haircut / then his mentor remembered what day it was / I'M FINE, part 2 / Made with Kling 4.5 / full prompt + reference images below」）
- **作者公开提示词的帖子**：作者自回复 [https://x.com/crea_dei/status/2137202843371311393](https://x.com/crea_dei/status/2137202843371311393)（含 4 张参考图）
- **热度**：1 赞 / 87 查看（2026-12-27 约 23:23 FxTwitter 核查）
- **模型与规格**：作者自述 Made with Kling 4.5，只写 Kling 4.5 未写 Preview（与画廊 136/143/150/151 同口径注明）；提示词按 45 秒、16:9、多镜头、6 张参考图写，成片 42.0 秒、1696×960。成片带英文与印尼语双语字幕，提示词明确要求无字幕，字幕应为后期压制
- **核心标签**：`6张参考图分工` · `17镜时间码` · `情绪具象化` · `日语对白口型` · `喜剧反转收尾`

> 出处说明：作者在自回复完整公开提示词，下方逐字嵌入（全文 5,394 字符，与接口 display_text_range 校验一致）。无付费合作或推广标注，原创角色与剧情，无已知 IP 参考。封面取成片约 15 秒悬空石板对峙帧裁 4:3，首帧取 0.5 秒原生 16:9（带后期字幕），均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **先写世界规则，再写镜头**
   POWER SYSTEM 一段只有三句：隐藏的委屈会扭曲物理世界，猜错会更糟，说对立刻停。后面 17 镜的每一次风暴放大和冻结都有因果，模型生成时也有统一的物理逻辑可循。喜剧片先把规则写死，笑点才不散。
2. **6 张参考图逐张分工**
   四个角色各一张，第五张定城市与风暴，第六张是开场帧，并明说参考图只是设计指南、画面里不许出现设定表和灰底。最后一句防的是参考图原样入画，这是多参考图最常见的翻车。
3. **台词带表演标注，停顿也写进提示词**
   每句日语台词前都有情绪与音量标注，CAMERA 段还要求沉默反应多停一拍。AUDIO 段把静音点逐个钉在具体台词上：布丁那句全静、剪发那句进钢琴、生日那句钢琴骤停。音画同步靠这种逐点对齐，不靠一句「音效丰富」。
4. **结尾反转用同一规则回收**
   导师得意结婚三十年，转头发现今天就是纪念日，妻子一句「あなた。…別に。」把整套世界规则在最后一镜重演一遍，太空俯瞰收尾。结构上是把开场设定再用一次，不用新设定硬凑高潮。
5. **成片与提示词的出入**
   提示词写 exactly 45 秒、无字幕，成片 42.0 秒且带双语字幕。时长和字幕都要后期处理，照抄提示词时心里有数。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/crea_dei/status/2137202843371311393](https://x.com/crea_dei/status/2137202843371311393)

```text
PROMPT (Kling 4.5 · 45s · multi-shot · 6 reference images)
Refs: [1] REN, [2] MIO, [3] GORO, [4] SACHI, [5] City + storm, [6] Opening frame

Create an exactly 45-second 2D anime romantic comedy played as a disaster action film. MULTI-SHOT, FAST CUTS, NEVER ONE TAKE.

SCENE CONTEXT
A woman said "I'm fine" and the city is being torn apart. Her boyfriend REN climbs the flying wreckage to reach her in the storm, shouting wrong guesses about why she is upset. One guess is a confession she never knew about. He finally looks at her properly, gets it right and saves the world. Then GORO, the veteran husband who coached him, realizes far too late what day it is today.

ACTIVE REFERENCES
The references are design guides only: never show a sheet, a grid, borders or a grey background in the video. Reference 1 is REN. Reference 2 is MIO. Reference 3 is GORO. Reference 4 is SACHI. Reference 5 is the ruined city and storm vortex. Reference 6 is the exact opening frame: the video starts full screen on it from the very first frame.

CHARACTERS
REN: adult man, 29, messy black hair with one cowlick, mustard yellow t-shirt, blue denim apron, grey sweatpants, slippers. Panicked, sincere, fast and clumsy.
MIO: adult woman, 28, sleek black chin-length bob with straight bangs, oversized cream cardigan over a black slip dress, barefoot, small red coffee mug always in her hand. Calm, never raises her voice; the world breaks around her instead.
GORO: adult man, 60, huge, silver hair, thick grey beard, black eyepatch, green floral apron over a tactical vest, sandals, gold wedding ring. Speaks like a war veteran.
SACHI: adult woman, 60, GORO's wife, tiny, silver bun with a red hairpin, round glasses, lavender kimono, white apron. The sweetest smile in the world. Far more powerful than MIO.

POWER SYSTEM
A hidden hurt bends the physical world. A wrong guess makes it worse. The right words stop it instantly.

SHOTS
1 (0-3s) Reference 6, already at full speed: REN sprints through the collapsing corridor, plates slicing past his face. REN: [screaming, voice cracking] 「ゴミ出し！？」 A washing machine smashes down right beside him.
2 (3-5s) Two fast cuts: he leaps off the broken floor into open sky, lands on a floating slab, runs up a spinning fridge.
3 (5-8s) The fridge door swings open: one empty pudding cup. REN stares at it, then shouts up at her. REN: [desperate, sure he has solved it] 「わかった！プリン食べたの、俺！」
4 (8-11s) The wind stops dead. Tight close-up of MIO in the sky, mug halfway to her lips, eyes sliding down to him. MIO: [flat, very quiet, dangerous] 「…あれ、レンだったの。」
5 (11-13s) The storm vortex instantly becomes three times bigger. GORO far below, hands cupped. GORO: [roaring, furious] 「余計なこと言うな！ちゃんと見ろ！」
6 (13-17s) THE CLIMB. Five hyper-fast shots: REN ducks a flying sofa, kicks off a vending machine, swings on a bedsheet, slips, catches a ledge with one hand, throws himself upward.
7 (17-20s) He lands on the last slab, out of breath, face to face with MIO. The wind drops. For the first time he really looks at her: slow close-up of the clean edge of her bob moving at her chin.
8 (20-22s) REN: [breathless, gentle, sincere] 「…髪、切った？」
9 (22-26s) Everything freezes in mid-air: plates, concrete, laundry. One beam of sunlight. MIO blinks, her cheeks turn pink. MIO: [tiny, shy, almost a whisper] 「…気づいた？」
10 (26-29s) REN: [warm, relieved] 「すごく似合ってる。」 She hides behind the mug. MIO: [pouting, soft] 「三週間前だけどね。」
11 (29-31s) Blue sky opens, debris drifts down like petals, neighbors throw their shutters open and cheer.
12 (31-35s) Rooftop. GORO, arms crossed, chin up, wedding ring shining. GORO: [smug, wise, very proud] 「今日で結婚三十年だ。年季が違うんだよ。」
13 (35-37s) His proud smile freezes. Extreme close-up: the pupil shrinks to a dot. GORO: [barely breathing, hollow] 「…今日？」
14 (37-39s) Slow reveal behind him: SACHI, tiny, perfectly still, holding a small anniversary cake with one unlit candle, smiling with closed eyes.
15 (39-41s) Close-up of SACHI. SACHI: [very sweet, very soft, cheerful] 「あなた。…別に。」
16 (41-42s) Total silence. REN and MIO slowly step backward out of frame together.
17 (42-45s) WIDE FROM SPACE: a gigantic storm vortex swallows half of planet Earth. A tiny distant scream. Hard cut on the roar.

CAMERA
Violent handheld and whip-fast tracking for the climb; locked-off still frames for the pudding line, the haircut and SACHI. Hold every silent reaction one beat longer than comfortable.

AUDIO
Dead-serious disaster-film sound for a silly situation: wind, cracking concrete, porcelain, heavy taiko during the climb; total silence at 「…あれ、レンだったの。」; soft piano and birds after 「…気づいた？」; piano cuts dead at 「…今日？」; under SACHI only one faint siren starting again; deep bass roar in space.

LOOK
2D hand-drawn anime feature film: clean ink lines, cel shading with hard shadow edges, painted backgrounds, warm morning sun against teal shadows, light film grain. Sakuga action: strong poses, smear frames, hand-drawn debris and smoke, impact frames as a black-and-white blink only. No colored flash screens. Full 16:9 frame.

QUALITY AND CONTINUITY
Multi-shot with fast hard cuts, never one take. Faces, hair, clothes and the red mug stay identical in every shot. Everyone is an adult. No on-screen text, no subtitles, no logos, no watermark. Natural spoken Japanese, lips synced, only the named speaker's mouth moves, comedic pauses respected, nobody talks over anyone.
```
