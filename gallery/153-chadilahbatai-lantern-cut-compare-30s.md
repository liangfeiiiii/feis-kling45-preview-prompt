# 153｜雨夜屋顶三灯笼一刀斩，三模型同图同词对比 30 秒（@chadilahbatai）

![首帧](../assets/gallery/153-chadilahbatai-lantern-cut-compare-30s-firstframe.jpg)

- **原作者**：Chadi | Building Glorify（[@chadilahbatai](https://x.com/chadilahbatai)）
- **原帖与视频直达**：[https://x.com/chadilahbatai/status/2137201935186878788](https://x.com/chadilahbatai/status/2137201935186878788)（2026-12-27 23:00 发布，正文「Kling 4.5 vs HappyWan vs Seedance 2.6 / every clip was made with: the exact same image, the exact same prompt, one try, no rerolls」）
- **作者公开提示词的帖子**：首帧图自回复 [https://x.com/chadilahbatai/status/2137203898720858353](https://x.com/chadilahbatai/status/2137203898720858353)，提示词自回复两段 [https://x.com/chadilahbatai/status/2137204014328504697](https://x.com/chadilahbatai/status/2137204014328504697) + [https://x.com/chadilahbatai/status/2137204081408061857](https://x.com/chadilahbatai/status/2137204081408061857)
- **热度**：0 赞 / 14 查看（2026-12-27 约 23:23 FxTwitter 核查）
- **模型与规格**：正文只写 Kling 4.5，成片左上格字幕写 KLING 4.5 PREVIEW；三模型（Kling 4.5 Preview / HappyWan Prime / Seedance 2.6）同首帧图、同提示词、一次生成无重抽，拼贴成片 30.1 秒、1920×1080。作者自述 HappyWan 那格无声音、音乐为后期添加
- **核心标签**：`三模型同题对比` · `极简动作链` · `一镜到底` · `首帧锚定` · `雨夜灯笼`

> 出处说明：作者在自回复完整公开首帧图与提示词，下方逐字嵌入两段原文（合计 390 字符，含第一段的「prompt:」前缀）。无付费合作标注，作者在自建产品 Glorify 里生成三条并在回复里提及，属自有产品推广语境，已注明。原创场景，无已知 IP 参考。封面与首帧均取作者公开的首帧图（1920×1080），封面裁 4:3，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **三百多字符把动作链写完**
   绳断、三盏灯笼坠落、拔刀一挥斩开、燃烧的半片落湿瓦、镜头环绕、收刀静止。没有时间码、没有画质词堆砌，每个动作都有明确的起止状态。短提示词跑一镜到底，靠的就是动作之间因果相连，模型不用猜下一步。
2. **同图同词一次生成，是能复用的测评方法**
   作者明说 exact same image、exact same prompt、one try, no rerolls。自己测模型时照这个口径做，结果才可比；重抽过的对比图说明不了什么。
3. **成片里 Kling 那格的漂移值得看**
   约 10 秒时左上 Kling 格里灯笼、屋檐和远山城景已经消失，只剩女剑客背影和空屋顶，另两格还保留原构图。提示词只写了动作、没写「构图与背景保持不变」，长时一镜里场景元素会被模型吃掉。复用这类极简提示词时，补一句背景锁定。
4. **首帧图承担了全部美术**
   雨、月、灯笼、湿瓦反光、远山城景都在图里，提示词只管动。图生视频里提示词越短，首帧图质量越决定成片上限。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/chadilahbatai/status/2137204014328504697](https://x.com/chadilahbatai/status/2137204014328504697) 与 [https://x.com/chadilahbatai/status/2137204081408061857](https://x.com/chadilahbatai/status/2137204081408061857)（两段自回复，中间无其他文字）

```text
prompt:

Start on the exact frame in the image provided. Anime film style, one continuous shot, no cuts. The cord snaps and the three paper lanterns fall. The swordswoman draws her katana and cuts all three lanterns in half in one sweeping motion.
The burning halves land on the wet tiles. The camera circles slowly around her. She slides the sword fully back into its sheath and goes still.
```
