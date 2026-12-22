# 98｜红色婚礼日式动画版，烛光宴会厅六段崩塌 40 秒（@techhalla）

![首帧](../assets/gallery/98-techhalla-red-wedding-anime-40s-firstframe.jpg)

- **原作者**：TechHalla（[@techhalla](https://x.com/techhalla)）
- **原帖与视频直达**：[https://x.com/techhalla/status/2135254015067758775](https://x.com/techhalla/status/2135254015067758775)
- **作者公开提示词的帖子**：同原帖（正文 "Kling 4.5 Preview prompt" 后全文）
- **热度**：6 赞 / 567 播放（2026-12-22 14:19 FxTwitter 核查，14:00 发布）
- **模型与规格**：Kling 4.5 Preview · 参考图风格匹配 · 提示词按 40 秒六段时间码，成片 39.0 秒横屏（1268×720）
- **核心标签**：`参考图构图锁` · `六段时间码` · `群像调度` · `暖冷光对撞` · `名场面动画化`

> 出处说明：作者在原帖正文完整公开提示词，下方逐字嵌入，未删改（FxTwitter 接口原文核对，提示词本体 3265 字符）。原帖无付费合作标注。IP 参考：《权力的游戏》红色婚礼场景与 Stark/Frey 等人物旗帜，另有 Toriyama-style 冲击帧风格参考，均在此注明；参考图未随帖公开，提示词以 "provided reference image" 锁定其风格与开场构图。成片左下带作者 TECHHALLA 水印。封面取成片约 3 秒举杯帧裁 4:3，首帧取约 1 秒原生比例，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **参考图同时锁风格和开场构图**
   开头先写 matching the provided reference image style，紧接着用 establishing shot 把前景、中景、背景三层人物位置逐个点名。风格参考和站位参考一次交代，群像场面不靠模型自由发挥。
2. **暖冷光当情绪开关**
   烛光暖黄对哥特窗蓝月光，全片两套光源不换。结尾雨声从蓝窗外进来、画面沉到近黑只剩烛火，光线本身完成收束，不需要额外特效。
3. **六段每段一个叙事功能**
   0–2 秒不安、2–8 秒台词触发、8–15 秒爆发、15–23 秒人物反应、23–31 秒全景混乱、31–40 秒情感落点。段长随信息密度走，不是平均切分。
4. **关键道具状态反复点名**
   王冠在中奖、倒地、倾斜三个节点都被重提 still wearing / slightly tilted。长片里靠重复点名防道具消失，比否定词管用。
5. **台词只留两句且都带动作**
   一句触发全场冻结加音乐骤停，一句尖叫带扑桌动作。对白少，音画同步点就准，情绪靠表情特写补。
6. **结尾回到开场构图再破坏**
   23–31 秒 overhead wide 明确写 matching the original composition but now in full violence。同机位前后对照，观众一眼看懂局势翻转。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/techhalla/status/2135254015067758775](https://x.com/techhalla/status/2135254015067758775)

```text
intense high-end Japanese anime sequence of the Red Wedding, perfectly matching the provided reference image style: warm candlelit feast hall with cool blue moonlight through tall gothic windows, Stark direwolf banners and Frey twin-tower banners hanging, long wooden tables loaded with roasted meats, bread, goblets and dozens of thick dripping candles, chandeliers, armored soldiers in blue, highly detailed anime faces with large expressive eyes, sharp linework, cinematic lighting and polished finishes. 
Starts with an exact wide cinematic establishing shot matching the reference image: right foreground close profile of a young woman with long orange-red hair and large anime eyes looking left into the hall (Talisa Stark), just behind her Robb Stark clearly visible with a golden crown on his dark hair, dark fur collar, black armor with metal plates, looking left with a slight smile. Midground long tables full of food and candles. Background high table with Walder Frey (old man in red and gold) raising a cup, Roslin Frey and others seated, blue windows, hanging banners.
0-2 seconds: Catelyn Stark (auburn hair, dark elegant gown) is seated further down the table looking tense. Slow subtle push-in.
2-8 seconds: Hard cut to medium close-up on Walder Frey at the high table. He raises his goblet higher, face twisted in a cold smile. He speaks clearly: “The Lannisters send their regards.” Music cuts abruptly. All faces in the hall freeze. Extreme close-up on Robb’s eyes (crown still clearly visible) widening in shock.
8-15 seconds: Explosive low-angle shot from table level. Frey soldiers in blue tunics burst from the sides and behind pillars, crossbows raised. Multiple arrows fly across the frame with strong anime speed lines and impact flashes. Robb is hit in the chest and shoulder, staggers backward still wearing the crown, fur collar flying. Talisa screams. Dynamic Toriyama-style impact frames and motion blur on the arrows.
15-23 seconds: Fast tracking shot following Catelyn as she lunges across the table, grabs a young Frey woman by the hair and presses a knife to her throat. She screams “Robb!” with pure despair. Extreme close-ups of faces: Robb falling to his knees (crown still on head), blood effects in classic stylized anime red, soldiers charging. Speed lines, dramatic angles, heavy contrast lighting.
23-31 seconds: Overhead wide chaotic shot of the entire hall matching the original composition but now in full violence. Tables overturned, candles falling and setting small fires, Stark bannermen being cut down, Roose Bolton walking calmly through the middle of the chaos toward Robb with a knife in hand. Strong depth, banners swaying, cool blue light from windows cutting through the warm chaos.
31-40 seconds: Final dramatic sequence of tight shots. Close-up on Robb’s face (crown slightly tilted on his head) as he collapses to the floor looking at Catelyn. Cut to Catelyn’s devastated expression, tears and rage. Slow zoom out to the wide hall now silent except for distant screams and the sound of rain starting outside the blue windows. Fade to near-black with only a few remaining candle flames. Very intense, highly detailed, cinematic, polished anime finishes, no comedy, pure dark tension and emotional impact.
```
