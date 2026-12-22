# 100｜热血高校式走廊一镜到底，踹开天台门 45 秒（@Alex_allinai）

![首帧](../assets/gallery/100-alexallinai-crows-zero-corridor-45s-firstframe.jpg)

- **原作者**：Alex Zhang（[@Alex_allinai](https://x.com/Alex_allinai)）
- **原帖与视频直达**：[https://x.com/Alex_allinai/status/2135296033638817924](https://x.com/Alex_allinai/status/2135296033638817924)
- **作者公开提示词的帖子**：[https://x.com/Alex_allinai/status/2135296042723643595](https://x.com/Alex_allinai/status/2135296042723643595)（自回复，附首帧图）
- **热度**：1 赞 / 35 播放（2026-12-22 17:16 FxTwitter 核查，16:47 发布）
- **模型与规格**：Kling 4.5 Preview · 单张走廊首帧图（尾帧留空不传）· 提示词按 45 秒一镜到底，成片 45.0 秒横屏 16:9（848×480，作者自述 480p 草稿带原生声音）
- **核心标签**：`一镜到底` · `首帧全继承` · `漫画冲击帧` · `空间路线规划` · `隐藏剪辑结尾`

> 出处说明：作者在自回复完整公开提示词并附首帧图，下方逐字嵌入，未删改（FxTwitter 接口原文核对，提示词本体 12820 字符）。风格参考为作者自述的《热血高校》（Crows Zero）式日本不良少年电影，在此注明。原帖无付费合作标注，正文末尾有作者自有产品 NeoSpark 的推广句，在此注明。封面取成片约 20 秒走廊飞踢帧裁 4:3，首帧为作者公开的起始帧图原生比例，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **首帧继承写成逐项清单**
   开头不写"参考图片"，而是把首帧里的走廊、光线、墙面、主角服装、两排持棍学生、地面纸屑逐项点名继承，并写死脸、发型、体型、服装全程不变、不得新增角色。单首帧长片防漂移靠的就是这份清单。
2. **一镜到底先规划空间路线，再填打斗**
   路线是走廊→窗外檐口→回走廊→楼梯间→天台门，每段时间码对应一个空间，镜头位置全程锁在主角身侧偏后。45 秒不切镜，靠空间推进代替剪辑推进。
3. **漫画冲击帧只闪 2–3 帧**
   每次重击峰值闪一帧黑白漫画分格（粗墨线、速度线、冲击爆点），立刻切回实拍。特效被写成帧数级的时间规则，而不是"带漫画风格"，实拍质感才保得住。
4. **喜剧 beat 嵌进打斗时间轴**
   11.5–15 秒垃圾桶扣头、15–18.5 秒把人塞进储物柜踹上门，两个笑点各占一个时间段并标注 comic beat 编号。长打斗里节奏靠这种编号化的记忆点撑。
5. **窗外段落主动限时**
   21.5–27 秒明确写"只用 5.5 秒、只过 2–3 扇破窗"，防止模型在檐口横移上拖时长。给容易跑偏的段落写上限，是长提示词控时长的常用手法。
6. **结尾用隐藏剪辑点收束并留续作接口**
   41.5–45 秒踹门后门框暗边扫过镜头、逆光白闪占满画面、音乐骤停，最后一帧定格天台入口剪影并写明大面积白光供下一段直续。这一段同时是本段结尾和下一段的首帧设计。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/Alex_allinai/status/2135296042723643595](https://x.com/Alex_allinai/status/2135296042723643595)

```text
Segment 1, 45s prompt (corridor → stairs → kick the door)
Start frame: Image 1, corridor | End frame: leave empty, do not upload | 45s | 16:9 | native audio on

[Overall setup]
Strictly use the provided image as the video's opening frame, and fully inherit everything in it: the tall, lean, handsome, fierce Japanese delinquent lead's face; messy black bangs and a short ponytail at the back of the head; an open black Japanese stand-collar school uniform; a white tied shirt and white undershirt; a thick silver chain; a silver ring on the right hand; a retro metal cassette player; sponge headphones; the graffiti wooden door on the left; the old large windows on the right and the dark mass of rival delinquents opposite; and the gritty dark teal-green 35mm cinematic film look.
Create a 45-second, 16:9 widescreen, 24fps Crows Zero–style one-take corridor and stairwell fight. No hard cuts at any point. Use top-tier long-take camera movement: sharp tracking inside the corridor → cleverly intercut dry, comic beats → pass out through the window and track close along the outside → come back in through a window into the corridor → charge into the stairwell, kick open the rooftop iron door, and burst into the glare. Blend the stuttering impact of punches and kicks, absurd hot-blooded schoolyard dry humor, and 2D black-and-white graffiti-comic impact effects at the moment of heavy hits. Absolutely no blood, bleeding, or open wounds anywhere. Damage shows only as sweat, dust, and disheveled clothes.

[Core action rhythm, camera shake, and comic effects]
Actions must be sharp, hard, and fierce, with Crows Zero–style exaggerated striking power: after a heavy punch or flying kick lands, the enemy is blasted off the ground by terrifying force, flips two or three times in the air, and is sent flying. Strictly use this punchy speed-ramp rhythm: rapid combo → a 0.15-second hit-stop at the moment of heavy contact and a sudden 0.4-second slowdown → the next instant snaps back to extreme speed and blasts them away. At the instant every heavy punch or flying kick lands hard, the camera must produce a strong, satisfying impact shake and high-frequency micro-vibration (Heavy Impact Camera Shake), amplifying the force of each blow! At key heavy-hit bursts, the image suddenly flashes 1 to 3 frames of high-impact anime effects: high-contrast black-and-white 2D graffiti-comic impact frames, rough hand-drawn radial speed lines, white and fluorescent-yellow street-graffiti explosion shockwaves, and shattered glass flying, then instantly returns to the realistic 35mm film look. Cold teal-green fluorescent tubes overhead in the corridor clearly light the characters. Keep the whole clip sharp and live-action in texture, never blurred or melted.

[45-second one-take] 0–4.5s | Opening from the first frame: press play on the cassette, break the silence in the narrow corridor
Start exactly from the first frame. The narrow, rundown graffiti corridor is dead silent, and the ceiling lights flicker slightly. The lead's right thumb clicks the cassette into the slot of the metal player at his chest and firmly presses PLAY! An extremely driving, wild, rebellious Japanese punk-rock electric guitar and explosive drums suddenly kick in! The lead curls a fierce cold smirk, stylishly pulls the retro headphones from around his neck, and casually tosses them, together with the player, onto the old wooden desk by the window on the right (from here on he fights empty-handed and no longer carries the player or headphones). More than twenty tattooed students in delinquent uniforms ahead in the narrow corridor falter and step back slightly. Half a second later, the bleached-blond, full-sleeve-tattooed delinquent at the front right roars and charges first, swinging a wooden stick! The lead's eyes turn cold; he drops his stance and accelerates straight down the corridor to meet him!

4.5–15s | Close-quarters burst down the narrow corridor + comic beat 1 (trash can over the head)
The camera stays inside the narrow corridor, about 2.5 meters wide, and pushes forward in a low, close handheld follow along the corridor's depth (never widen the corridor):
4.5–8.5s: The lead snaps his head aside to dodge the bleached-blond tattooed man's horizontal stick swing, twists his waist, and lands a thunderous right straight punch square on his chin! At the impact the camera shakes violently, the image triggers a hit-stop slowdown and bursts 2 frames of high-contrast black-and-white graffiti-comic speed-line effects, then snaps to extreme speed — the tattooed man flips backward twice in midair and crashes into three companions behind him!
8.5–11.5s: Two stick-wielding delinquents pinch him from the front using the narrow passage. The lead uses the tight space, stomps his left foot hard against the graffiti wooden door on the left to launch himself, and delivers an extremely stylish midair spinning kick off the side wall, kicking both of them away into the right window frame and the desks and chairs. The camera jolts hard with the hit, and waste paper flies everywhere!
11.5–15s (comic beat 1 · plastic trash can over the head): A burly delinquent with a big pompadour charges up swinging a wooden stick. Just as he reaches the lead, the lead looks contemptuous and doesn't even bother to punch. He casually and stylishly grabs a medium old plastic trash can from the corner of the narrow corridor and, with a clang, drops it precisely over the guy's head, completely blocking his sight! Wearing the trash can, that delinquent swings wildly in panic, spins in place twice in the narrow corridor, slams his own head hard into a nearby graffiti wall pillar, and slides down unconscious. The comic contrast is maxed out!

15–21.5s | Comic beat 2 (stuff him in a metal locker and kick it shut) + window-breaking heavy hit
15–18.5s (comic beat 2 · metal locker lockdown): The lead ignores this and keeps striding down the narrow corridor. Another arrogant delinquent charges over swinging a stick and shouting. Just as he reaches him, the lead turns sideways, cleanly grabs the back of his collar, and sends him forward, stuffing him bodily into an open, battered metal locker along the left wall of the narrow corridor, then kicks backward — clang! — slamming the metal locker door shut and sealing him inside! The locker shakes violently twice with a muffled bang. The lead calmly shakes out his hand and keeps accelerating forward!
18.5–21.5s: Three strong enforcers ahead raise sticks and block the narrow corridor. The lead steps on an old desk on the floor and leaps up, delivering a wide, savage midair heavy side kick square into the lead bruiser's chest! At the moment of impact the camera shakes violently, slows another 0.4 seconds, adds a black-and-white graffiti-comic shockwave, then instantly snaps to extreme speed — the bruiser is blasted sideways by terrifying force, smashes through the large glass window on the right, and flies out of the building!

21.5–27s | Very short close lateral track outside the windows (only 5.5 seconds, passing only 2 to 3 broken windows)
Without hesitation, the camera follows the flying shattered glass and slides smoothly out through the broken window into the air outside! Note: the camera must stay extremely close to the outside of the windows at a near-medium distance (never pull back to show the whole exterior wall; keep the image sharp cinematic film, never blurred or melted), and track quickly from left to right, briefly passing only 2 to 3 broken, open large windows:
Through the 1st broken window, clearly see the bruiser who was just kicked away tumbling through a rain of shattered glass as he falls out of the building. The lens then races past a short stretch of graffiti window pillar and quickly passes the 2nd to 3rd bright open windows — clearly seeing the lead inside the corridor drive a heavy, powerful punch, and the whole window instantly bursts into a stunning 2D black-and-white graffiti-comic lightning explosion frame, with the camera shaking violently, as glass shards and waste paper spray out of the window like a blizzard!

27–34.5s | Quickly slip back inside the narrow corridor: high-energy low-angle close cleanup
After passing the 3rd window, the camera wastes no time. It pushes forward extremely smoothly through the broken open window back into the narrow corridor and returns to the sharpest low, close, depth-wise handheld follow! The last five stick-wielding delinquents at the end of the corridor swarm forward with red eyes. The lead shows arrogant fighting spirit, and the rhythm suddenly enters the extreme fast → hit-stop slow → explosive fast: a slow-motion close-up of him coldly tilting his head to dodge an iron bar that grazes his face, then bursting into acceleration — a vicious shoulder throw slams one man down, he uses the momentum to drive both knees in midair into the two in front, then a sweeping whip kick sends the last blocker tumbling into the stairwell at the end of the corridor! Every heavy hit comes with a strong camera impact shake and a flash of black-and-white comic speed lines. Maximum impact!

34.5–41.5s | Charge into the graffiti narrow stairwell and fight all the way to the top
The camera stays close to the lead's back and side as it charges into the narrow concrete switchback stairwell, walls covered in graffiti and dust flying, and chases upward at high speed! Four guard students swing wooden sticks and charge down from above. The lead braces one hand hard on the metal handrail and leaps up, delivering an extremely stylish midair flying kick square into the leader's chest (camera shake), kicking him, stick and all, tumbling down the steps and knocking over the three behind him! The lead takes the last few steps to the top floor two or three at a time. In front of him is a thick, mottled, rusty rooftop iron door covered in graffiti.

41.5–45s | Hidden-cut ending: door kick shakes the frame → music stops → backlit white flash and standoff
Without stopping, the lead runs up and jumps, driving a thunderous flying kick hard into the rusty rooftop iron door — a deafening clang, with the camera shaking violently, and the iron door bursts inward and swings open! The camera stays close to the lead's back and rushes toward the doorway. At the instant he crosses the threshold, the dark left edge of the iron door frame sweeps quickly across the lens, then the glaring overcast-white high-altitude backlight of the outdoor rooftop suddenly flares and fills most of the frame (natural overexposure flash to white, forming a seamless hidden cut)! Then the exposure pulls down within 0.5 seconds and returns to normal, clear exposure: the lead steps forward and stops firmly on the wide, rundown rooftop under low, gloomy blue-gray clouds, the wind lifting the hem of his open black uniform. The camera slowly settles into a medium shot behind him on the right — around him are concrete parapets covered in black graffiti and rusty diamond chain-link fencing. About ten-plus meters ahead, in the center of the rooftop, stands the school's top boss: tall and powerfully built, buzz cut, an open long black coat, both arms covered in imposing tattoos, coldly watching the lead. The image ends clear and steady in the howling wind and the grim standoff.

[Picture and sound rules]
Keep one consistent gritty dark teal-green 35mm film look, natural realistic lighting, and hard hand-to-hand force throughout (only at heavy-hit moments do 1 to 3 frames of high-contrast black-and-white graffiti-comic effects burst out, with obvious camera impact shake). No blood or bleeding of any kind. Sound design: 0 to 2.5s is the corridor's dead-silent low noise and a faint fluorescent-tube hum; at 2.5s, the instant the cassette clicks in and the play button is pressed, a driving, tightly paced retro Japanese punk-rock electric guitar and fast drum kit explode, running through the corridor and stairwell fight, with crisp heavy thuds of punches and kicks, the hollow clang of the trash can over the head, the huge metal bang of the locker door being kicked shut, shattering glass, and a bass-drop blast on heavy-hit stops. Key turn: at 41.5s, the instant the lead's flying kick smashes open the rusty rooftop iron door and a deafening metal clang and chain rattle erupt, the entire corridor punk-rock track cuts off abruptly and stops completely! From 42 to 45s, while the lens rushes through the dark door frame and the backlight onto the rooftop and faces the distant black-coated boss, there is absolutely no background music or instruments at all — only the pure, open howl of high cold wind, the snapping flap of the open uniform hem in the gale, the echo of the iron door's aftershock, and the lead's restrained, heavy breathing. No dialogue, no subtitles, no watermark.
```
