# 11｜20 秒屋顶钩索跑酷（MD @mdmadeit · 首尾帧）

![屋顶钩索跑酷首帧](../assets/gallery/11-mdmadeit-skyrunner-firstframe.jpg)

- **原作者**：MD（[@mdmadeit](https://x.com/mdmadeit)）
- **原帖与视频直达**：[https://x.com/mdmadeit/status/2132631621824028955](https://x.com/mdmadeit/status/2132631621824028955)
- **作者公开提示词的帖子**：[教程主帖](https://x.com/mdmadeit/status/2132854728602362326) · [工作流](https://x.com/mdmadeit/status/2132854731202867511) · [MidJourney 首尾帧提示词](https://x.com/mdmadeit/status/2132854738659975425) · [Kling 4.5 提示词](https://x.com/mdmadeit/status/2132854741923176714)
- **热度**：5,215 赞 · 484,270 播放（2026-12-18 核查）
- **模型与规格**：Kling 4.5 Preview · `20 秒` · `9 个时间段` · MidJourney V9 出首尾帧 + Kling Frames 首尾帧桥接 · `16:9`
- **核心标签**：`首尾帧桥接` · `钩索跑酷` · `手持跟拍` · `15 分钟工作流` · `480p 草稿转 1080p`

> 出处说明：作者在教程帖自回复里公开了完整工作流：MidJourney 用同一组风格参考出首帧（屋顶边缘背影）和尾帧（落地定格），Kling 4.5 用 Frames 模式首尾帧桥接，先 480p 草稿再转 1080p。原帖文案是 "One image and a prompt"，教程里补充实际用了首尾两帧。

---

## 一、为什么这条值得收（4 大可复用心法）

1. **首尾帧把最难的两端钉死**
高速动作最容易在起跳和落地时漂移。他用 MJ 先把跳楼前一瞬和落地定格两张图做出来，风格参考两帧共用同一组 --sref，Kling 只负责补中间的运动。提示词里 Begin exactly on the start frame and end exactly on the end frame 把这件事写死。
2. **时间轴按动作节拍切，不按镜头切**
0-2 跳、2-4 自由落体、4-6 发射钩索、6-9 摆荡、9-11 前空翻过镜头、11-13 倒置再射、13-16 落地铁滑行、16-18 弹射上墙、18-20 落地。每段一个动作动词，段与段靠钩索的发射和回收咬合，20 秒没有一秒是空转。
3. **道具不离手，人物占比写死**
The pistol never leaves his right hand、He fills a third to half of the frame in every beat、camera stays within a few feet of him。高速跟拍最怕人物忽大忽小、道具消失，这三句把构图和道具连续性一起锁了。
4. **声音和画面同节拍**
文末 Sound 段把 boom-bap 鼓点、钩索的 zip 和 clank、地铁尖啸和轰鸣写成驱动剪辑的节拍。动作片的声音不是配乐，是打击点，提示词里单独成段交代，成片的爽感一半来自这里。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[MidJourney 首尾帧](https://x.com/mdmadeit/status/2132854738659975425) · [Kling 4.5](https://x.com/mdmadeit/status/2132854741923176714)

MidJourney Start and End Frame Prompt：

```text
Start Frame MidJourney Prompt:
cinematic action still, behind-the-head view from just behind his helmet, male cybernetic sky-runner human/synthetic in an oversized neon green bomber jacket, full face helmet with dark visor, black chest harness straps across his back, baggy black cargo pants, standing on the very edge of a grimy graffiti-tagged rooftop ledge about to drop, chunky nerf/toylike grappling-hook pistol in his right hand, looking straight down into a deep canyon of brutalist megatowers, old wooden water towers, steam rising from vents, sagging power cables, elevated subway train far below, wet grime, gritty New York East Coast rap atmosphere, black with neon green, purple and orange accents, dark muted teal atmosphere, graphic retro futurism --ar 16:9 --sref https://s.mj.run/BCJmQ5KEJCY https://s.mj.run/cqkbwkeGx10 --profile sdn4668 --v 9

End Frame MidJourney Prompt:
cinematic action still, low angle, male cybernetic sky-runner human/synthetic in an oversized neon green bomber jacket, full face helmet with dark visor facing camera, black chest harness, baggy black cargo pants, neon green sneakers, crouched in a superhero landing on a grimy graffiti-covered tenement rooftop, one knee down, one fist on the tar roof, other hand holding a chunky nerf/toylike grappling-hook pistol with orange accents as the steel cable and mechanical claw reel back into it, rusted wooden water tower and steam vents behind him, canyon of brutalist megatowers and elevated subway line in the background, wet grime, gritty New York East Coast rap atmosphere, black with neon green, purple and orange accents, dark muted teal atmosphere, graphic retro futurism --ar 16:9 --sref https://s.mj.run/BCJmQ5KEJCY https://s.mj.run/cqkbwkeGx10 --profile sdn4668 --v 9
```

Kling 4.5 Prompt：

```text
20-second continuous high-octane action sequence, 16:9, real-time speed throughout, NO slow motion anywhere. Gritty 90s New York East Coast rap energy: grimy tenement rooftops, graffiti tags, rusted water towers, steam vents, fire escapes, elevated subway. Keep the exact look of the start frame: filmic graphic retro futurism, dark muted teal haze, neon chartreuse green with black, purple and orange accents, soft grain. Handheld, raw, aggressive camera. Begin exactly on the start frame and end exactly on the end frame. Same character throughout: a cybernetic sky-runner in an oversized neon chartreuse bomber jacket, dark full-face visor helmet, black chest harness, baggy black cargo pants and chartreuse sneakers, gripping a chunky toy-like grappling pistol with orange accents that fires a steel cable with a mechanical claw. The pistol never leaves his right hand. He fills a third to half of the frame in every beat; the camera stays within a few feet of him.

0-2s: Behind-the-head view. He steps off the graffiti-tagged ledge and drops instantly. The camera drops with him, locked right behind his helmet.
2-4s: Free fall straight down the face of a tenement, fire escapes and water towers rushing past, still behind his head, wind ripping his jacket.
4-6s: Mid-fall he snaps the pistol forward and fires. The claw rockets out, bites a building ledge in a burst of sparks, the cable snaps taut and yanks him into a swing.
6-9s: Low pendulum swing just above the street, the camera tracking tight beside him, graffiti walls and steam streaking past.
9-11s: He releases into a front flip directly over the camera; the camera rushes forward looking up and passes between his legs.
11-13s: Upside down mid-flip, close on his visor reflecting neon. He fires a second line; the claw clamps onto a steel girder of the elevated subway.
13-16s: He slingshots onto the roof of a speeding graffiti-covered subway train, slides along it in a crouch, sparks spraying, the camera running alongside.
16-18s: He launches off the train, fires a final line straight up and gets yanked up the side of a tenement past fire escapes.
18-20s: He crests the roof edge and slams into a crouched landing on the tar roof, the cable and claw snapping back into the pistol.

No morphing limbs, no extra characters, no text. Sound: a gritty East Coast boom-bap beat with dusty drums and hard snares driving the cuts, plus wind rush, cable zip and clank, subway screech and roar.
```
