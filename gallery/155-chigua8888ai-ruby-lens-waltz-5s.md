# 155｜红色镜片里藏一场华尔兹，烟花亮起金光扫过镜框 5 秒（@chigua8888ai）

![首帧](../assets/gallery/155-chigua8888ai-ruby-lens-waltz-5s-firstframe.jpg)

- **原作者**：阿肥AIGC（[@chigua8888ai](https://x.com/chigua8888ai)）
- **原帖与视频直达**：[https://x.com/chigua8888ai/status/2137203213594161272](https://x.com/chigua8888ai/status/2137203213594161272)（2026-12-27 23:05 发布，正文「Kling 4.5 Preview 把一场舞会藏进了红色镜片里。两个人影转着华尔兹，烟花一亮，金色高光就沿着镜框划过去。完整提示词和做法见评论区。使用网站：Higgsfield」）
- **作者公开提示词的帖子**：作者自回复 [https://x.com/chigua8888ai/status/2137203325498171629](https://x.com/chigua8888ai/status/2137203325498171629)（含做法、参数、英文原文与中文翻译）
- **热度**：0 赞 / 26 查看（2026-12-27 约 23:28 FxTwitter 核查）
- **模型与规格**：作者自述 Higgsfield 上 Kling 4.5 Preview 图生视频，21:9、1080p、5 秒，3 张参考图（斜仰拍眼镜大特写定构图、面部细节图定光影、角色海报只参考发型与眼镜）；成片 5.0 秒、2196×940。提示词要求静音，自回复称成片实际带双声道音轨
- **核心标签**：`镜片倒影叙事` · `构图百分比锁定` · `微动幅度控制` · `3张参考图分工` · `21比9极近特写`

> 出处说明：作者在自回复完整公开英文提示词与中文翻译，下方逐字嵌入英文原文（2212 字符，含第二段末尾的原文空格）。原帖标注付费合作（Higgsfield，带推广链接），条目按付费合作注明。角色 Difros（迪弗罗斯）为作者参考图中的角色，条目按角色参考注明，未见具名 IP 出处说明。与 gallery 152 同作者不同作。封面取成片约 2 秒镜片华尔兹帧裁 4:3，首帧取 0.5 秒原生 21:9，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **构图用百分比钉死**
   左镜片占画面高度 72%、右镜片 54%，机位低于鼻子、鼻梁在右下方、眉线对角。极近特写最怕模型自己找构图，把每个元素的位置和占比写成数字，画面才锁得住。
2. **把最大动作让给倒影**
   人物只转头几度，镜头沿脸颊划小弧，眉毛微动、三绺卷发轻飘。主体几乎不动，镜片里的舞者转得越快越显眼。作者自回复把这条讲明了：先写清镜头能动的幅度，观众才会一直盯着镜片。
3. **烟花负责把倒影和人物连起来**
   烟花在镜片内绽放，金光同时扫过镜框、橙光落在鼻梁上。倒影里的光源在真实脸上留痕迹，两个空间就成了一个画面，不用切镜头交代。
4. **不入画的清单和入画清单一样重要**
   只拍鼻子、眉毛、几绺卷发和两片红镜片，无嘴无下巴、不拉远、不正面。极近特写的边界靠排除项守。
5. **3 张参考图各管一件事**
   图 1 管构图与倒影，图 2 管面部光影，图 3 只管发型和眼镜并明说 only。参考图不分工，模型会把三张的构图搅在一起。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/chigua8888ai/status/2137203325498171629](https://x.com/chigua8888ai/status/2137203325498171629)（自回复「英文原文（可复制）」段；同帖另有中文翻译与参数说明）

```text
Cinematic moving hand-painted animation. Recreate precisely the OBLIQUE LOW-ANGLE framing of @图片 1. Camera below the man's nose, aiming up from his left cheek, the bridge of his nose sticking up prominently at the lower right, tilted diagonal brow line. Extreme close-up of Difros turning his head just a few degrees into the light. The screen-left ear side of his curls spills into the frame, both round lenses are visible in their entirety. Left lens near center-left fills 72 percent of frame HEIGHT. Right lens in perspective occupies 54 percent height at screen RIGHT. The gold bridge angles upward toward the right. Only the nose, brows, a few voluminous golden curls, and the TWO RUBY LENSES of his small thin gold spectacles are in frame for the whole shot. Asymmetric, slightly canted, no frontal view. No mouth, no chin. Never pull back.

Match the detailed face rendering and dimensional planes of @图片 2: strong painted warm highlights on the ridge of the angular nose and sculpted brow, tiny freckles, flowing golden curls at the left temple, shadows of deep cool midnight BLUE across most of the face. See the character poster @图片 3 only for Difros' hair and glasses. High-end painterly 3D fantasy character animation with elegant tapered value shapes, vivid black shadows and warm glimmers of reflected light, beautiful glossy curved oxblood glass. 

Inside the larger near lens is the clear reflection from @图片 1. Two sharp black silhouettes, a man in a long flaring robe and a horned elf woman in a flowing ball gown, close together in a fast waltz, arms linked, turning gracefully across the middle of the glass, garments trailing in an arc. One scarlet firework erupts behind them, casting a single intense golden glint that streaks over the rim of the near lens, orange light briefly glances off the nose. Keep both silhouettes visible in the screen-left lens to the last frame. The far lens is almost black burgundy with just one slender red streak. Subtle camera drift along the cheek in a tiny arc, eyebrow shifts, three soft curls stir in the breeze. Begin and END in the extreme closeup composition of @图片 1. Never leave his glasses. No cuts, no captions or panels, no soundtrack, silent.
```
