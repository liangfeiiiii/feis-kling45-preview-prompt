# 162｜一张上半身图，9 机位切出 15 秒精灵少女 MV（@ClaudeCode_dev）

![首帧](../assets/gallery/162-claudecodedev-elf-girl-mv-15s-firstframe.jpg)

- **原作者**：Claude Codeで作る人（[@ClaudeCode_dev](https://x.com/ClaudeCode_dev)）
- **原帖与视频直达**：[https://x.com/ClaudeCode_dev/status/2137342949654700199](https://x.com/ClaudeCode_dev/status/2137342949654700199)（2026-12-28 08:20 发布，正文自述只给了上半身图 1 张、未见部分全靠提示词指定，按节拍把 15 秒设计成 9 个镜头）
- **作者公开提示词的帖子**：[https://x.com/ClaudeCode_dev/status/2137343896359408055](https://x.com/ClaudeCode_dev/status/2137343896359408055)（同日 08:24 自回复，全文 3407 字符；作者注明提示词经 Claude Opus 5.6 调整、首尾帧放同一张图）
- **热度**：4 赞 / 243 查看（2026-12-28 约 09:21 核查）
- **模型与规格**：作者自述 Kling 4.5 Preview、9:16、15 秒、128 BPM、9 镜头硬切；成片 15.0 秒、1080×1920、9:16、24fps，画面带作者水印
- **核心标签**：`单图补全全身` · `四机位直播式切换` · `节拍切镜` · `表情逐拍变化` · `首尾同图闭环`

> 出处说明：作者在自回复完整公开提示词，下方逐字嵌入全文（含开头四行规格说明）。原帖未见付费合作标注，未见具名 IP 参考，精灵少女为原创形象。封面取成片约 4.5 秒揪头发遮嘴特写帧裁 4:3，首帧取 0.5 秒原生 9:16，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **没给的下半身，逐件写死**
   输入只有上半身图，OUTFIT 把围裙、及小腿裙、金线、白褶边、玛丽珍鞋和垂到脚踝的头发全部指定。模型补全的部分不留给它猜，9 个镜头里服装才稳得住。
2. **机位先编号，切镜只换机位**
   CAM 1–4 分别是手持正面、左前固定、右前固定、高空摇臂，分镜只写机位号和景别。并明确禁止一切变焦，景别变化只能靠硬切，直播打歌舞台的语法就立住了。
3. **可爱写成身体规则，不写形容词**
   CUTENESS 一段全是可执行动作：膝盖脚尖并拢内扣、碎步、踮脚弹跳、落地要小。FACE 要求几乎每拍换表情，眉眼嘴和歪头一起动。情绪被拆成动作清单，模型才演得出来。
4. **切点按节拍算，不按整秒凑**
   9 镜时长 1.9、1.8、2.1、1.8、1.6、1.9、1.3、1.2、1.4 秒，跟着 128 BPM 的乐句走，第 3 镜还埋了 5.3 秒全场静止再笑出声的停顿点。
5. **首尾同图，最后一镜写回开场**
   首尾帧用同一张图，最后一镜要求头发甩回与开场完全相同的构图且人还在动。循环播放时接得上，又不是静帧定格。
6. **AVOID 针对这类题材的翻车点**
   禁宽站姿、叉腰、比心、猫爪、闭眼弯线、wink、提裙子，全是偶像舞蹈生成里最容易跑偏的姿势和符号，逐个点名封掉。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/ClaudeCode_dev/status/2137343896359408055](https://x.com/ClaudeCode_dev/status/2137343896359408055)（自回复全文）

```text
使ったプロンプト全文です。
プロンプト調整／Claude Opus 5.6
Kling 4.5 Preview／9:16／15秒
最初と最後のフレームに同じ絵を入れています。

15-second K-pop music-show performance, 9 shots, hard cuts only, 128 BPM. The elf girl from the first frame dances alone. Identical face, pointed ears and painterly 2.5D anime style in every shot. Plain pale lavender studio.

OUTFIT, always the same: navy vest with teal neck ribbon, white long sleeves, teal waist sash with a long trailing bow at her side, long white ruffled apron over a navy mid-calf skirt with a thin gold line and white frill at the hem, dark brown Mary Jane shoes. Pale blonde hair down to her ankles, small braids at the sides.

CAMERAS, a live multi-camera shoot:
CAM 1: front, handheld, lively natural sway, follows her.
CAM 2: fixed, front-left diagonal, small pans to keep her in frame.
CAM 3: fixed, front-right diagonal, small pans to keep her in frame.
CAM 4: crane, high, floating down in a smooth curve.
Framing changes ONLY by instant cuts to another camera. No zoom, no push-in, no pull-out in any shot. Dance and hair motion continue across every cut.

CUTENESS, the heart of the piece: irresistibly adorable, bubbly, playful, a little shy, a little mischievous. Light as a feather. Knees and feet always close together, toes slightly inward, tiny quick steps, tiptoe bounces, head tilts on the beat, shoulders soft. Every landing is small and dainty.

FACE: new expression on almost every beat. Eyebrows, eyelids, gaze, mouth and head tilt move together. Eyes open with sparkling irises, even when laughing.

PHYSICS: hair, skirt, apron and ribbons have real weight; motion runs from roots to tips, ends arrive late, swing past, then fall softly.

SHOTS:
1. 0-1.9s, CAM 1, chest-up: already dancing, hair still sweeping, bright grin, head tilting left, right, left, a surprised little "oh".
2. 1.9-3.7s, CAM 2, full body: tiptoe bounces with crossing steps, hands clasped behind her back, leaning forward to peek at the lens, cheeky smile.
3. 3.7-5.8s, CAM 3, close-up: she gathers her hair and hides her mouth behind it, only her eyes peeking, looks away shyly, then back. At 5.3 everything stops, eyes wide. She lets the hair drop and giggles.
4. 5.8-7.6s, CAM 4, full body from above: chorus. She holds two long locks of hair like pigtails and bounces them left and right, skipping in a small circle, looking up at the camera, delighted.
5. 7.6-9.2s, CAM 1, full body: quick light spin on tiptoe, hair and skirt opening wide. She lands feet together, toes inward, wobbles a little, catches her balance and laughs.
6. 9.2-11.1s, CAM 2, face close-up: still bouncing. Breathless surprise, puffed cheeks, side glance, pout, sly smile, bursting laugh.
7. 11.1-12.4s, CAM 3, knee-up: a tiny freeze and slow blink, then she twirls a lock of hair around her finger with a playful shoulder turn.
8. 12.4-13.6s, CAM 4, full body: happy little hops with feet together, arms swinging loosely, hair rising and falling.
9. 13.6-15s, CAM 1, chest-up: she leans close to the lens, head tilting, arms opening, hair sweeping into the exact opening frame, still moving.

SOUND: 128 BPM instrumental dance pop. No voice.
AVOID: zoom, wide stance, legs apart, squatting, lunging, standing stiff with straight arms, hands on hips, hearts, peace signs, cat paws, pointing, alternating shoulder bounce, closed curved-line eyes, winks, holding the skirt, extra fingers, extra people, text, slow motion.
```
