# 138｜雪山松树下人像，三模型同题对比 10 秒（@sakatayasha）

![首帧](../assets/gallery/138-sakatayasha-snow-portrait-compare-10s-firstframe.jpg)

- **原作者**：Sakata（[@sakatayasha](https://x.com/sakatayasha)）
- **原帖与视频直达**：[https://x.com/sakatayasha/status/2136706909147115767](https://x.com/sakatayasha/status/2136706909147115767)
- **作者公开提示词的帖子**：自回复 [https://x.com/sakatayasha/status/2136706913010380984](https://x.com/sakatayasha/status/2136706913010380984) 全文
- **热度**：原帖 15 赞 / 829 查看（2026-12-26 约 16:00 FxTwitter 核查，原帖 2026-12-26 14:13 发布）
- **模型与规格**：Seedance 2.6、Muse 2、Kling 4.5 三模型同题并排对比（作者自述，未写 Preview；作者报单条成本 Seedance 2.6 $6.22、Muse 2 $0.80、Kling 4.5 $2.46），成片 10.0 秒、2160×1280 三联画，Kling 4.5 在最右一格；提示词本体 1440 字符，三段自然语言、无时间码，写横向 4:3
- **核心标签**：`写实人像` · `三模型同题对比` · `手持真实感` · `发丝与脸部锁定` · `负面约束收尾`

> 出处说明：原帖未见付费合作标注；作者简介自述做 AI 模型与工具测试、与 100+ 科技公司合作过，属测评号背景，在此注明。无具名 IP 参考。首帧图未单独公开，取成片 0.5 秒 Kling 4.5 一格（右格）裁切；封面取约 8 秒右格低机位近景裁 4:3。图片 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **同题对比把提示词的执行差异摊开看**
   同一条提示词喂三个模型，差异一目了然：提示词写米白粗花呢针织衫加卡其长裙，Kling 4.5 右格照着穿，Seedance 2.6 左格换成了酒红连衣裙。想知道哪类描述在哪家模型上会被改写，这种并排帖比单条成片信息量大。
2. **三段式短提示词，人像够用**
   第一段只定人、衣、景和空间关系（左雪、松树贴身、右绿影、远处虚化游客），第二段按先后写动作链（垂眼、发丝拂面、抬眼、转身、低机位再抬眼），第三段管光线、声音和禁令。10 秒人像不需要时间码，动作顺序写清先后即可。
3. **真实感来自缺陷词，不是画质词**
   「handheld camera, gently swaying」「slight soft focus and motion blur of authentic digital video」——手持微晃、轻微失焦、动态模糊，这些是真实手机视频的毛病，写进去反而去 AI 味。发丝被风吹过眼睛再露出脸，也是真人视频里常见的遮挡与揭示。
4. **不做什么写在最后，一次说清**
   不说话、不挥手、不整理头发，嘴唇自然闭合不对口型，背景低音量经典老歌。人物容易自作主张的动作逐条封死，比堆正面形容词管用。
5. **背景里埋一个路人**
   远处左后方一个穿白背心的虚化游客背对镜头。这一笔让雪山观景台有了真实场所感，也给了景深参照，Kling 一格里这个路人确实出现了。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：自回复 [https://x.com/sakatayasha/status/2136706913010380984](https://x.com/sakatayasha/status/2136706913010380984) 全文如下。

```text
A ~10-second live-action video in horizontal 4:3 aspect ratio. Beside a pine tree at a snowy mountain viewpoint, a young adult East Asian woman with long jet-black hair, light makeup, and a thin silver necklace stands in an off-white tweed-style knit sweater and khaki long skirt, with a flat stomach. Snow lies on the left, the pine tree stands close beside her, and green tree shadows and snow fill the right; far left in the distance, a blurred tourist in a white vest faces away from the camera.

Handheld camera, gently swaying in the breeze. She starts with downcast eyes as strands of hair blow across her view, then looks up through the hair at the camera until her eyes are fully uncovered. Next, sunlight brightens and the framing pulls back as she turns toward the snow on the left; the wind lifts her long hair, briefly covering her profile. Finally, it cuts to a closer low-angle shot: with chin lowered, she looks at the camera again as the breeze sweeps hair off her forehead, gradually revealing her face, and the frame softly drifts away before the motion ends.

Natural daylight, cool in tree shade and briefly bright with snow reflection, retaining the slight soft focus and motion blur of authentic digital video. She does not speak, wave, or fix her hair. Low-volume melancholic classic song plays in the background; her lips stay naturally closed with no lip-syncing. No subtitles, watermarks, stickers, or black bars.
```
