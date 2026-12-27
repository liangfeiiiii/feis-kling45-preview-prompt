# 151｜婚纱拉链崩开、丈夫旧西装纽扣崩飞打脸 20 秒（@Primee32）

![首帧](../assets/gallery/151-primee32-wedding-dress-button-20s-firstframe.jpg)

- **原作者**：Primee32（[@Primee32](https://x.com/Primee32)）
- **原帖与视频直达**：[https://x.com/Primee32/status/2137147886970323244](https://x.com/Primee32/status/2137147886970323244)（2026-12-27 19:25 发布，正文「HER WEDDING DRESS BURST OPEN AND SHE CRIED. THEN HE WALKED IN WEARING HIS OLD SUIT / watch his button at 0:10 / made with the brand new Kling 4.5 on @Wivyai. 20 seconds, 1080p, 10 shots, one prompt, music added after. cost me under a dollar」）
- **作者公开提示词的帖子**：与作品同一帖，正文「PROMPT:」之后即完整提示词（见上链接）
- **热度**：6 赞 / 384 查看（2026-12-27 约 20:21 FxTwitter 核查）
- **模型与规格**：作者自述 brand new Kling 4.5 on Wivyai（只写 Kling 4.5、未写 Preview，与 136/143/150 同口径）· 成片 20.0 秒、1080×1920 竖屏 9:16、10 镜；提示词 TIMELINE 写到 20.2 秒，与成片时长基本对齐；音乐为后期添加，作者自述成本不到 1 美元
- **核心标签**：`真人实拍感` · `只许一个夸张点` · `道具状态锁` · `HARD MOMENTS 防翻车` · `无对白浪漫喜剧`

> 出处说明：作者在原帖正文完整公开提示词，下方逐字嵌入（FxTwitter 接口原文，提示词部分 3,555 字符）。原帖标注付费合作伙伴关系（Wivyai），作者主页亦自述 Partner: @makeugc @Wivyai，条目按付费合作注明；原创角色，无已知 IP 参考。与 gallery 60 同作者不同作。成片约 17.5 秒慢舞帧里婚纱拉链似已闭合，与提示词 CONTINUITY 要求「拉链崩开后保持」对不齐，照实注明。封面取成片约 10.5 秒领带打脸帧裁 4:3，首帧取 0.5 秒原生 9:16，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **全片只许一个夸张点，其余全部写实**
   REALISM 段把皮肤毛孔、发丝、蕾丝线头、羊毛纤维、自然运动模糊、胶片颗粒、真实体重与布料张力逐项写死，最后一句才放行唯一的夸张：西装纽扣以极大力量崩飞。真人喜剧最怕处处夸张变成卡通，这条把夸张配额收成一个点，笑点反而立得住。
2. **道具状态锁写进 CONTINUITY，不靠模型记性**
   拉链在第 2 镜崩开后全片保持崩开，西装在第 7 镜崩开后保持无扣敞开，辫子、首饰、婚纱、西装、光线每镜一致。状态变化型剧情（衣服崩开、道具损坏）都该这样单列一段锁定，成片 17.5 秒拉链似闭合正说明这段为什么必要、也说明它不是保险。
3. **HARD MOMENTS 逐条防翻车**
   婚纱必须留在肩上、领带翻起时必须保持系着、只飞一颗纽扣、鼓腮必须像真人憋气、慢舞时双手不得融合。每一句都对应一个具体的生成翻车点，比泛泛写「不要变形」管用，适合直接改成自己片子的检查清单。
4. **10 镜时间码把喜剧节拍拆到 0.1 秒**
   拉链 2.8 秒崩开、纽扣 9.4–11.2 秒崩飞打脸、11.2–12.1 秒纽扣落到黄铜盒旋钮上，笑点前后都留了特写蓄势和落点。微距镜（拉链、纽扣、黄铜盒）与面部特写交替，20 秒竖屏的节奏靠镜别切换而不是运镜。
5. **无对白，声音只写事件音**
   AUDIO 段逐项列拉链声、撕裂声、抽气、门响、布料绷紧、爆扣声、领带拍脸、金属叮当、笑声、脚步和安静的浪漫钢琴，并写明 No dialogue。音乐作者自述后期添加，提示词里的钢琴只作氛围方向，音效清单才是生成时真正要对齐的部分。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/Primee32/status/2137147886970323244](https://x.com/Primee32/status/2137147886970323244)（正文「PROMPT:」之后）

```text
FORMAT
Real human actors filmed with a real camera. 20-second VERTICAL 9:16 photorealistic LIVE-ACTION romantic comedy, 10 shots, hard cuts. NOT animation, NOT 3D, NOT a cartoon.

REALISM
Real skin pores, individual hair strands, real lace threads and wool fibres, natural motion blur, soft film grain. Real body weight and fabric tension. Only one exaggeration: the jacket button shoots off with great force.

CHARACTERS
THE WIFE: about 32, stunningly beautiful, brown eyes, light freckles, honey-blonde loose braid over her right shoulder, small gold hoops, thin gold necklace. Curvy hourglass figure: full bust, tiny waist, very full round backside. Old ivory lace wedding dress, one size too small: skin-tight mermaid cut, sheer lace sleeves, deep V back with a metal zipper, fully lined and opaque.
THE HUSBAND: about 35, tall, broad, messy curly dark brown hair, short stubble, a real big round belly. Old tan wedding suit, far too small, white shirt, navy tie, one dark brown jacket button.

ENVIRONMENT
Cosy bedroom at dusk. Cherry-wood dresser with a brass lamp, white flowers, a gold-framed wedding photo and a small round engraved brass box. Window with deep blue evening sky, bed with a knitted throw. Warm lamp light.

TIMELINE
0.0-1.4 From behind, hip height. She looks over her right shoulder, worried, her left hand on the zipper at her lower back. She arches her back and pulls hard, eyes squeezed shut.
1.4-3.1 Macro of the zipper. The slider moves up slowly and stops. At 2.8 it bursts open and the lace springs apart into a wide V.
3.1-4.2 Close-up of her face. Eyes closed, a proud smile, then her eyes open wide in shock.
4.2-6.9 Side view at the dresser. She touches the wedding photo, one tear rolls down her cheek. The door behind her opens and she turns her head.
6.9-8.3 Doorway, full shot. The husband is squeezed into his suit, cheeks puffed, holding his breath, belly sucked in. She is in the left foreground, back to the camera.
8.3-9.4 Macro of the button. Creases radiate from it, the thread stretches.
9.4-11.2 Close-up of his face. He looks down. The button pops off and shoots up past his face, the jacket flies open, the tie whips up and slaps him in the face, then falls back.
11.2-12.1 Macro of the brass box. The button flies in from the right, hits the lid, bounces once and lands on the small knob.
12.1-15.2 Doorway again. His belly is out, he shrugs with a guilty face. She covers her mouth and laughs, he laughs too, holds out his left hand and she takes it.
15.2-20.2 They slow dance by the dresser and make one full clockwise turn, his right hand on her lower back. They stop with foreheads touching, eyes closed, in the same pose as the wedding photo.

CAMERA
Locked wide and macro shots, very slow push-in on faces and in the dance. Shallow depth of field.

AUDIO
Zipper clicks, a sharp rip, a small gasp, door creak, straining fabric, a loud pop, tie slap, metallic clink, both laughing, soft steps, quiet romantic piano. No dialogue.

CONTINUITY
The dress stays unzipped at the back after shot 2. The jacket stays open with no button after shot 7. Same braid, jewellery, dress, suit and light in every shot.

HARD MOMENTS
The dress MUST stay on her shoulders. The tie MUST stay tied when it flips up. Exactly one flying button. Puffed cheeks MUST look like a real man holding his breath. In the dance their hands MUST NOT merge.

NEGATIVE CONSTRAINTS
No 3D render, no big cartoon eyes, no plastic skin, no distorted faces, no extra fingers or limbs, no extra people, no logos, no captions, no watermarks.
```
