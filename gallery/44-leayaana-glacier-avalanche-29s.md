# 44｜29 秒冰川断裂雪崩吞没镜头 Glacier Avalanche（@leayaana）

![首帧](../assets/gallery/44-leayaana-glacier-avalanche-29s-firstframe.jpg)

- **原作者**：Leayana（[@leayaana](https://x.com/leayaana)）
- **原帖与视频直达**：[https://x.com/leayaana/status/2134002711708545059](https://x.com/leayaana/status/2134002711708545059)
- **作者公开提示词的帖子**：同原帖，完整提示词在原帖正文 Prompt: 之后
- **热度**：0 赞 · 32 播放（2026-12-19 03:20 FxTwitter 核查，刚发布约 15 分钟）
- **模型与规格**：Kling 4.5 Preview · `29 秒` · `9:16` · 无参考图 · 竖屏拟真手机实拍，冰川断裂雪崩沿峡谷倾泻、粉雪云最终吞没镜头
- **核心标签**：`JSON提示词` · `5段时间码` · `拟真手机实拍` · `尺度参照物`

> 出处说明：作者在原帖正文公开完整提示词。原帖正文带 Picsart 平台推广语和引流链接，属平台推广倾向，已在此注明；无付费合作标注，无 IP 参考。提示词全文 1,994 字符。

---

## 一、为什么这条值得收（可复用心法）

1. **短 JSON 也能撑完整叙事**
全文不到两千字符，model / type / aspect_ratio / duration / look / location 先把规格和场景定死，shots 数组只切 5 段（0–4、4–12、12–18、18–25、25–29 秒）。自然灾害类题材不需要逐秒分镜，段落递进够用。
2. **尺度参照物写进 location**
河边小屋在场景字段里先埋好，后面雪云压到谷底时观众能自己量出雪崩有多大。拟真题材的压迫感靠参照物，不靠形容词。
3. **拟真约束单独成字段**
realism 字段只管真实尺度、粉雪物理、云团边缘和不用慢动作；camera 字段管手持机位从稳到退。约束和动作分开写，换题材时整段可搬。
4. **声音按事件推进写**
sound 从风声、河水、远处冰裂，到轰鸣渐强、呼吸加重、风压扑面，和画面五段一一对应。没有配乐，环境音本身就是叙事。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/leayaana/status/2134002711708545059](https://x.com/leayaana/status/2134002711708545059)

```json
{
  "model": "Kling 4.5 Preview",
  "type": "photorealistic amateur phone footage",
  "aspect_ratio": "9:16",
  "duration": "29 seconds",
  "look": "vertical smartphone video filmed by a hiker, clear cold daylight, pale blue sky, natural colors, slight hand shake, real phone compression",
  "location": "huge mountain valley with sharp dark rocky peaks covered in snow and glaciers, a steep narrow gorge in the center, a glacial river with milky turquoise water winding through a gravel plain, green grass and big gray boulders in the foreground, a tiny hut with a green roof near the river",
  "shots": [
    {
      "time": "0-4s",
      "action": "calm wide view of the valley, a thin waterfall in the gorge, then a large chunk of the glacier breaks off near the top"
    },
    {
      "time": "4-12s",
      "action": "a white avalanche pours down the gorge like a slow waterfall, the powder cloud grows bigger with every second"
    },
    {
      "time": "12-18s",
      "action": "the cloud reaches the bottom of the gorge and spreads out wide over the valley floor, the camera slowly zooms out"
    },
    {
      "time": "18-25s",
      "action": "a giant wall of snow powder rolls across the gravel plain and the river toward the camera, swallowing the tiny hut"
    },
    {
      "time": "25-29s",
      "action": "the hiker stumbles back over the boulders, the white cloud hits the camera, everything turns gray with snow on the lens"
    }
  ],
  "camera": "handheld phone at eye level from a rocky slope, steady at first, slow zoom out, then shaking and tilting as the person steps back, one continuous take",
  "realism": "real scale of the mountains, real powder snow physics, soft billowing cloud edges, no slow motion",
  "sound": "wind, rushing river, distant crack of ice, a growing deep roar, heavy breathing, wind blast",
  "negative": "cartoon, CGI look, fantasy colors, slow motion, cinematic drone shot, people in danger close up, text, subtitles, watermark, logo"
}
```
