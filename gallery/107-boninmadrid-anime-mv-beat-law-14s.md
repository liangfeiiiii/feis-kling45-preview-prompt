# 107｜动漫 MV 副歌卡点，TIMING LAW 逐拍落点 14 秒（@BoninMadrid）

![首帧](../assets/gallery/107-boninmadrid-anime-mv-beat-law-14s-firstframe.jpg)

- **原作者**：Bon（[@BoninMadrid](https://x.com/BoninMadrid)）
- **原帖与视频直达**：[https://x.com/BoninMadrid/status/2135356317141229732](https://x.com/BoninMadrid/status/2135356317141229732)（长文章，内嵌 40.5 秒上下对比视频）
- **作者公开提示词的帖子**：同上长文章附录 "Appendix: the full chorus prompt (14 seconds, 151 BPM, one first-frame image)"
- **热度**：1 赞 / 75 查看（2026-12-22 21:18 FxTwitter 核查，20:46 发布）
- **模型与规格**：Kling 4.5（作者只写 Kling 4.5，未写 Preview；Claude Opus 5.6 负责歌词、BPM 换算、剪辑与放大）· 附录提示词为 14 秒副歌段、151 BPM、单首帧图；全片 40 秒由 9 段 Kling 素材拼剪，作者只公开副歌段完整提示词，其余段落未逐一公开
- **核心标签**：`音乐卡点` · `TIMING LAW` · `逐拍HIT落点` · `背景当舞伴` · `手绘2D MV`

> 出处说明：作者在长文章附录完整公开副歌段提示词，下方逐字嵌入，未删改（FxTwitter 长文原文核对，8386 字符）。原帖无付费合作标注，无 IP 参考，原创角色与原创歌曲。文章另公开了 BPM 分析、歌词上屏和听审复查三段辅助提示词，未收进下方，需要可回原帖看。封面取成片约 16 秒上半屏（Raw Kling 4.5）裁 4:3，首帧取同帧原生竖屏比例，已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **TIMING LAW：写落点，不写起点**
   全文最值钱的一段。写"2.4 秒她交叉双臂"，模型从 2.4 秒才开始动，观众看到的是慢半拍；正确写法是 HIT 时刻姿势已经完全展开并停死，蓄力永远在 HIT 之前。卡点类提示词的通病就在这里。
2. **每个 HIT 的构造写死**
   反向 squash 3 张、smear 1 张、HIT 定格、overshoot 1 张、然后姿势锁死只让头发袖子甩过去。把一拍的动画规律写成固定配方，逐镜只填动作内容。
3. **背景是舞伴，每镜单独写 BACKGROUND**
   初版背景只写了"黑底粉色霓虹线"，结果背景是死的。改版后每镜给背景自己的动作：巨型霓虹 X 同步砸下、颜色在一张画里切换、三层景深同时动。MV 类画面一半的能量在背景。
4. **歌词颜色即画面颜色**
   唱到 red 全屏红、blue 全屏蓝、yellow 全屏黄，且约束段写死只有背景变色，头发皮肤衣服颜色不变。歌词和画面绑定，又不把角色染花。
5. **先锁歌，再想画面**
   流程顺序是定歌→测 BPM 和第一拍落点→把每句歌词换算成时间/主色/动作/背景效果的 beat sheet→再写提示词。151 BPM 一拍约 0.4 秒，所有时间码都是拍的整数倍。
6. **同首帧多 take 拼剪**
   副歌前半跑了 4 次没有一条全程能用，最后拼两条的最好段落。因为每条都从同一首帧出发，角色和颜色对得上。480p 先跑、最后放大，不重跑高清（重跑就是另一条片子）。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/BoninMadrid/status/2135356317141229732](https://x.com/BoninMadrid/status/2135356317141229732)（长文章附录）

```text
SCENE CONTEXT
14-second hand-drawn 2D anime music video, the explosive first chorus of a hyper-cute denpa pop song at 151 BPM. The one idea: a mascot girl who is always skipped bursts out of her heart-shaped window and hijacks the whole screen, and every hit of her body repaints the world. Exactly one character. Tone: bratty, explosive, adorable.

CHARACTER
The young woman of the first frame, identical in every shot: chin-length fluffy lemon-yellow hair with sky-blue tips and one curled ahoge; one pink and one blue star clip on the left side of her hair; hot pink eyes; a purple star earring; oversized white hoodie with mint, pink, yellow and violet colour blocks and a pink hood lining; pink SHORTS with two separate legs under a ruffled hoodie hem; white, mint and pink striped knee socks; WHITE chunky platform sneakers with pink laces and one pink sole stripe. The hoodie zip carries a plain round silver puller only.

TIMING LAW
The beat is 0.4 seconds. Every time marked HIT is the drawing where the pose is already at full extension and stops dead. The wind-up always comes BEFORE the hit, never on it. Each hit is built like this: a squash pulling the opposite way for 3 drawings, one smear drawing, the full-extension pose slammed on the HIT, a 1-drawing overshoot, then the pose is held rock-solid while only hair, sleeves, hood strings and earring whip past and settle. Every cut lands on a hit: the first drawing after the cut is already the finished hit pose, arm fully extended. Background colours change on the hit, in one single drawing.

CAMERA
The camera dances with her: a hard jolt of the frame on every HIT, crash zooms that stop dead, whip pans that overshoot and snap back. The camera always stays at her eye level or slightly above it, looking level or gently down. Framing is from the knees up or closer. Strong foreshortening comes from her hands reaching at the lens.

BACKGROUND EFFECTS
The background is her dance partner and hits as hard as she does. Three layers at all times: huge bold graphic shapes behind her, mid-size objects flying around her, a few big out-of-frame pieces whipping past close to the lens. Every HIT triggers one big burst that reaches full size on the hit, then settles before the next one. Effects are hand-drawn: flat colour, ink edges, hot white cores, neon glow. Her face and the outline of her pose always stay clear, with the bursts opening outward from behind her.

SHOTS
0.0-0.8s | First frame, pastel pink grid. Slow creeping push-in. She pulls her reaching hand back, sinks behind the edge of the heart and coils like a spring, cheeks puffed, one eyebrow up, a wicked little grin. At 0.7s everything freezes. BACKGROUND: small glass hearts float up slowly; in the freeze every one of them hangs still and the picture dims for a breath.
0.8-2.4s | HIT 0.8s: she EXPLODES out of the heart straight at the lens, open palm filling half the frame; the heart frame shatters outward, the gingham ribbons at the top and bottom rip off and fly away, pink glass flies past the camera, and the world flips to solid black with one giant glowing neon pink heart outline behind her. HIT 1.6s: the camera is thrown back to an eye-level waist-up shot as she punches one fist to the sky, mouth wide open singing; a ring of pink shards bursts outward behind her. BACKGROUND: concentric neon pink hearts fire outward from behind her like a shockwave tunnel racing at the lens, one new ring per beat; hot pink lightning cracks across the black; glass shards spin past in the near foreground, big and sharp.
2.4-4.0s | Medium close-up, black and neon pink. HIT 2.4s: both forearms slam into a big X in front of her chest, brows down, cheeks puffed, she shouts "Dame!". She rips the arms wide open. HIT 3.2s: the X slams again, harder, her head whips to the other side, eyes squeezed shut, "Dame!", and the whole frame jolts. BACKGROUND: on each X a giant glowing neon X slams in behind her at the same instant and splits the black open; blank pop-up windows with heart icons burst open around her and shatter as she shouts; pixel blocks glitch sideways for two drawings.
4.0-5.6s | The world snaps to a hard diagonal split of cyan and red. Extreme close-up of the white platform sneakers only, seen from the side at ankle height; the top edge of the frame cuts across the striped socks below the knee for the whole shot. Four stomps, each squashing the sole and kicking up cartoon stars: HIT 4.0s right foot, HIT 4.4s left foot, HIT 4.8s right foot, HIT 5.2s both feet together. BACKGROUND: every stomp sends a thick comic shockwave ring along the ground and throws up a fountain of candy stars and chunky pixel cubes; the cyan and red halves swap sides on every stomp.
5.6-7.2s | Cyan and red, eye-level, framed from the hips up, she fills the frame, the camera whips a quarter circle around her. Her whole torso drives the arms, hips kicking the opposite way: HIT 5.6s arms thrown left, HIT 6.0s thrown right, HIT 6.4s left and higher, HIT 6.8s right and highest. Big open-mouthed laugh. BACKGROUND: thick ribbons of liquid colour trail from her sleeves and slash across the whole frame, left, right, left, right; three flat colour after-images of her pose, cyan, red and white, lag behind her; halftone dots pulse.
7.2-9.5s | Medium close-up, three jabs at the lens, one colour each, a crash zoom closer on every jab. HIT 7.2s: index finger stabs at the lens, solid RED, cocky smirk, "Aka!". HIT 8.0s: the other hand stabs, solid BLUE, tongue out, "Ao!". HIT 8.8s: both index fingers stab, solid YELLOW, brows high, "Kiiro!". BACKGROUND: on each jab the whole flat colour behind her switches in one single drawing while her face, hair and clothes stay perfectly clean; bold speed lines converge on her face; giant cherries on red, giant water drops on blue, giant lemons and lightning bolts on yellow tumble past at different depths.
9.5-10.3s | HIT 9.5s: still on yellow, extreme close-up, a finger heart pops up beside her cheek and she winks with one corner of her mouth raised. Hold. BACKGROUND: a glossy pink heart pops from her fingers, swells and bursts into sparkles; sunburst rays rotate slowly behind her.
10.3-11.9s | The world snaps to solid vivid violet with huge saturated yellow stars. Eye-level, framed from the waist up. She bounces up and down like a spring: HIT 10.3s both fists punched up. HIT 10.7s she drops low into frame, cheeks puffed, fists under her chin. HIT 11.1s springs up again, higher, arms flung wide. HIT 11.5s one palm slaps flat against the lens. BACKGROUND: the giant yellow stars bounce and squash with her, a kaleidoscope of hearts, stars and candy opens and folds behind her on every beat; the palm slap cracks the lens like glass, with rainbow edges.
11.9-14.0s | Same waist-up framing. She whips through one fast full spin, the smear lasting only two drawings, her face readable on both sides of it. HIT 13.1s: she stops dead with both arms flung wide, fingers stretched past the edges of the frame, chest-up, huge open-mouthed grin straight into the lens. Held to 14.0s; only hair and hood strings settle. BACKGROUND: her spin pulls every shape into a glowing whirlpool of colour; on the HIT it all explodes outward as fireworks of stars, hearts, ribbons and confetti in every colour of the chorus, then the confetti drifts through the hold.

ACTING
Her face changes on every hit and never goes blank: scheming, exploding with joy, furious pout, laughing, cocky, teasing, winking, triumphant. She sings all the way through, mouth shapes big and clear.

PHYSICS
The body is springy and has weight: shoulders lead, hands arrive last. The oversized sleeves and hood lag two drawings behind and snap through.

STYLE
Hand-drawn 2D anime, delicate clean line art, glossy two-tone cel shading, flat graphic-collage backgrounds in big solid colour shapes that fill the picture right to all four edges. The pink gingham ribbons and the pale grid belong to the opening 0.8 seconds only. Dancing on twos, hits on ones, bold smears, strong silhouettes. Normal speed throughout; stillness is a held drawing.

CONSTRAINTS
Only the background changes colour: her hair, skin and clothes keep exactly the same colours on every background. Same face, star clips and outfit from first drawing to last; well-drawn hands with five fingers. Hard cuts only. No on-screen text, no subtitles, no background music.
```
