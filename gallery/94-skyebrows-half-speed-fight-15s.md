# 94｜半速慢动作打斗测试，0.5x 时钟压伪影（@Skyebrows）

![首帧](../assets/gallery/94-skyebrows-half-speed-fight-15s-firstframe.jpg)

- **原作者**：Skye Freeman（[@Skyebrows](https://x.com/Skyebrows)）
- **原帖与视频直达**：[https://x.com/Skyebrows/status/2135171851370545639](https://x.com/Skyebrows/status/2135171851370545639)
- **作者公开提示词的帖子**：[https://x.com/Skyebrows/status/2135171853455101992](https://x.com/Skyebrows/status/2135171853455101992)（提示词在自回复）
- **热度**：97 赞 / 2,065 播放（2026-12-22 09:27 FxTwitter 核查，08:33 发布）
- **模型与规格**：Kling 4.5（作者只写 kling 4.5、未写 Preview，条目注明）· 提示词按 15 秒写 · 成片 13.6 秒 · 16:9 横屏（848×480）· 参考图图生视频（双视图角色设定图）
- **核心标签**：`半速慢动作` · `0.5x统一时钟` · `一镜到底打斗` · `12mm鱼眼` · `接触帧不遮挡` · `声音降八度`

> 出处说明：作者在自回复公开完整提示词，下方逐字嵌入，未删改（FxTwitter 接口原文核对，全文 3,735 字符）。作者原帖明说这是测试：求快容易出伪影和废片，不如半速生成一条干净的。评论区有人质疑该提示词经 LLM 扩写而非原始 base prompt，作者回复暗示经 Astra 扩写，此背景在此注明，收的是作者公开的这一版。无付费合作或推广标注，无具名 IP 参考，原创动漫人物。提示词写 15 秒、成片 13.6 秒，对不齐在此注明。封面取成片约 10 秒帧裁 4:3，首帧取约 0.5 秒原生比例，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。与 gallery 01、28 同作者不同作。

---

## 一、为什么这条值得收（可复用心法）

1. **先把速度问题写成时钟规则**
   开头不写"慢动作打斗"，写全片 15 秒同一条 0.5x 时钟：相机、拳头、重力、布料、水花、声音全部同速，并点名禁止实时爆发、变速、定格和切镜。打斗伪影多半出在速度不一致，先统一时钟再排动作。
2. **用帧率换算给模型锚点**
   "7.5 秒真实动作以 48fps 拍摄、24fps 放映"把抽象的半速翻译成可执行的拍摄规格，配合 drawings on ones（一拍一原画）和不对称缓动，慢而不拖。
3. **参考图只管设计，不管构图**
   设定图是同一人物的双视图，提示词明说只借设计和画风、开场直接进打斗满幅。黄运动服黑条纹、黄鞋、发型眉眼逐项点名，两个对手用西装和领带颜色区分。
4. **鱼眼镜头全程不换**
   12mm 对角鱼眼写死全程，梁柱和停车线在边缘弯曲，近物放大、脸保持可看。镜头运动绑体重转移：扫过不同高度、banking 与 counter-rolling，运镜本身也是动作的一部分。
5. **四段时间码，每段一个接触点**
   0–4s 拳擦过刘海、4–8s 掌引肘加蓄腿、8–12s 一记侧踢命中、12–15s 对手滑退收尾。每段只完成一个动作事件，慢速下观众跟得上因果。
6. **接触帧明令不许遮**
   踢中前先转到低机位双人镜头，看清最后一寸空气合拢、鞋跟压进外套、布料凹陷、翻领迟一拍弹起，并写 No flash hiding the contact。打斗最假的是命中瞬间被闪光或切镜藏掉，这里反着写。
7. **声音也降到同一条时钟**
   音效整轨半速磁带回放、整整降一个八度，只列胶鞋摩擦、袖口风声、呼吸、闷响和水花。音画同速，慢动作才成立。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/Skyebrows/status/2135171853455101992](https://x.com/Skyebrows/status/2135171853455101992)

```text
HALF-SPEED SLOW MOTION for all 15 seconds, from the very first drawing through the last. A single unbroken, ultra-fluid, hand-drawn Japanese anime martial arts shot. Imagine 7.5 seconds of real action photographed at 48 fps and projected at 24 fps. Everything lives on that same 0.5x clock, even the camera, the blows, gravity, fabric, spray and sound. No real-time bursts, speed ramps, freeze frames or cuts. Lavish, closely spaced drawings on ones. A continuous silky flow with beautifully exaggerated arcs and strong, asymmetrical easing inside the slow motion.

The reference shows two views of ONE adult martial artist. Use it only for his design and drawing style. Open inside the fight, full bleed. Match his dark tousled fringe, fierce low brows, angular cheekbones, lean sinewy build, golden yellow zip tracksuit with a single black stripe down each side, pushed-up sleeves and yellow trainers. His mastery shows in how little he moves. Two larger adult thugs, one in a black suit with a loose red tie, one in a slate suit with an open white collar.

Gritty theatrical 2D realism. Anatomically precise hands and weight shifts, expressive fine tapering ink, rough little dry-brush accents, incisive planes of cel shadow across the eyes, painted concrete and steel, restrained film grain. An open parking deck just after rain. Blinding sunset BEHIND the men, a razor of warm light tracing hair and shoulders against deep petrol-blue shadow. Shallow puddles mirror the sky. A full-frame 12 mm diagonal fisheye the entire time. Beams and white parking lines bow powerfully around the edges. Near objects loom enormous, faces stay beautifully drawn. The lens never stops moving. Sweep through constantly changing heights, banking and counter-rolling with their weight.

0-4s. Skim backwards a finger above the wet ground as a yellow shoe plants, sole compressing, a crown of droplets peeling away in slow motion. Rise along the black stripe into the path of red tie's committed hook. The knuckles grow to half the frame. Our man sinks just enough for the fist to skim his fringe. See a hairline of hot sunlight between fist and brow. His eyes are already tracking the other man.

4-8s. Corkscrew over the passing sleeve into a steep overhead angle. One relaxed palm guides the elbow along its own arc. Red tie stumbles past to the left, tie trailing behind his shoulder. Follow the curve down around the hero's planted left shoe. Its forefoot grips, heel turns out, his hips coil against the shoulders. Reveal slate suit closing from the right as the hero folds his right knee tight to his chest. Give that gathering of weight time to breathe.

8-12s. From below his knee the foreshortened yellow sole grows immense. He uncoils ONE precise heel-first side kick. Tight spacing out of the chamber, a long accelerating sweep through space, then dense drawings as resistance builds. Bank out of the heel's path into a low broadside two-shot BEFORE contact. See the last inch of air close and the heel press into the jacket at the chest. Cloth dents, shoulder blades drive back, lapels flick forward a beat late. Keep both bodies and the planted foot clear. No flash hiding the contact.

12-15s. Slate suit skids backwards through the water. The leg folds back under control. Glide beneath the receding shoe through an arc of luminous spray, climbing into the hero's calm three-quarter face as he exhales. Even the final frame is travelling.

Sound is intimate synchronized location effects only, the entire track at half-speed tape playback, exactly ONE OCTAVE DOWN (-12 semitones). Deep stretched rubber squeak, slow rush of sleeve past ear, low breath, one weighty padded thud and a long low splash. No music, speech, titles or text.
```
