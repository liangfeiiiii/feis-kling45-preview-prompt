# 73｜The Lost Wind Chime 分镜板到成片 15 秒（@HeyAbhishek）

![首帧](../assets/gallery/73-heyabhishek-lost-wind-chime-15s-firstframe.jpg)

- **原作者**：Abhishek（[@HeyAbhishek](https://x.com/HeyAbhishek)）
- **原帖与视频直达**：[https://x.com/HeyAbhishek/status/2134624136303722518](https://x.com/HeyAbhishek/status/2134624136303722518)
- **作者公开提示词的帖子**：[Step 1 分镜板](https://x.com/HeyAbhishek/status/2134624156025286661) · [首帧图](https://x.com/HeyAbhishek/status/2134624172794118455) · [Step 2 Kling 视频](https://x.com/HeyAbhishek/status/2134624236287492391)
- **热度**：4 赞 · 692 播放（2026-12-20 X 页面核查）
- **模型与规格**：Gemini Nano Banana 3 出分镜板与首帧 + Kling 4.5 Preview Keyframes 首帧图生视频 · 成片 15 秒 · `16:9`
- **核心标签**：`分镜板工作流` · `角色设定板` · `八镜时间码` · `焦段标注` · `3D动画`

> 出处说明：作者以教程串公开三段完整提示词，下方逐字嵌入，未删改。风格参考：Pixar/Ghibli-inspired 3D 动画，角色与故事为作者原创。与 gallery 38 同作者不同作。无付费合作标注。

---

## 一、为什么这条值得收（可复用心法）

1. **一张图定全部资产**
9:16 开发板上半角色三视图加表情、下半 8 格分镜，材质色卡一并给出。一致性在生图阶段锁死，视频阶段只管动。
2. **分镜格自带拍摄参数**
每格标注镜号、焦段、时长、运镜。分镜板不是气氛图，是可直接转写成视频提示词的施工图。
3. **首帧单独再生成一次**
不裁分镜格当首帧，而是让模型按分镜板重绘 FRAME 1 全幅 16:9。分辨率和构图完整，图生视频漂移更少。
4. **视频提示词逐格对位**
8 段各 2 秒、末段 1 秒，焦段 24/85/100/50/85/50/35/24mm 与分镜板一一对应。生图和视频共用同一套镜头语言。
5. **一致性靠清单复述**
视频提示词开头把女孩、猫、风铃、门廊、向日葵逐项点名并写死 no redesign。首帧已有的东西再说一遍，模型才不自由发挥。
6. **故事小到一件事**
风铃被吹落、猫接住、挂回去、日落听铃。15 秒只讲一个动作链，情绪靠结尾拉远，不靠台词。

---

## 二、完整原版提示词（可直接参考/复用结构）

Step 1 分镜板提示词（Gemini Nano Banana 3，[原帖](https://x.com/HeyAbhishek/status/2134624156025286661)）：

```text
Create a single vertical 9:16 professional 3D animation development board for an original emotional animated short film titled "The Lost Wind Chime".

The board must contain two clearly separated sections.

SECTION A — CHARACTER DESIGN (top half):
Design one consistent original main character: a cute 6-year-old East Asian girl with a round soft face, large warm brown eyes, rosy cheeks, short dark-brown hair in a messy side ponytail, a small yellow sunflower hair clip, wearing a pale-yellow cotton summer dress, white socks, brown leather shoes, and a small brown crossbody satchel.
Show her front view, side view, back view, three-quarter view, and four facial expressions: curious, surprised, laughing with eyes closed, and tender smile.
Also design her companion: a tiny grey-and-white tabby kitten with green eyes, a pink nose, white chest and paws, and a striped tail. Show the kitten sitting, standing, looking up, reaching with one paw, and sleeping curled up.
Include close-up details of the glass wind chime: a transparent round glass bell painted with small blue forget-me-not flowers, a clear glass bead, and a pale-blue paper strip with white floral patterns.
Add small material and color swatches: yellow cotton fabric, worn wood, brown leather, kitten fur, glass, sunflower yellow, sky blue, leaf green, and warm sunset orange.

SECTION B — CINEMATIC STORYBOARD (bottom half):
Create exactly 8 numbered cinematic storyboard panels in a clean 4-column by 2-row grid. Each panel is a 16:9 film frame with a small caption underneath showing panel number, lens, duration, and camera movement.
The story: on a bright summer morning, the girl stands on the wooden porch of an old Japanese countryside house and notices a blue glass wind chime hanging from the roof. A tiny kitten watches from the sunflowers. A gust of wind knocks the chime loose; it falls slowly through golden light. The kitten leaps and catches the paper strip. The girl kneels, takes the chime gently, and hangs it back up. At sunset, girl and kitten sit together on the porch listening to it ring.
Panel 1: extreme wide shot, girl small on the porch, wind chime above her, sunflowers and green mountains, 24mm, push in.
Panel 2: close-up of the kitten hidden among sunflowers looking up, 85mm, tilt up.
Panel 3: macro close-up of the blue glass wind chime sparkling in sunlight, 100mm, slow drift.
Panel 4: medium shot, wind gust, chime falling in slow motion, girl reaching out, kitten leaping, 50mm, tilt down.
Panel 5: close-up, kitten catching the pale-blue paper strip between its paws, girl's amazed face behind, 85mm, tracking.
Panel 6: medium shot, girl kneeling and carefully rehanging the chime while the kitten watches, 50mm, push in.
Panel 7: warm close two-shot, girl holding the kitten, both smiling as the chime rings, 35mm, hold.
Panel 8: wide sunset silhouette of girl and kitten on the porch, orange sky, wind chime glowing, 24mm, pull back.

Style: high-end Pixar/Ghibli-inspired 3D animation, soft cinematic lighting, detailed textures, warm summer color palette, clean professional layout, cream paper background, elegant serif title text "The Lost Wind Chime" at the top. No watermark, no extra characters, keep the girl, kitten, dress, satchel, hair clip, and wind chime design identical in every panel.
```

首帧图提示词（同一 Gemini 对话续写，[原帖](https://x.com/HeyAbhishek/status/2134624172794118455)）：

```text
Using the storyboard you just created, recreate FRAME 1 as a standalone cinematic 16:9 image.

Preserve the exact character designs, facial features, clothing, kitten markings, wind chime design, house, porch, sunflowers, hydrangeas, mountains, and warm summer lighting from the storyboard.

The little girl in the pale-yellow dress stands on the wooden porch in profile, looking up in wonder at the blue glass wind chime hanging from the roof. Her brown satchel hangs at her side, sunflower hair clip visible, hair gently moving in the breeze. The tiny grey-and-white kitten sits on a stone among tall sunflowers at lower right, looking up at the same wind chime. Blue hydrangeas blur in the left foreground. Behind them: green mountains, a small village, blue sky with large white cumulus clouds, bright morning sunlight, soft shadows, nostalgic Japanese countryside summer atmosphere.

High-end 3D animated film still, Pixar/Ghibli-inspired, ultra-detailed, cinematic composition, shallow depth of field, no text, no watermark, no extra characters.
```

Step 2 Kling 视频提示词（Kling 4.5 Preview Keyframes，首帧图生视频，15 秒 16:9，[原帖](https://x.com/HeyAbhishek/status/2134624236287492391)）：

```text
Create a heartwarming 15-second cinematic 3D animated short film, Pixar/Ghibli-inspired, based exactly on the uploaded first frame. Keep the same little girl in the pale-yellow dress with sunflower hair clip and brown satchel, the same tiny grey-and-white kitten with green eyes, the same blue glass wind chime with forget-me-not flowers, the same wooden porch, sunflowers, hydrangeas, mountains, and warm summer light in every shot. No character redesign, no outfit change, no extra characters, no text, no watermark.

0:00–0:02 — Extreme wide shot, 24mm, slow push in. Bright summer morning. The girl stands on the porch looking up at the wind chime swaying gently. Sunflowers move in the breeze, clouds drift slowly.
0:02–0:04 — Close-up, 85mm, tilt up from sunflowers to the kitten's face. The kitten looks up at the chime, ears twitching, eyes wide with curiosity.
0:04–0:06 — Macro close-up, 100mm, slow drift around the blue glass wind chime. Sunlight sparkles through the glass, the pale-blue paper strip fluttering. A soft gust builds.
0:06–0:08 — Medium shot, 50mm, tilt down following the chime as the wind knocks it loose. It falls in graceful slow motion, spinning, catching golden light. The girl gasps and reaches out; the kitten leaps from the stone.
0:08–0:10 — Close-up tracking shot, 85mm. The kitten catches the paper strip between its front paws mid-air and lands softly among the flowers, chime intact. The girl kneels down in amazement, hands over her mouth.
0:10–0:12 — Medium shot, 50mm, slow push in. The girl gently takes the chime from the kitten, smiles with relief, stands on tiptoe, and hangs it back on the porch roof. The kitten watches proudly.
0:12–0:14 — Warm close two-shot, 35mm, hold. The girl sits on the porch holding the kitten in her arms. Both look up as the chime rings softly, petals and light drifting around them. She laughs with closed eyes.
0:14–0:15 — Wide sunset shot, 24mm, slow pull back. Golden-orange sky, girl and kitten in soft silhouette on the porch, wind chime glowing in the last light. Peaceful, emotional ending.

Smooth natural character animation, consistent faces and proportions, realistic cloth and hair movement, gentle camera motion only, soft cinematic lighting, shallow depth of field, warm nostalgic summer color grading, ultra-detailed 3D render.
```
