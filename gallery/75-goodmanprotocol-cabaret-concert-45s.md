# 75｜午夜歌舞厅红羽扇演唱会 45 秒（@Goodmanprotocol）

![首帧](../assets/gallery/75-goodmanprotocol-cabaret-concert-45s-firstframe.jpg)

- **原作者**：Saul Goodman（[@Goodmanprotocol](https://x.com/Goodmanprotocol)）
- **原帖与视频直达**：[https://x.com/Goodmanprotocol/status/2134664373356650588](https://x.com/Goodmanprotocol/status/2134664373356650588)
- **作者公开提示词的帖子**：[https://x.com/Goodmanprotocol/status/2134664373356650588](https://x.com/Goodmanprotocol/status/2134664373356650588)（提示词在原帖正文）
- **热度**：0 赞 · 100 查看（2026-12-20 23:25 FxTwitter 核查；23:19 X 页面为 94 查看）
- **模型与规格**：Kling 4.5 Preview · 成片 45 秒 · `16:9`
- **核心标签**：`写实真人演唱会` · `五段10秒时间码` · `双道具锁定` · `景别弧线` · `一致性约束`

> 出处说明：作者在原帖正文公开完整提示词，下方逐字嵌入，未删改（正文开头的「Kling 4.5 Preview / Prompt:」为帖子标注，代码块从提示词本体起）。无 IP 参考。原帖无付费合作或推广标注；作者简介写有 CPP @GlbGPT 与付费推广联系方式，本帖未标注付费。与 gallery 09 同作者不同作。

---

## 一、为什么这条值得收（可复用心法）

1. **45 秒拆成 4×10 秒 + 5 秒收尾**
引入、推进、高光、舞台时刻各 10 秒，最后 5 秒只做定格。每段一个动作目标，真人长片不容易在中途漂移或重复摇摆。
2. **双道具当一致性锚点**
一手无线麦、一手红羽扇，服装发型妆容一次写清，结尾再要求全程同一人同一道具。道具颜色和形状够醒目，模型跨镜容易认。
3. **景别走一条弧线**
全身远景开场，缓慢推到中全景，中段斜角中景，结尾回到全身。先在分段里写每段景别，再用 CAMERA DIRECTION 单独汇总一遍，互相校验。
4. **舞台光写成固定色板**
紫红追光、暖金灯牌、薄雾、反光地板。环境段只定色板和氛围，灯光变化留到分段里触发，不跟动作抢戏。
5. **音频单独成段**
原创伴奏风格、口型、观众环境音分开写，不指定具体歌曲。演唱类提示词这样写，音画同步的约束更干净。
6. **负面约束点名真人病**
重复摇摆、表情冻结、手指畸形、复制人物、镜头乱跳。最后一句再要求每段必须有新动作、新表情或新灯光变化，防 45 秒原地循环。

---

## 二、完整原版提示词（可直接参考/复用结构）

```text
Create a 45-second photorealistic live-action concert performance featuring a stylish young adult Asian woman performing confidently on an elegant theatrical stage.

CHARACTER AND WARDROBE

She wears a sleek black fitted bodysuit with matching shorts, elegant stage footwear and subtle sparkling accessories. Her hair is beautifully styled, and her makeup is polished but natural. She holds a professional wireless microphone in one hand and a dramatic red feather fan in the other.

STAGE ENVIRONMENT

A luxurious performance stage featuring a glowing marquee backdrop, deep purple and magenta spotlights, subtle atmospheric haze and warm golden stage lights. The stage floor reflects the coloured lighting. The overall atmosphere is glamorous, dramatic and energetic.

PERFORMANCE SEQUENCE

0–10 SECONDS — THE INTRODUCTION

Begin with a full-body wide shot. She stands confidently at the centre of the stage, holding the microphone near her mouth. Purple spotlights illuminate her silhouette. She begins singing while gently swaying to the rhythm, lifting the red feather fan with a graceful movement.

10–20 SECONDS — BUILDING THE PERFORMANCE

The camera slowly moves closer into a medium-full shot. She takes a few elegant steps across the stage, turns slightly toward the audience and performs expressive hand gestures while singing. The red feathers move naturally as she raises and lowers the fan.

20–30 SECONDS — THE HIGHLIGHT

The lighting becomes more dramatic, with purple spotlights sweeping across the background. She performs a graceful half-turn, briefly extends the feather fan outward and brings the microphone closer for a powerful vocal moment. Her facial expressions remain confident and engaging.

30–40 SECONDS — THE STAGE MOMENT

Cut to a slightly angled medium shot. She moves toward the front of the stage, smiles subtly and performs a small rhythmic dance movement. The marquee lights glow behind her while the feather accessory catches the coloured stage lighting.

40–45 SECONDS — THE FINAL POSE

Return to a full-body composition. She finishes the musical phrase, lowers the microphone slightly and raises the red feather fan beside her shoulder. She holds a confident final pose as the purple spotlights brighten behind her.

CAMERA DIRECTION

Begin with a full-body wide shot, gradually move into medium framing, include a few clean cinematic angle changes and finish with a full-body stage composition. Smooth controlled camera movement, realistic focus, natural motion blur and no excessive zooming.

AUDIO AND PERFORMANCE

Original musical accompaniment with a glamorous theatrical lounge-pop atmosphere. Natural-looking singing performance, believable mouth movements, subtle audience ambience and expressive stage presence.

VISUAL QUALITY AND CONTINUITY

Ultra-photorealistic live-action cinematography, realistic human anatomy, natural skin texture, detailed red feathers, accurate hand movements, realistic clothing physics and dramatic concert lighting.

Maintain exactly the same performer, face, hairstyle, outfit, microphone and feather accessory throughout all shots. Her movements must remain fluid and physically believable.

Avoid repetitive swaying, frozen expressions, exaggerated dancing, distorted fingers, duplicate performers, abrupt camera jumps or artificial-looking movement.

OVERALL FEEL: An elegant, glamorous midnight cabaret performance captured like a high-quality live concert recording. Every section should introduce a fresh movement, expression or lighting variation.
```
