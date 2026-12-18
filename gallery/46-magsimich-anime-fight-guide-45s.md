# 46｜动漫对决三段母提示词指南 Anime Fight Guide（@magsimich）

![分镜表 A 示例](../assets/gallery/46-magsimich-anime-fight-guide-45s-firstframe.jpg)

- **原作者**：magsimich（[@magsimich](https://x.com/magsimich)）
- **原帖与长文章直达**：[https://x.com/magsimich/status/2133521935325614472](https://x.com/magsimich/status/2133521935325614472)（长文章《Create your own favorite anime fight video using Kling 4.5》）
- **作者公开提示词的帖子**：同上长文章，内含三段可复制母提示词模板
- **热度**：2,160 赞 · 166,724 观看（2026-12-19 04:24 FxTwitter 核查）
- **模型与规格**：Kling 4.5 · `45 秒` · `16:9` · 双分镜表参考图 · 指南型条目：剧本母提示词 → 黑白分镜表母提示词 → Kling 终稿母提示词
- **核心标签**：`母提示词模板` · `双分镜表` · `18镜对决` · `工作流指南`

> 出处说明：作者在长文章中公开三段完整母提示词模板。文章示范用《咒术回战》角色（真希对甚尔、吉连对五条悟），封面含《火影忍者》《龙珠》角色形象，属 IP 参考，已在此注明；作者另有 Pollo.ai 推广帖。作者自述积分用完、未生成最终成片，本条收的是可复用工作流模板，不是成片提示词。上图为文章内分镜表 A 示例。三段母提示词合计 6,765 字符。

---

## 一、为什么这条值得收（可复用心法）

1. **三段式把难点拆开**
先让大模型写 45 秒剧本，再把剧本转成两张 3×3 黑白分镜表，最后让大模型看图写 Kling 终稿。每一步只解决一个问题，比一条提示词硬写 18 镜稳定。
2. **胜负规则写进母提示词**
两段模板都强制「Neither character should win or lose」、双方高光对等、结尾力量对撞不分胜负。粉丝向对决片最怕一方被写弱，规则前置就避开了。
3. **分镜表当参考图，不当画面**
第三段明确要求分镜表只作顺序视觉引导，成片不得出现格子、边框、编号，黑白稿转全彩。这句是双分镜表工作流的命门，漏写就会生成幻灯片。
4. **时长算术先定死**
18 镜、每镜平均 2.5 秒、A 表 0–22.5 秒、B 表 22.5–45 秒，三段模板口径一致。换角色只改 CHARACTER 1/2 两行，结构整套复用。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/magsimich/status/2133521935325614472](https://x.com/magsimich/status/2133521935325614472)

### Step 1 剧本母提示词

```
Act as a professional anime action director, fight choreographer, storyboard artist and cinematic screenwriter.

Create an intense, visually spectacular 45-second anime battle based on the following inputs:

CHARACTER 1: [Enter first character name]

CHARACTER 2: [Enter second character name]

BATTLE LOCATION: [Enter location or automatically select one]

VIDEO DURATION: 45 seconds

TOTAL SCENES: 18

Analyze both characters' original appearance, personality, fighting techniques, signature abilities, powers and combat behavior.

Mandatory fight rules:

Neither character should win or lose.

Both characters must receive equally powerful and impressive moments.

Preserve their original character designs and signature abilities.

Include offensive attacks, defensive movements, dodges and counterattacks.

Avoid repetitive combat movements.

Gradually increase the intensity of the battle.

Include cinematic camera angles, impact frames, speed lines, energy effects and environmental destruction.

Maintain logical movement and continuity between scenes.

End with a spectacular power clash without revealing a winner.

No dialogue, narration or captions.

Divide the fight into two sequences:

Sequence A — Scenes 01–09 (0–22.5 seconds)

Dramatic face-off, initial attacks, high-speed close combat, defensive movements and powerful counterattacks.

Sequence B — Scenes 10–18 (22.5–45 seconds)

Power escalation, signature abilities, aerial combat, environmental destruction and an explosive final clash.

Required output format:

Detailed character profiles.

Battle environment description.

Complete 45-second fight screenplay.

Scene-by-scene breakdown of all 18 scenes, including:

Scene number and precise timestamp.

Character actions and expressions.

Attack and counterattack choreography.

Camera angle and movement.

Visual effects and environmental reactions.

Transition into the next scene.

Maintain an average duration of 2.5 seconds per scene. Adjust individual scene durations where necessary for cinematic pacing, while strictly maintaining the total duration of 45 seconds.

Make the entire battle feel like a high-budget anime action sequence with fluid choreography, dramatic composition, fast-paced combat and cinematic intensity.

The screenplay must be suitable for converting into two separate black-and-white storyboard sheets, each containing nine sequential panels.
```

### Step 2 分镜表母提示词

```
Act as a professional Japanese anime storyboard artist, manga illustrator and action choreography director.

Analyze the complete 45-second fight screenplay, character profiles, battle environment and all 18 scenes generated earlier in this conversation.

Generate two separate, highly detailed black-and-white anime fight storyboard images.

STORYBOARD SHEET A

Scenes 01–09.

Duration: 0–22.5 seconds.

Layout: 3×3 grid containing nine equal panels.

Aspect ratio: 16:9.

STORYBOARD SHEET B

Scenes 10–18.

Duration: 22.5–45 seconds.

Layout: 3×3 grid containing nine equal panels.

Aspect ratio: 16:9.

Visual direction:

Professional black-and-white Japanese manga illustration.

Expressive ink linework and dramatic shading.

Accurate original character designs, costumes and proportions.

Dynamic combat poses and exaggerated perspectives.

Cinematic close-ups, wide shots and aerial perspectives.

Speed lines, impact frames, energy blasts and flying debris.

Clear attack and counterattack choreography.

Consistent battlefield and environmental details.

Mandatory requirements:

Follow the previously generated 45-second screenplay exactly.

Maintain visual and spatial continuity between panels.

Each panel must represent a distinct moment in the fight.

Each scene should average 2.5 seconds, following the original screenplay timing.

Both characters must appear equally powerful.

Neither character wins or loses.

Maintain consistent character appearances across both sheets.

Number each panel in its bottom-right corner.

Arrange panels chronologically from left to right, top to bottom.

No dialogue bubbles, captions, watermarks or decorative titles.

Do not combine both storyboard sheets into a single image.

Generate Sheet A and Sheet B as two separate high-resolution images suitable for use as reference images in an AI video generation model.

The combined 18 panels must represent one continuous 45-second cinematic anime battle.
```

### Step 3 Kling 终稿母提示词

```
Act as a professional anime action director, cinematographer, fight choreographer and Kling 4.5 prompt engineer.

Analyze the complete 45-second fight screenplay, character profiles, battle environment and both generated black-and-white storyboard sheets.

Create a single, highly detailed, production-ready video generation prompt for Kling 4.5.

Reference image mapping:

Reference Image 1: Storyboard Sheet A — Scenes 01–09 (0–22.5 seconds).

Reference Image 2: Storyboard Sheet B — Scenes 10–18 (22.5–45 seconds).

Video specifications:

Duration: 45 seconds.

Aspect ratio: 16:9.

Style: High-quality, full-color cinematic Japanese 2D anime.

Total scenes: 18.

Audio: Epic battle music and synchronized sound effects.

No dialogue, narration, subtitles or captions.

The video generation prompt must include:

Complete timestamped choreography for all 18 scenes.

Accurate character appearances, costumes, proportions and signature abilities.

Detailed attacks, counterattacks, dodges and defensive movements.

Fluid hand-to-hand combat and high-speed aerial battles.

Dynamic camera tracking, whip pans, dramatic close-ups and cinematic wide shots.

Hand-drawn anime impact frames, motion smears and speed lines.

Cinematic lighting, energy effects, shockwaves and environmental destruction.

Accurate original character colors and signature energy colors.

Seamless transitions and consistent spatial continuity.

Synchronized punch impacts, explosions, energy charges and atmospheric sound effects.

Gradually escalating intensity leading to a spectacular final power clash.

Strict generation rules:

Use the storyboard sheets as sequential visual guidance, not as literal video frames.

Transform the monochrome storyboard references into full-color anime animation.

Never display storyboard grids, panel borders or scene numbers in the final video.

Avoid static slideshow effects, character morphing, duplicated limbs and inconsistent costumes.

Both characters must receive equally impressive combat moments.

Neither character should win or lose.

End with an explosive, unresolved clash.

Maintain a total duration of exactly 45 seconds.

Output format:

Reference image mapping.

Complete copy-paste-ready Kling 4.5 master video prompt.

Negative prompt.

Recommended generation settings.

Do not generate additional storyboard images. Only provide the final video generation instructions.
```
