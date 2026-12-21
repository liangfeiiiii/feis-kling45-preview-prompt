# 91｜一张自拍换上缎面礼服，大理石楼梯缓推到脸 8 秒（@leayaana）

![首帧](../assets/gallery/91-leayaana-grand-staircase-gown-8s-firstframe.jpg)

- **原作者**：Leayana（[@leayaana](https://x.com/leayaana)）
- **原帖与视频直达**：[https://x.com/leayaana/status/2135133410905759846](https://x.com/leayaana/status/2135133410905759846)
- **作者公开提示词的帖子**：[https://x.com/leayaana/status/2135133410905759846](https://x.com/leayaana/status/2135133410905759846)（提示词在原帖正文 Prompt: 之后）
- **热度**：0 赞 / 30 播放（2026-12-22 06:20 FxTwitter 核查，06:00 发布）
- **模型与规格**：Kling 4.5 Preview · 成片 8 秒 · `4:5`（1080×1358）· 上传一张本人照片做图生视频，一镜到底缓推
- **核心标签**：`JSON字段化提示词` · `照片换装图生视频` · `身份锁定` · `一镜缓推` · `可套用模板`

> 出处说明：作者在原帖正文公开完整提示词，下方逐字嵌入，未删改（代码块从 Prompt: 之后的 JSON 本体起，提示词经 FxTwitter 接口原文核对）。无 IP 参考。原帖无付费合作标注，但正文引导读者到 @Picsart 的 Kling 4.5 Preview 里上传自己的照片粘贴生成，视频带 Picsart / Kling 4.5 Preview 水印，属平台推广语境，已注明。与 gallery 44、45、77 同作者不同作。封面取成片约 6 秒近景帧裁 4:3，首帧取约 0.5 秒原生比例，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **这是一张能直接套用的换装模板**
shot、subject、outfit、props、environment、lighting、camera、style、negative 九个字段各管一件事。换场景只改 environment，换衣服只改 outfit，粉丝上传自己的照片就能复现，不用重写整段。
2. **身份锁写在 subject 第一句**
"the person from the uploaded photo, face, hair, glasses and identity kept exactly the same"，连眼镜都点名。照片换装最怕换脸和摘眼镜，保留项逐个列出来比写"保持一致"管用。
3. **动作只给两个小位移**
一手扶栏杆站定，结尾微微转头对镜头笑。8 秒里人物几乎不动，动的是镜头。动作越少，手和礼服拖尾越不容易变形，负面字段再点名 warped hands、distorted railing 兜底。
4. **推镜路径写清起点和终点**
shot 写从全身缓推到面部特写，camera 再补 50mm、浅景深、吊灯随推镜虚化、云台稳定。推镜不是"慢慢 zoom"，焦段和背景虚化一起写，质感才像时尚大片而不是数码变焦。
5. **光线和材质绑在一起写**
lighting 写暖金吊灯光、缎面柔光、皮肤发丝高光、无硬阴影。缎面礼服的贵气一半靠布料反光，光写到材质上，模型才知道高光该落在哪。
6. **负面清单全是这类片子的真实翻车点**
换脸、变另一个人、多指、手变形、栏杆扭曲、闪烁、卡通感、塑料皮肤、文字水印。没有一句空话，逐项对应照片换装加建筑场景的已知风险。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/leayaana/status/2135133410905759846](https://x.com/leayaana/status/2135133410905759846)

```text
{
  "shot": "vertical 4:5 image-to-video, 8 seconds, one continuous take, slow smooth dolly push-in from full body to a close-up of the face",
  "subject": "the person from the uploaded photo, face, hair, glasses and identity kept exactly the same, standing at the foot of a staircase with one hand resting on the railing, calm confident posture, at the end turns slightly toward the camera with a soft natural smile",
  "outfit": "ivory silk satin off-the-shoulder gown with soft draped neckline, gathered bodice, high thigh slit and a long flowing train on the steps, layered thin gold necklaces, small gold hoop earrings, delicate bracelet, nude strappy heels",
  "props": "small silver top-handle mini bag with a subtle sparkle held in the other hand",
  "environment": "grand curved marble staircase with black wrought iron railing and gold accents, cream paneled walls, crystal chandeliers glowing above, elegant old hotel lobby",
  "lighting": "warm golden chandelier light, soft glow on the satin, gentle highlights on skin and hair, no harsh shadows",
  "camera": "full-frame cinema look, 50mm lens, shallow depth of field, chandeliers softly blurring as the camera moves closer, stable gimbal motion",
  "style": "photorealistic luxury editorial, real skin texture, natural human proportions, true-to-life colors",
  "negative": "face change, different person, extra fingers, warped hands, distorted railing, flickering, cartoon look, plastic skin, text, watermark, logo"
}
```
