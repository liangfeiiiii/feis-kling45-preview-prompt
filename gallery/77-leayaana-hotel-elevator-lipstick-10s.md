# 77｜老酒店电梯涂完口红，转头直视镜头 10 秒（@leayaana）

![首帧](../assets/gallery/77-leayaana-hotel-elevator-lipstick-10s-firstframe.jpg)

- **原作者**：Leayana（[@leayaana](https://x.com/leayaana)）
- **原帖与视频直达**：[https://x.com/leayaana/status/2134696329960153282](https://x.com/leayaana/status/2134696329960153282)
- **作者公开提示词的帖子**：[https://x.com/leayaana/status/2134696329960153282](https://x.com/leayaana/status/2134696329960153282)（提示词在原帖正文 Prompt: 之后）
- **热度**：1 赞 · 20 播放（2026-12-21 01:21 FxTwitter 核查；01:16 X 页面为 0 赞 · 13 播放）
- **模型与规格**：Kling 4.5 Preview · 成片 10 秒 · `3:4`（1088×1440）· 单首帧图生视频一镜到底
- **核心标签**：`JSON字段化提示词` · `单首帧图生视频` · `四拍动作链` · `缓慢推镜` · `香水广告质感`

> 出处说明：作者在原帖正文公开完整提示词，下方逐字嵌入，未删改（代码块从 Prompt: 之后的 JSON 本体起）。无 IP 参考。原帖无付费合作标注，但正文带 @Picsart 推广链接、视频带 Picsart / Kling 4.5 Preview 水印，已注明。与 gallery 44、45 同作者不同作。

---

## 一、为什么这条值得收（可复用心法）

1. **JSON 字段拆工种**
task、shot、subject、action、environment、camera、lighting、style、negative 九个字段各管一件事。改运镜只动 camera，改光只动 lighting，不用在一整段散文里找句子。
2. **首帧身份锁写两遍**
shot 里写上传图就是第一帧，subject.identity 再写全程同一张脸。图生视频最怕中途换人，任务层和主体层各钉一次。
3. **10 秒拆成四拍小动作**
涂完口红、抿唇、合上口红管和金粉盒、转头直视镜头，每拍都是手部或头部的小位移。动作越小，手指和道具越不容易融化变形。
4. **身体动作单独成字段**
action.body 单独写重心移到一侧胯、缎面裙光泽流动、耳环轻晃。主动作链管手和头，身体字段管氛围，两边不抢。
5. **运镜只做一件事**
camera 只写从中景缓慢稳定推到眼神和红唇特写。10 秒一镜到底，推镜速度和转头时机对齐，结尾落在直视镜头上。
6. **光线给具体色温**
lighting 写 3000K 钨丝灯、皮肤和颧骨上的暖金高光、浓暖阴影。比只写「暖光氛围」更容易复现老酒店电梯的质感。负面字段点名口红涂花、手指多指、物件与手指融合，都是这类近景手部动作的真实翻车点。

---

## 二、完整原版提示词（可直接参考/复用结构）

```text
{
  "task": "image to video, animate the uploaded start frame",
  "shot": {
    "type": "cinematic fashion film shot, starts as medium shot, ends as close-up",
    "duration": "10 seconds",
    "start_frame": "use the uploaded image exactly as the first frame"
  },
  "subject": {
    "identity": "the same woman as in the start frame, her face keeps exactly the same identity the whole video",
    "outfit": "burgundy silk slip dress, gold drop earrings, thin gold layered necklace, black satin clutch",
    "hair": "glossy dark wavy hair swaying naturally over her shoulder"
  },
  "action": {
    "beat_1": "she slowly finishes applying the red lipstick, the gold tube gliding along her lower lip",
    "beat_2": "she softly presses her lips together, the glossy red color now perfectly even",
    "beat_3": "she closes the gold lipstick tube and snaps the round gold compact mirror shut",
    "beat_4": "she slowly turns her head toward the camera and looks straight into the lens with a calm, confident, alluring half-smile, one eyebrow subtly raised",
    "body": "she shifts her weight onto one hip, the satin dress shimmering in soft liquid folds, earrings gently swinging"
  },
  "environment": "luxurious 1920s Art Deco hotel elevator, polished brass panels, mirrored wall, warm golden light",
  "camera": "slow steady cinematic push-in from medium shot to a close-up of her gaze and red lips, smooth and stable",
  "lighting": "warm 3000K tungsten from the ceiling fixture, soft golden highlights on skin, cheekbones and shoulders, rich warm shadows",
  "style": "photorealistic, real person look, natural human motion, high-end luxury perfume commercial, shallow depth of field, subtle film grain",
  "negative": "face change, identity change, morphing face, warped hands, extra fingers, lipstick smeared, objects disappearing, objects merging with fingers, flickering, jittery motion, unnatural fast movement, camera shake, cartoon, CGI, plastic skin, blurry, text, watermark"
}
```
