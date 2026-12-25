# 121｜同一提示词双模型对照：雨夜市集老匠人摇雪景球 12 秒（@MasonMosen）

![首帧](../assets/gallery/121-masonmosen-snow-globe-model-test-12s-firstframe.jpg)

- **原作者**：MasonMosen（[@MasonMosen](https://x.com/MasonMosen)）
- **原帖与视频直达**：[https://x.com/MasonMosen/status/2136280125016789501](https://x.com/MasonMosen/status/2136280125016789501)
- **作者公开提示词的帖子**：[https://x.com/MasonMosen/status/2136280589573689803](https://x.com/MasonMosen/status/2136280589573689803)（自回复）
- **热度**：原帖 0 赞 / 17 查看，提示词回复 0 赞 / 6 查看（2026-12-25 约 10:26 FxTwitter 核查，原帖 2026-12-25 09:57 发布）
- **模型与规格**：Kling 4.5 Preview 与 Seedance 2.6 同一提示词对照，成片 24.1 秒 854×480，前 12 秒为 Kling 段（画面左上角有作者加的 Kling 4.5 Preview 标注）；提示词单段 788 字符、无时间码
- **核心标签**：`模型对照` · `单段提示词` · `一镜推近` · `未写明的细节`

> 出处说明：作者在自回复完整公开提示词，下方逐字嵌入，未删改（FxTwitter 接口原文核对，不含 "Prompt below" 引言）。这是双模型对照帖，不是单模型成片：作者把同一条 12 秒提示词逐字喂给 Kling 4.5 Preview 和 Seedance 2.6，只换模型。原帖无付费合作标注，无 IP 参考。封面取约 8 秒举球特写帧裁 4:3，首帧取约 0.5 秒帧原生比例，已 ffmpeg 压缩（宽上限 1152、-q:v 6，首帧压缩后更大故保留原图）。

---

## 一、为什么这条值得收（可复用心法）

1. **对照帖的价值在变量控制**
   同一条提示词、逐字不改、只换模型，差异就全是模型自己的选择。作者的观察很具体：Kling 段在球里长出一栋覆雪小屋、玻璃全程透明，但屋旁没树、结尾闪粉还飘着没沉底；Seedance 段摇晃时整球变乳白、结尾雪沉成一堆，但球里没有屋也没有树。想摸清一个模型对透明材质和颗粒沉降的处理，这种对照比单条成片信息量大。
2. **没写明的细节，模型替你决定**
   提示词只写了 clear glass snow globe 和 glitter swirls，没有写球里装什么。Kling 自己补了小屋，Seedance 什么都没补。球内陈设这种观众会盯着看的细节，不写就等于抽签；要可控，就把球里有什么、雪沉到什么程度写进提示词。
3. **短提示词的骨架很干净**
   一句定规格（12 秒、16:9、写实、不切镜），一句场景光线，一句人物造型锁，一句动作链（右手拿起、摇两下、举到眼高），一句运镜（中景缓慢推到球的特写），最后声音和否定项收尾。134 个词，每句只干一件事，适合当单镜短片的模板。
4. **否定项只留三条**
   no dialogue, no music 和 No text, no logos, no watermarks。没有堆一长串负面词，环境音给了正向指定（雨声和远处市集人声），声音方向反而更明确。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/MasonMosen/status/2136280589573689803](https://x.com/MasonMosen/status/2136280589573689803)

```text
One continuous 12-second shot, 16:9, photorealistic, no cuts. A small fictional night market stall selling handmade glass ornaments, lit by warm string lights, light rain falling. A fictional elderly craftsman with a grey beard, round wire glasses and a dark green knitted cardigan stands behind the stall. He picks up a clear glass snow globe from the wooden counter with his right hand, shakes it twice, and holds it up at eye level. Glitter swirls inside the globe and slowly settles. The camera starts on a medium shot and slowly pushes in to a close-up of the globe in his hand. Shallow depth of field, soft reflections on the wet counter, background lanterns gently out of focus. Ambient rain and distant market chatter only, no dialogue, no music. No text, no logos, no watermarks.
```
