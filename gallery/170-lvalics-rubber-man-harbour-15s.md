# 170｜真人橡皮人：港口老头脖子伸成潜望镜、手掌胀满半屏 15 秒（@lvalics）

![首帧](../assets/gallery/170-lvalics-rubber-man-harbour-15s-firstframe.jpg)

- **原作者**：Valics Lehel（[@lvalics](https://x.com/lvalics)）
- **原帖与视频直达**：[https://x.com/lvalics/status/2137513164879040993](https://x.com/lvalics/status/2137513164879040993)（2026-12-28 19:37 发布，正文直接公开完整提示词）
- **作者公开提示词的帖子**：即原帖正文「PROMPT:」之后，全文 2,881 字符
- **热度**：1 赞 / 127 查看 / 1 回复（FxTwitter 约 20:43 核查）
- **模型与规格**：作者自述同一提示词跑三个模型对比，只写 Kling 4.5 未写 Preview（同 154/165/169 口径注明）；Kling 版规格 15 秒、21:9、480p draft、precision mode，单张角色图作参考。成片为三模型上下拼版 16.0 秒、1280×1644，Kling 4.5 480p 在最上条，另两条为 MAGI-2 1080p 与 Seedance 2.6 Flash 720p，已注明
- **核心标签**：`真人卡通变形` · `DEFORMATION RULES` · `皮肤保持写实` · `单图参考` · `三模型同词对比`

> 出处说明：作者在原帖正文完整公开提示词，下方逐字嵌入全文（以 FxTwitter 原文为准）。作者说明这类视频的造型参考自一条 Instagram reel（原帖附链接），自己反推提示词实现该效果，属风格参考，已注明。未见付费合作标注。封面取成片约 9.5 秒 Kling 条巨手帧裁 4:3，首帧取 0.5 秒原生拼版比例，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **变形先写规则块，不逐镜堆形容词**
   DEFORMATION RULES 一段定死全片语法：pose、hold、wind-up、explosive stretch、snap back。五镜只是把这套节拍分别套到眼睛下巴、脖子、双腿、手掌和全身，模型不用每镜重新理解什么叫卡通变形。
2. **只许身体破规矩，皮肤和场景不许**
   关键句是真实皮肤全程在线：毛孔、肌腱、皱纹、胡茬、真实接触阴影；衣服跟着身体一起拉伸。写实感不靠画质词，靠明确划出哪一层不许变形，防融化、防塑料 CGI。
3. **静止比例先声明，拉伸才有落点**
   CHARACTER 段先说参考图里的长脖子和瘦长身材就是他的正常静止比例，每次变形后弹回这个比例。没有这个锚点，拉长了回不来，角色会越跑越飘。
4. **五镜一镜一个变形部位**
   汽笛吓出凸眼掉下巴、脖子伸成三米潜望镜、橡皮腿狂奔、手掌胀满半屏、弹簧脖子收尾站回原位。部位不重复、强度递进，15 秒不靠剧情靠变形清单推进。
5. **首尾同机位同姿势闭环**
   第一镜和第五镜同地点、同站姿、手插口袋平静微笑，中间闹翻天最后弹回原样。喜剧短片的闭环写法，提示词里直接写 same spot as shot 1。
6. **同词三模型，变量只留引用语法**
   正文交代三家文本完全相同，只换图片引用写法和规格。想做模型对比的照这个格式：提示词里用 [IMAGE] 占位，正文列每家的替换方式，成片拼版标注模型和分辨率。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/lvalics/status/2137513164879040993](https://x.com/lvalics/status/2137513164879040993)

```text
SCENE CONTEXT
Photoreal live-action slapstick, 15 seconds, 5 shots, hard cuts. A real man moves with the exaggerated body mechanics of classic hand-drawn cartoons. Everything is photographed for real; only his body breaks the rules, and only during fast movement.

CHARACTER
The man is exactly the man in [IMAGE]: same thin wrinkled face, round wire glasses, wild thin grey hair, very long crooked neck, torn dark brown wool coat, off-white undershirt, enormous high-waisted dusty mauve trousers, worn black leather boots. His long neck and lanky build in [IMAGE] are his normal resting proportions. Same face and clothes in every shot.

LOCATION
The harbour in [IMAGE]: wet cobblestone quay, iron bollard with thick ropes, a rusty blue and red cargo ship moored behind, grey water. Flat overcast light.

DEFORMATION RULES
Pattern: pose, hold, wind-up, explosive stretch, snap back to his resting proportions.
Limbs and neck stretch in curved arcs like rubber, joints overshoot, and the part closest to the lens swells to giant size. His clothes stretch and flap together with his body. Each deformation is short, then he snaps back.
Real skin at all times: pores, tendons, wrinkles, stubble, true contact shadows. Deliberate animation poses, never random melting.

SHOT 1 (0-3 s): Medium shot, static. He stands with hands in his pockets, smiling calmly. A deafening ship horn blasts. His eyes bulge huge behind the glasses, his jaw drops to his chest, his hair shoots straight up. Hold half a second.
SHOT 2 (3-5 s): Wide low angle. His neck shoots up like a periscope, three metres high, in a wobbling S-curve. His head swivels at the top and stares toward the ship. The neck snaps back down into the collar.
SHOT 3 (5-8 s): Side tracking shot at his speed, background in horizontal streaks. He sprints along the quay, long legs whirling in wide rubbery arcs, giant trousers billowing, coat tails flying, neck stretched ahead of his body. Water splashes under his boots.
SHOT 4 (8-11 s): Very wide lens close to him, off-centre. He winds his arm back, then flings his open hand at the lens. The hand swells until it fills half the frame, the arm curving far behind it, his delighted grin visible beside the hand.
SHOT 5 (11-15 s): Wide static shot, same spot as shot 1. He is yanked back into frame and stops dead, boots planted. His neck wobbles like a spring and settles. Glasses crooked, he puts his hands in his pockets and smiles calmly, resting proportions again.

STYLE
35mm film look, muted cold greys with rust and mauve, natural motion blur, fine grain, 21:9.

SOUND
Ship horn, rubber stretch creaks, whooshes, boots splashing on wet stone, a springy wobble at the end, gulls and water. No music, no speech.

CONSTRAINTS
One man only, two arms, two legs, five fingers per hand, boots stay on. Real photographed footage: no drawn outlines, no plastic CGI skin, no text.
```
