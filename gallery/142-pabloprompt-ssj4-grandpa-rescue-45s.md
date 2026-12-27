# 142｜超四悟空救爷爷：4×4 分镜图一镜演完 45 秒（@pabloprompt）

![首帧](../assets/gallery/142-pabloprompt-ssj4-grandpa-rescue-45s-firstframe.jpg)

- **原作者**：Pablo Prompt（[@pabloprompt](https://x.com/pabloprompt)）
- **原帖与视频直达**：[https://x.com/pabloprompt/status/2136826287255691384](https://x.com/pabloprompt/status/2136826287255691384)（作品视频帖，2026-12-26 22:07 发布，西语标题大意「超四悟空把爷爷从他自己手里救下」）
- **作者公开提示词的帖子**：[https://x.com/pabloprompt/status/2137008731388874814](https://x.com/pabloprompt/status/2137008731388874814)（2026-12-27 10:12 发布，引用作品帖，正文即完整提示词，附 4×4 分镜图）
- **热度**：作品帖 4,196 赞 / 171,951 查看（2026-12-27 约 10:18 FxTwitter 核查）；提示词帖 2 赞 / 100 查看
- **模型与规格**：作者自述两步工作流——先用 GPT Image 2.6 做分镜图，再用 Kling 4.5 Preview 动画化 · 起始图为 4×4 共 16 格分镜板 · 成片 44.1 秒、1920×1074，提示词自述 45 秒、7 段时间码
- **核心标签**：`4x4分镜板起始图` · `90年代少年漫画赛璐璐` · `日语对白口型` · `救赎反转` · `作画sakuga`

> 出处说明：作者在引用帖正文完整公开提示词，下方逐字嵌入，未删改（FxTwitter 接口原文，全文 2,271 字符含两步工作流说明）。原帖无付费合作或推广标注；作者主页自述为 Magnific、Kling、CapCut、Dreamina、Hailuo 等平台的 CPP（合作创作者），背景已注明。本条为《龙珠》IP 参考作品：超四悟空、爷爷孙悟饭、巨猿、幼年悟空均为原作角色与设定，条目按 IP 参考收录。提示词写明 No text, subtitles or split screens，成片却带西语/英语双语字幕，应为作者后期压制，与提示词无关。封面取成片约 25 秒满月腾空帧裁 4:3，首帧为作者公开的 4×4 分镜板原生比例，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **分镜板当起始图，先解决「网格别留下来」**
   开头三句全在处理起始图的副作用：0.0 秒立刻切到第一格全屏、网格完全消失且永不回来、16 格按左到右逐行顺序演。分镜板喂图最常见的翻车就是模型把格子当画面的一部分，这条把消网格写成最高优先级，值得照抄这个句式。
2. **16 格画面只配 7 段时间码，不逐格报时**
   分镜负责构图和动作顺序，提示词只按情绪段落切 0–6、6–12、12–19、19–30、30–35、35–40、40–45 秒。画面信息交给图，文字只管节奏和表演，避免图与文互相打架。
3. **风格锁写的是年代工艺，不是形容词**
   Authentic 1990s Japanese shonen anime 后面跟的是手绘赛璐璐、墨线、棱角人体、硬边明暗、绘画背景、老胶片颗粒，全是可执行的工艺词；再加 Preserve exact reference designs throughout 锁角色造型。
4. **对白直接写日语原文并点名口型**
   四句台词全部给日语原句，结尾补 Japanese lip synchronization。情绪转折全靠台词推进：爷爷呼喊、悟空安慰、道歉、爷爷反问原谅，不用旁白。
5. **打斗段只写动作链和作画术语**
   19–30 秒一段塞了推开巨足、躲拳、沿手臂奔跑、翻过头顶、拽尾巴，术语用 extreme foreshortening、smear frames、monochrome impact frames 这类作画黑话，最后一句 Fluid coherent choreography 收束，防动作糊成一团。
6. **结尾把音乐写成情绪开关**
   Epic orchestral 转 delicate melancholic piano and strings，与 35 秒后哭戏同步。45 秒里前 30 秒是奇观、后 15 秒是亲情，音乐指令就是分界线。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/pabloprompt/status/2137008731388874814](https://x.com/pabloprompt/status/2137008731388874814)

```text
1️⃣ Creas el storyboard con GPT Image 2.6
2️⃣ Animas con Kling 4.5 Preview

Prompt:

45 seconds. The starting image is a chronological 4x4 storyboard. Immediately at 0.0s cut to the first scene in full screen. The grid disappears completely and never returns. Follow all sixteen panels chronologically, left to right, row by row. Fully animate every action.  Authentic 1990s Japanese shonen anime. Traditional hand-drawn cel animation, expressive ink outlines, angular anatomy, hard cel shading, painted backgrounds, vintage film grain. Preserve exact reference designs throughout.  0-6s: Moonlit mountain forest. A colossal brown ape destroys trees. The elderly man desperately shouts in Japanese: “悟空！やめるんじゃ！わしじゃ！じいちゃんじゃぞ！” The ape suddenly stops and slowly turns its head, glowing red eyes narrowing.  6-12s: The ape roars and charges towards him, shaking the earth. The old man falls backwards. A gigantic foot rises above him. Extreme close-up as he closes his eyes. Sudden silence.  12-19s: Explosive shockwave. The red-furred adult warrior appears instantly, stopping the gigantic foot with one raised hand. Ground fractures, dust erupts. Heroic low-angle reveal. His hair blows violently. He looks back, smiles gently: “もう大丈夫だ、じいちゃん。今度は間に合ったぞ。”  19-30s: Explosive top-tier sakuga. The warrior pushes the foot away, dodges a devastating punch, sprints along the ape's forearm, evades its other hand and flips over its head. He grabs its enormous brown tail and pulls sharply. Extreme foreshortening, smear frames, dynamic tracking, monochrome impact frames, flying debris. Fluid coherent choreography.  30-35s: Brilliant white flash. The ape transforms into a sleeping little black-haired boy. The warrior catches him midair and lands gently on his knees. Dust settles.  35-40s: The elderly man approaches. Close-up of the warrior cradling the child, tears flowing down his cheeks. His voice breaks: “ごめんよ、じいちゃん…何もかも…”  40-45s: The old man gently cups his cheek, smiling warmly: “どうして謝るんじゃ、悟空？わしを助けてくれたじゃないか。” The warrior closes his eyes, crying silently against his hand.  Japanese lip synchronization. Epic original orchestral score transitioning into delicate melancholic piano and strings. Powerful cinematic sound effects. No text, subtitles or split screens.
```
