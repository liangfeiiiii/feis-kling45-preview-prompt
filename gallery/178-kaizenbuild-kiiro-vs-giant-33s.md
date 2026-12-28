# 178｜小个子 KIIRO 全力打不展开双臂的巨人 33 秒（@kaizenbuild）

![首帧](../assets/gallery/178-kaizenbuild-kiiro-vs-giant-33s-firstframe.jpg)

- **原作者**：Kaizen（[@kaizenbuild](https://x.com/kaizenbuild)）
- **原帖与视频直达**：[https://x.com/kaizenbuild/status/2137534916518723723](https://x.com/kaizenbuild/status/2137534916518723723)（2026-12-28 21:03 发布，原创角色 KIIRO 对 SSJ4 Goku 造型的巨人）
- **作者公开提示词的帖子**：[https://x.com/kaizenbuild/status/2137587721178681489](https://x.com/kaizenbuild/status/2137587721178681489)（2026-12-29 00:33 作者自回复补发制作说明与完整提示词）
- **热度**：原帖 3 赞 / 235 查看 / 1 回复；提示词自回复 0 赞 / 80 查看（约 01:37 接口核查）
- **模型与规格**：作者自述 Kling 4.5 图生视频、34 秒、precision mode（未写 Preview），首帧由 OpenAI API 生成，成片在本机显卡放大并加颗粒；成片 32.8 秒、1080×1920、24fps，与提示词写的 34 秒对不齐，已注明
- **核心标签**：`解剖学罗盘` · `防镜像锁` · `身份锁` · `单首帧资产映射` · `音频逐秒表`

> 出处说明：作者在自回复完整公开英文提示词，下方逐字嵌入「Here is the exact prompt:」之后全文（13283 字符），自回复开头的制作说明原文附在提示词前一并保留。原帖未见付费合作标注。IP 参考已注明：原帖自述让自有角色 @kiirospark 对战 SSJ4 Goku，提示词内巨人造型与台词涉及《龙珠》Broly，属 IP 擦边参考。封面取成片 10 秒近身出拳帧裁 4:3，首帧取 0.5 秒红峡谷对峙帧原生 9:16，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。与 gallery 55 同作者不同作。

---

## 一、为什么这条值得收（可复用心法）

1. **先给一句话梗概，再锁一切**
   SUMMARY 一句讲完因果：所有攻击落空都是陷阱，陷阱逼巨人展开一条臂，那条臂一拳定胜负。后面一万多字全是为这一句服务的约束，模型不容易跑题。
2. **用脸上一个 X 标记当左右罗盘**
   左右方向不靠画面左右，靠角色解剖学左右，并用额头 X 标记锚定。每一击跨镜保持同侧同肢体，专门防镜像翻转和拳变脚，这是打斗长片最常见的翻车点。
3. **角色一致性拆到部件级**
   头冠是一个整体不弯不散、背部纯黄无标记、眼睛不发光、比例 2.6 头身、巨人尺度以腰带为标尺。每个部件单独一段，改哪处只动哪段。
4. **特效有出生和死亡时间**
   光球 8.8 秒前不存在、停在出生位置、爆炸后消失；头冠电弧只贴表面、长度不超过一根尖刺。特效写成状态机，比写「华丽特效」可控。
5. **音频逐秒排表，台词只有四句**
   太鼓、铜管、静默、心跳、爆炸各有时间点，音乐只在写明处出现。27.8 秒后揭晓「偷零食」的反转靠静默铺垫，笑点和打斗共用一条时间轴。
6. **结尾 CONSTRAINTS 只留不可违反项**
   没有一击打中巨人、双臂到爆炸前不展开、只有一次爆炸。把全片的硬规则收在最后一段，前面放开写镜头。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/kaizenbuild/status/2137587721178681489](https://x.com/kaizenbuild/status/2137587721178681489)

自回复制作说明原文：

```text
How I made it:

1. I generated the opening frame through the OpenAI API.
2. I ran it through Kling 4.5 (image-to-video, 34s, precision mode) with the exact prompt below.
3. I upscaled the clip on my own graphics card and added grain.
Here is the exact prompt:
```

完整提示词原文：

```text
34-second 2D anime martial fight, 9:16, 24 fps.

[ASSET MAPPING]
Image1 is the exact first frame and the whole framing of the opening shot. Take from it both character designs, the ink line, the colors and the sunset light for the entire clip.

SUMMARY: KIIRO throws everything at a giant who will not unfold his arms; every miss was a trap, the trap opens one arm, and that arm beats him.

IDENTITY LOCK:
Exactly one KIIRO.
Exactly one giant.
Exactly one sleeping rival, seen only from 27.8s to 30.6s.
No character ever duplicates, splits, or generates an additional body.

KIIRO BASE: compact stocky hero strictly matching Image1: about 2.6 heads tall with short sturdy legs in every single ground and aerial shot (open yellow bomber jacket over a white T-shirt with a round black patch on the left chest, black cargo pants with a yellow side stripe, chunky black-and-white sneakers with yellow laces). Both amber eyes stay clearly visible, symmetrical, and non-emissive whenever his face is seen. No ears. His single small black X mark sits exclusively on his forehead strictly above his own left eye (off-center on the left side of his forehead, never centered in the middle of the forehead), tracking accurately through every head turn. His yellow bomber jacket back stays 100% plain solid yellow, with zero symbols or markings on the back.

CREST: His head and crest are one solid, opaque, matte golden-yellow shape, non-emissive, with no halo, bloom, or aura, keeping exactly the same outline the whole time. The crest is one full shape at the exact scale shown in the front view of Image1: its spikes, the central zigzag and the parts that frame his face stay inside its black outline, never in the air. When he moves, the whole crest moves as one single block with his head; wind and speed never bend, split, or detach any part of it. His emotion never changes its size, color, or outline.

CREST ELECTRICITY: In every shot where KIIRO is visible, front or back, fine white electric discharges with a thin pale-blue edge live on his crest, hugging its surface and spikes, each no longer than one spike is wide. Each is born and dies, never all at once: a few are always visible. In combat there are more of them, never longer ones. None on his forehead, X mark, eyes, face or body.

ANATOMICAL COMPASS & PER-STRIKE CONTINUITY (ANTI-MIRROR & LIMB-TYPE LOCK): All left/right directions refer strictly to character-anatomical left/right (anchored on KIIRO's black X mark, which is ALWAYS on KIIRO's own LEFT side: LEFT arm/leg = same side as the X mark; RIGHT arm/leg = opposite side from the X mark). EVERY single strike cut across consecutive shots keeps BOTH the exact same anatomical side AND the exact same limb type from wind-up to the end of its path, which is empty air for every KIIRO strike and the lens for the giant's RIGHT fist: a cocked RIGHT fist stays that same RIGHT fist (never morphing into a kick); a chambered leg stays that same leg.

GIANT: as in Image1: wild black mane, golden eyes, crimson fur on arms, shoulders and back, bare chest, navy wristbands, cream sash, navy trousers, dark boots, red tail. Always calm.
SCALE: the opening shot keeps the sizes of Image1. Afterwards, on the ground and in the air, the top of KIIRO's crest reaches the giant's cream sash.
ORBS: small solid orbs of yellow-white light, the size of KIIRO's fist, with no sparks. None before 8.8s; each stays where it was born until 19.7s; none after the explosion.

WORLD & LIGHT: hand-drawn 2D anime, crisp black ink lines, two-tone cel shadows, clean flat colors. One place: a red canyon of dry broken slabs, a mesa pierced by a round hole, violet and orange sunset, one low sun. Crest and orbs always read against violet sky or shadow, never against the sun disc.
TONE: SERIOUS, INTENSE. Every strike is fast, precise and genuinely dangerous. Faces stay focused and fierce, eyes locked. No playful poses, no teasing.
ACTING & FACIAL LIFE: sharp eyelid squints, active eye contact, quick blinks, visible breathing; clothing snaps with air inertia.
MARTIAL WEIGHT: explosive dashes, real weight, knee compression on hard landings.
SHOT RHYTHM: hard cuts only, at the written times. Slow motion exists only from 13.4s to 14.6s.

0-3s: WIDE SHOT, 24mm, low angle, locked camera, exactly the framing of Image1. Until 1s nothing moves except the first tiny discharges being born on KIIRO's crest, drawn slightly thicker here. He stands still, hands in his pockets; the giant towers behind him, two fingers of his right hand on his forehead. At 1.4s the giant's whole body snaps into long ragged vertical streaks of his own colors, closes into one thin vertical line and is gone: empty sky. At 1.8s the line drops back, widens into streaks and pulls together into him, same pose. At 2.1s he streaks away again. At 2.5s he slams back, whole and solid, and stays; dust bursts from his boots. The discharges jump at each return. Only KIIRO's eyes move, searching.

3-5s: Hard cut. CLOSE-UP, 85mm, KIIRO's eye level, slow push-in, face and whole crest in frame. The giant's shadow slides down over his face. His pupils tighten, his breath stops, lively discharges run over the shaded spikes. The voice comes from behind him, off-screen; KIIRO's lips stay closed. At 4.7s his head starts to turn toward it, and the cut falls inside the gesture.

5-7.4s: Hard cut. MEDIUM-WIDE SHOT, 35mm, slightly low, from behind KIIRO's left shoulder, slow push-in. KIIRO is large on the right, seen from behind, crest against violet sky. A few steps deeper on the left, the giant, full figure, lowers his hand, folds his arms across his chest, looks down at him and speaks, lips in sync. KIIRO pulls both hands out of his pockets and clenches them. From 6.9s both hold still; only the discharges move.

7.4-8.8s: Same shot, WIDE, 24mm, low, the camera now tracking forward at his back. KIIRO's RIGHT foot drives down, the slab splits under it, and he bursts away from us, straight at the giant. A ribbon of red dust unrolls back toward the lens. He leaps to the height of the giant's face, jacket snapping.

8.8-10.8s: Hard cut, already in flight. MEDIUM SHOT, 35mm, tracking forward behind KIIRO, who is on the right. The giant glides backward ahead of us on the left, upright, arms folded, eyes locked on his. KIIRO's RIGHT fist drives at his face: the giant tilts his head, the fist meets empty air. KIIRO's LEFT fist drives at his chest: the giant turns one shoulder, empty air again. In front of each stopped fist the air is crushed flat, a thin ring tightens, and a white point swells into an orb that stays hanging there. Discharges strong and numerous.

10.8-12s: Hard cut. OVER-THE-SHOULDER SHOT, 18mm, from behind the giant's right shoulder, his dark mane filling the left edge. Z-axis rush into the lens: KIIRO flies straight at us, teeth gritted, black X visible, crest against violet cloud. His mouth snaps open in a shout as his RIGHT fist launches, swells until it grazes the lens and slides past beside the mane, touching nothing. An orb is born very close to us, at the frame edge.

12-13.4s: Hard cut. FULL SIDE VIEW, 35mm, at the giant's chest height, lateral tracking, both bodies whole in the air. KIIRO, on the right, turned toward screen-left, throws a storm of punches and kicks drawn as curved ink smears; the giant, arms folded, slips between them with tiny sharp moves. Every miss leaves its orb, lighting up in a chain. The last blow, a LEFT kick, cuts through nothing, and the giant slides out of frame on the left.

13.4-15s: Same shot, closing to MEDIUM, 85mm, at his level, slow push-in. Extreme slow motion: KIIRO hangs alone in the sky, LEFT leg still stretched out, sweating, mouth open, eyes wide: he has missed everything. The discharges crawl slowly over his crest. Behind him, only vague blurred glows. At 14.6s SUDDEN RETURN TO FULL SPEED: gravity takes him and he drops hard.

15-16.8s: Hard cut. WIDE SHOT, 24mm, ground level, locked camera. KIIRO lands on the right, knees compressing, skids half a meter and steadies, three-quarter view, turned toward screen-left, black X visible, discharges calm. Deeper on the left the giant stands, arms folded. Between them, around them and right up to the lens, dozens of orbs hang motionless at every depth, the nearest ones looking enormous, gilding the rock and the crimson fur.

16.8-17.8s: Hard cut. EXTREME CLOSE-UP, 85mm, locked camera, on the giant's golden eyes under the black mane, the orbs reflected in them. His eyes move from one light to the next, then narrow: he has understood.

17.8-20.2s: Hard cut. MEDIUM SHOT, 50mm, KIIRO's chest height, locked camera. KIIRO faces us, calm, whole crest in frame, orbs hanging behind him. He raises his RIGHT hand, open, below his chin, so his eyes, black X and crest stay clear, and holds it; only a few restrained discharges. At 19.7s the hand snaps shut into a fist and the discharges surge. The orbs tremble, stretch into comets with long curved trails and rush at us, grazing the lens on both sides of him, never crossing his face.

20.2-22.4s: Hard cut on the same momentum. WIDE SHOT, 24mm, low angle, locked camera, the giant full figure, arms folded. Comets spiral in from every side and close around him as a sphere. At 20.8s it explodes at once: one single impact frame, black ink silhouette on pure white. Then a fireball swells and swallows him. The blast races along the ground toward us at full speed, heaving up the rock slabs row after row, the farthest first, the nearest last, the frame shaking harder and harder. A wall of red dust rolls right behind it and covers the lens only at about 22s.

22.4-24s: Hard cut. CLOSE-UP, 85mm, eye level, slow push-in. KIIRO in three-quarter view, turned toward screen-left, black X visible. The blast reaches him: a golden glow sweeps his face, his jacket whips, grit flies past, his crest does not bend. Panting, he stares into the dust, hope opening in his eyes. Then his pupils tighten and his breath stops; the discharges weaken to a few faint ones, never gone.

24-25.6s: Hard cut. MEDIUM SHOT, 50mm, low angle, slow push-in on the red dust. Two golden eyes light up inside it. It parts: the giant's left arm is still folded against his chest, but his RIGHT arm has opened, palm toward us, a thin grey wisp rising from it. He looks straight at us. His fingers close one by one into a fist.

25.6-27.8s: Same shot, now WIDE, 24mm, low angle, locked camera. His boot crushes the rock, his hips turn, his RIGHT fist draws far back behind his head, elbow high. From 26.3s to 27.1s he holds at full stretch; only dust drifts and the fist tightens. Then he releases everything: hips, shoulders, and the same RIGHT fist whips into the lens, stretched by ink smears, until it fills the frame. At 27.5s the screen is solid black and stays black.

27.8-30.6s: Hard cut from black. WIDE SHOT, 24mm, extreme low angle from the ground where KIIRO lies, locked camera. The giant stands on top of the intact pierced mesa, first stars above him, the sleeping rival across his shoulders: a huge muscular man with spiky lime-green hair, white baggy pants, red sash and gold wristbands, one heavy arm swinging. The giant lowers his head and eyes toward KIIRO, just below the lens, and speaks, deadly serious, no smile.

30.6-34s: Hard cut. MEDIUM CLOSE-UP, 50mm, ground level, locked camera, whole crest in frame. KIIRO is propped on one elbow at the bottom of a hollow, dust on his cheek and jacket, crest in shadow, one or two minuscule discharges still clinging to its root. He raises his eyes to the giant, just above the lens, and speaks, worn out, lips in sync. From 31.6s new discharges are born around them and spread spike by spike over the whole crest until the last frame. His RIGHT fist tightens on the sand, his chest still heaving.

AUDIO: Music, only where written: big taikos, dark heroic orchestral brass, one short returning motif. Thin irregular electric crackle from KIIRO's crest in all his shots. Only four spoken lines. Deep thud, air claps. 3.0s: low held note, slow distant taiko, very quiet. 3.5s, giant off-screen, deep, cold, slow, name said BRO-lee: "Broly was mine." 5.7s, same giant, calm contempt: "You'll pay, Kiiro." 6.9s: music stops dead, crackle only. 7.4s: fast steady taikos, air whooshes, glass pings, no impact sounds. 10.8s: brass enters, rising; KIIRO's wordless effort cry. 13.4s: music stops dead, muffled wind, one breath, landing, glassy hum, then silence, one heartbeat. 19.7s: taiko roll, comet whooshes. 20.8s: one deep explosion, full brass motif, stone rumble rolling closer. 22.4s: all stops dead; KIIRO's ragged breath, faint crackle, knuckles creak, boot on rock. 26.3-27.1s: total silence. 27.5s: one huge low impact. 27.8s: wind, slow low brass motif, very quiet, gone by 30.6s. 28.3s, same giant, deadly serious: "Never steal my snack again." 30.7s, KIIRO, flat, dry, tired, not deep: "I'll train harder... until I beat you." No music, crackle rising to the end. No subtitles.

CONSTRAINTS: No blow ever touches the giant. His arms stay folded from 7s until the explosion; then only his RIGHT arm opens. One explosion only, no flicker. The streak teleportation exists only in the opening shot. No glowing crest, no aura, no dissolves, no added text, no watermark.
```
