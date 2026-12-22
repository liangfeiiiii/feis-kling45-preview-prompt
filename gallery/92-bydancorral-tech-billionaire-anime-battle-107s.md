# 92｜科技大佬接力动漫对战，三段拼成 107 秒（@bydancorral）

![首帧](../assets/gallery/92-bydancorral-tech-billionaire-anime-battle-107s-firstframe.jpg)

- **原作者**：Dan Corral（[@bydancorral](https://x.com/bydancorral)）
- **原帖与视频直达**：[https://x.com/bydancorral/status/2135152047393747265](https://x.com/bydancorral/status/2135152047393747265)
- **作者公开提示词的帖子**：[Block 1](https://x.com/bydancorral/status/2135155368527376601) · [Block 2](https://x.com/bydancorral/status/2135155648237027534) · [Block 3](https://x.com/bydancorral/status/2135155818399945154)（自回复串 3/4/5 段，工作流说明在 [2135152301245419645](https://x.com/bydancorral/status/2135152301245419645)）
- **热度**：0 赞 / 14 播放（2026-12-22 08:2x FxTwitter 核查，07:14 发布，提示词串 07:28–07:29 补齐）
- **模型与规格**：Kling 4.5 on Higgsfield（作者只写 Kling 4.5、未写 Preview，条目注明）· 成片 107 秒 · `16:9`（1280×720）· 三段分别生成再拼接（30s + 30s + 43s），480p 草稿后升 1080p 成片，角色设定图/能力图/竞技场图作参考
- **核心标签**：`多段拼接长片` · `接力对战结构` · `角色设定图参考` · `无缝承接镜头` · `日语罗马音对白`

> 出处说明：作者在自回复串公开三段完整提示词，下方逐字嵌入，未删改（提示词经 FxTwitter 接口原文核对）。真人参考：Sam Altman、Mark Zuckerberg、Jeff Bezos、Elon Musk 四位科技企业家形象动漫化，金门大桥场景，含 Amazon / Prime / Starlink / Blue Origin / SpaceX 等品牌元素与少年漫风格参考（作者自述 MAPPA /《咒术回战》、Ufotable 质感），已注明。原帖无付费合作标注，正文 @Kling_ai、@higgsfield_ai 并公开工作流，带平台展示性质。三段提示词都明令零字幕，但成片带日英双语字幕（见封面帧），与提示词要求对不齐，字幕应为后期添加，已注明。封面取成片约 40 秒帧裁 4:3，首帧取约 1 秒原生比例，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **长片拆成接力赛，每段只换一个挑战者**
107 秒不硬塞进一次生成，拆成三段：Sam 对 Zuck、Zuck 对 Bezos、Bezos 对 Elon。胜者留场、败者退场，观众不用记剧情，段与段之间靠胜负自然衔接。想做一分钟以上的对战片，这是最省事的结构。
2. **段首写 Seamless pickup，拼接点不跳戏**
Block 2 开头直接复述 Block 1 结尾的画面（断电的大桥、满月前的剪影），Block 3 开头复述 Block 2 结尾的 X 形激光。下一段第一镜就是上一段最后一镜的延续，剪在一起看不出接缝。
3. **参考图分工写在提示词帖头**
每段先列 Model 和 Refs：角色设定图、能力图、竞技场图各占一个 image 槽位，正文再用占位符逐个点名。换角色只换设定图和能力图，竞技场图三段共用，场景不会漂。
4. **真人锁脸加一句反少年漫**
"Preserve exact adult likeness — do NOT turn them into spiky-haired anime teens"。名人动漫化最容易被模型拉成尖发少年，年龄和长相一起锁，气场颜色再一人一色（翠绿、钴蓝、琥珀橙、白金），远景也能分清谁是谁。
5. **对白用罗马音加英文括注，梗全是公司梗**
台词先写日语罗马音供口型和发音，后面括注英文原意。收购、奖金、云服务宕机、Prime 次日达、火箭回收，每句都是人物本人的公开梗，粉丝看得懂，模型也知道语气。
6. **竞技场写满全长，动作才有纵深**
三段反复强调 use the FULL LENGTH of the bridge span, towers, and suspension cables。缆索、塔架、桥面全是跑酷面，镜头沿桥纵深追，画面不会挤在一小块空地里对打。
7. **结尾留静默定格，不抢最后一句**
Block 3 要求台词之间留 0.5–1.0 秒静默/音效间隙，最后一镜 Hold 1.8s silent heroic final shot。长对战的收尾靠停顿和定格，不靠再加一个大招。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[Block 1](https://x.com/bydancorral/status/2135155368527376601) · [Block 2](https://x.com/bydancorral/status/2135155648237027534) · [Block 3](https://x.com/bydancorral/status/2135155818399945154)

### Block 1（0:00–0:30，Sam Altman vs. Mark Zuckerberg）

```text
3/ Block 1 prompt (0:00–0:30 — Sam Altman vs. Mark Zuckerberg)

Model: Kling 4.5 on Higgsfield (480p draft → 1080p final)
Refs: Sam sheet (image_1), Sam powers (image_2), Zuck sheet (image_3), Zuck powers (image_4), Golden Gate arena (image_5)

Prompt:
CLEAN FULL-BLEED ANIME CINEMA FRAME — STRICTLY ZERO SUBTITLES, ZERO CAPTIONS, ZERO ON-SCREEN TEXT.
Modern sakuga shonen anime, MAPPA / Jujutsu Kaisen style, crisp cel-shading, bold black ink outlines, high-contrast lighting, dynamic impact frames, speed lines, 16:9 widescreen, multi-shot hard cuts. No narrator or off-screen voices; every line is delivered on camera in Japanese with clear lip sync. 30 seconds.

Characters & arena: Preserve exact adult likeness from <<<image_1>>> (Sam, emerald aura) and <<<image_3>>> (Zuck, cobalt-blue aura) — do NOT turn them into spiky-haired anime teens. Powers from <<<image_2>>> and <<<image_4>>>. Arena: Golden Gate Bridge at night from <<<image_5>>>, empty roadway, red-orange Art Deco towers, bay fog, full moon. Use the FULL LENGTH of the bridge span, towers, and suspension cables for high-speed parkour.

Shot 1 (0–4s): Opens directly on a frontal close-up of Sam on the empty moonlit Golden Gate Bridge roadway. Calm, confident: "Boku no chiimu wa, baishuu dekinakatta yo." (You couldn't buy my team.)

Shot 2 (4–8s): Hard cut to frontal close-up of Zuck, smug: "Demo, hyaku-oku-en no boonasu wa dashita." (Still handed out $100M bonuses.) He punches his fists together — cobalt holographic MMA gauntlets flare and blast a blue shockwave down the highway.

Shot 3 (8–11s): Longitudinal tracking shot along the bridge span: Sam leaps onto the red-orange suspension cable and vaults onto a tower crossbeam; emerald neural ring and chained monoliths orbit him; he fires a colossal emerald energy sphere down the span: "Kore ga, boku no saishin moderu da!" (This is my latest model!)

Shot 4 (11–15s): Aerial tracking shot as Zuck sprints straight up the sloping suspension cable with blue sparks, spectral blades slicing the green sphere into shards; he launches into a mid-air spinning kick with a black-and-white impact frame: "Boku no Myuuzu wa, kimi no moderu o koeta." (My Muse beat your model.)

Shot 5 (15–19s): Sam is blasted hundreds of feet back along the span, skidding down the asphalt as his neural ring short-circuits; close-up, nervous: "I, ima wa... suroodaun-chuu nan da..." (R-right now... we're just slowing down...)

Shot 6 (19–23s): Zuck dives off a red tower girder as the blue octagonal cage spans the highway, catching Sam mid-air for a high-altitude MMA power slam into the asphalt, cracking a deep crater. Cold whisper: "Iiwake da." (Excuses.)

Shot 7 (23–26s): Zuck stands over the crater looking down the long empty span; Sam unconscious in broken asphalt. No dialogue.

Shot 8 (26–30s): Every bridge streetlight and the San Francisco skyline across the bay flicker and die in a wave of orange sparks, plunging the bridge into darkness; a silhouette floats in front of the full moon atop the main tower. Cut to black.
```

### Block 2（0:31–1:01，Mark Zuckerberg vs. Jeff Bezos）

```text
4/ Block 2 prompt (0:31–1:01 — Mark Zuckerberg vs. Jeff Bezos)

Model: Kling 4.5 on Higgsfield (480p draft → 1080p final)
Refs: Zuck sheet (image_1), Zuck powers (image_2), Bezos sheet (image_3), Bezos powers (image_4), Golden Gate arena (image_5)

Prompt:
CLEAN FULL-BLEED ANIME CINEMA FRAME — STRICTLY ZERO SUBTITLES, ZERO CAPTIONS, ZERO ON-SCREEN TEXT.
Modern sakuga shonen anime, MAPPA / Jujutsu Kaisen style, crisp cel-shading, bold black ink outlines, high-contrast lighting, dynamic impact frames, speed lines, 16:9 widescreen, multi-shot hard cuts. No narrator; every line is delivered on camera in Japanese with clear lip sync. 30 seconds.

Characters & arena: Preserve exact adult likeness from <<<image_1>>> (Zuck, cobalt-blue aura) and <<<image_3>>> (Bezos, gleaming bald head, short grey beard, muscular build, black coat with orange trim, amber-orange aura). Powers from <<<image_2>>> and <<<image_4>>> (colossal Amazon cardboard boxes with glowing orange smile-arrows, Prime quadcopter drone swarm, blackout lightning). Arena: Golden Gate Bridge at night from <<<image_5>>>, using the FULL LENGTH of the span, towers, and suspension cables.

Shot 1 (0–4s): Seamless pickup from Block 1: dark, blacked-out Golden Gate Bridge, silhouette floating in front of the full moon above the main tower. It plunges downward in crackling amber-orange lightning, slamming onto the roadway ahead of Zuck. Push into a crisp frontal close-up of Jeff Bezos, wide grin: "Tsugi wa, ore da." (I'm next.)

Shot 2 (4–8s): Longitudinal standoff down the dark highway; Zuck sprints backward igniting his cobalt gauntlets: "Sukunakutomo, boku no yuuzaa wa netto ga ochitenai!" (At least my users stay online!) Bezos raises one hand; amber blackout lightning arcs between the towers, making Zuck's blue aura stutter like a lost connection. Bezos, laughing: "Sore, nikai mo otoshita no wa ore no kuraudo da." (My cloud knocked yours offline twice.)

Shot 3 (8–12s): First wave of black-and-orange drones carrying cardboard boxes sweeps down the bridge corridor; dynamic tracking shot as Zuck sprints down the highway, vaults onto the giant suspension cable, and dashes upward smashing drones with cobalt punches and slicing more mid-air with spectral blades.

Shot 4 (12–18s): Bezos leaps onto a high steel crossbeam of the red-orange tower, grinning and raising both arms; colossal brown cardboard boxes with glowing orange smile-arrows rise around the towers and crash down like flaming meteors along the entire length of the bridge span while a huge drone swarm weaves through the cables: "Puraimu haisou, yokujitsu haitatsu da!" (Prime delivery — next-day arrival!)

Shot 5 (18–23s): Zuck leaps off the suspension cable and blocks mid-air inside his blue octagonal cage; the colossal cardboard boxes shatter the cage like glass; rapid white impact frames slam Zuck through steel crossbeams onto the highway, skidding him defeated against a red guardrail among smoking boxes.

Shot 6 (23–26s): Bezos drops from the tower onto a fallen colossal cardboard box in the wrecked highway amid smoke and orange sparks, looking down the devastated span at Zuck defeated; Bezos laughs.

Shot 7 (26–30s): Bezos stands smugly atop the wrecked span under dark clouds. Suddenly the bay fog parts and hundreds of blinding cyan-white Starlink orbital laser beams descend from space along the bridge corridor and burn a glowing X onto the asphalt around him. Bezos's smile fades.
```

### Block 3（1:01–1:45，Jeff Bezos vs. Elon Musk + Rocket Clash）

```text
5/ Block 3 prompt (1:01–1:45 — Jeff Bezos vs. Elon Musk + Rocket Clash)

Model: Kling 4.5 on Higgsfield (43s, 480p draft → 1080p final)
Refs: Bezos sheet (image_1), Bezos powers (image_2), Elon sheet (image_3), Elon powers (image_4), Golden Gate arena (image_5), Rockets sheet (image_6)

Prompt:
CLEAN FULL-BLEED ANIME CINEMA FRAME — STRICTLY ZERO SUBTITLES, ZERO CAPTIONS, ZERO ON-SCREEN TEXT (except painted BLUE ORIGIN and SPACEX hull markings on the rockets from <<<image_6>>>).
High-budget dark shonen anime, MAPPA / Ufotable quality, crisp cel-shading, bold black ink outlines, dynamic sakuga impact frames, 16:9 widescreen, multi-shot hard cuts. 43 seconds. Unhurried pacing: leave a 0.5–1.0s beat of silence/SFX between spoken lines; every line finishes cleanly before cutting.

Characters, rockets & arena: Preserve exact adult likeness from <<<image_1>>> (Bezos, amber-orange aura) and <<<image_3>>> (Elon, long black high-collared coat, white-gold aura with dark lightning). Powers from <<<image_2>>> and <<<image_4>>>. Rockets from <<<image_6>>>: Bezos's white-and-blue New Glenn with vertical blue "BLUE ORIGIN" lettering vs. Elon's gleaming stainless-steel Starship with vertical black "SPACEX" lettering — full-size towering orbital rockets. Arena: Golden Gate Bridge at night from <<<image_5>>>.

Shot 1 (0–5s): Seamless pickup from Block 2: cyan-white X-shaped orbital laser burst explodes around Bezos on the bridge center line. Smoke parts as Elon calmly descends between the red-orange towers and lands facing Bezos. Crisp frontal close-up of Elon's calm smirk. No dialogue.

Shot 2 (5–12s): Frontal close-up of Bezos — a flicker of tension, subtle sweat drop, then defiant grin: "Ore wa jibun no kane o, nihyaku-hachijuu-oku doru sosoita!" (I poured $28 billion of my own money into this!) Half-second beat. Whip-pan to Elon giving a slow sarcastic clap: "Buraboo. Demo, kimi no roketto wa hasshadai de bakuhatsu shita ne." (Bravo. Shame your rocket blew up on the launchpad.)

Shot 3 (12–17s): Bezos leaps onto the suspension cable and throws both arms skyward: "Amazon zengun, shutsugeki da! Puraimu Sutoomu!" (Full Amazon fleet, deploy! Prime Storm!) Colossal cardboard boxes erupt along the bridge while a huge swarm of Prime drones rockets down the corridor.

Shot 4 (17–25s): Elon sprints vertically up the main Golden Gate tower and leaps above the peak into the moonlit sky: "Sutaarinku, ichiman-issen-ki, tenkai!" (Starlink — 11,000 satellites, deploy!) Brief silent beat as a vast silver-and-cyan Starlink constellation snaps into orbit around the full moon. Elon, cold: "Kidou-jou kara, zenbu otosu." (Take them all down from orbit.) Hundreds of white-gold orbital lasers rake the bridge, slicing drones and exploding giant boxes.

Shot 5 (25–34s): Bezos summons the towering BLUE ORIGIN New Glenn from one end of the bay; Elon summons the gleaming stainless-steel SPACEX Starship from the opposite end — both hull markings legible at launch. Both billionaires ride standing atop their rockets, charging head-on at supersonic speed above the twin towers: "Kuraeeee!" (Take this!) Massive mid-air collision with a black-and-white impact frame and colossal shockwave.

Shot 6 (34–38s): The fractured BLUE ORIGIN New Glenn plunges in flames into the bay. Bezos is blasted backward and crashes completely flat out, sprawled and knocked out inside a smoking crater on the shattered asphalt, orange sparks dying completely (total KO, strictly no kneeling).

Shot 7 (38–43s): Behind Elon, the intact SPACEX Starship descends on blue-white retrorockets and lands upright on the bridge roadway. Elon turns to camera with a slight smirk: "Boku no roketto wa, chanto chakuriku suru n da." (My rockets actually land.) Hold 1.8s silent heroic final shot of Elon in front of the upright Starship and Golden Gate tower.
```
