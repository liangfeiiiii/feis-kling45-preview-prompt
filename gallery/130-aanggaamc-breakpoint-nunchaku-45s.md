# 130｜BREAKPOINT II 双节棍一对十二，屋顶停车场 45 秒段（@aanggaamc）

![首帧](../assets/gallery/130-aanggaamc-breakpoint-nunchaku-45s-firstframe.jpg)

- **原作者**：aanggaamc（[@aanggaamc](https://x.com/aanggaamc)）
- **原帖与视频直达**：[https://x.com/aanggaamc/status/2136503548196360395](https://x.com/aanggaamc/status/2136503548196360395)
- **作者公开提示词的帖子**：[https://x.com/aanggaamc/status/2136503555720941573](https://x.com/aanggaamc/status/2136503555720941573)（原帖自回复）
- **热度**：原帖 6 赞 / 191 查看（2026-12-26 约 01:30 FxTwitter 核查，原帖 2026-12-26 00:45 发布）
- **模型与规格**：Seedance 2.6 × Kling 4.5 Preview，经 PixVerse 平台（原帖明写，成片带 PixVerse 水印）；成片 137.4 秒、横屏 16:9；公开提示词是其中一段 45 秒 act（act 编号被作者以 xxx 遮掩），不是 137 秒全片的全部提示词，全文 11220 字符
- **核心标签**：`参考板锁定` · `武器接触锁` · `一对十二` · `逐段动作编排` · `无BGM纯音效`

> 出处说明：原帖标题 BREAKPOINT II — UNCHAINED，武术流派罗列（Nunchaku Kobudo、截拳道、咏春、跆拳道、班卡西拉、卡波耶拉、武术）为风格参考，无知名 IP；带 #pixversecpp 标签，疑似 PixVerse 创作者计划，原帖无付费合作标注。提示词依赖一张复合参考板（主角/双节棍/起始帧三区），参考图在作者另一条自回复，条目首帧取成片约 0.5 秒帧、封面取约 20 秒停车场混战帧裁 4:3。图片 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **参考板分工写死，起始帧单独占一区**
   左上锁主角身份、右上锁武器形制，下方整幅是电影起始帧。提示词明说只从下方起始帧开始、绝不动画参考板本身，防模型把拼图板当画面播出来，这是多图参考最常见的翻车点。
2. **武器接触锁：每一击必须真打中**
   全文最核心的一段。每次挥击都要在同一镜头里呈现完整轨迹、棍身接触、物理回弹和对方反应，自由端必须真的够到人。专门治打斗生成里武器隔空乱舞、对方无缘无故倒地的毛病。
3. **比例先定，流派才有落点**
   80% 双节棍、15% 辅助武术、5% 摔投空翻先写死，再罗列流派名。没有比例，流派清单只是堆词；有了比例，模型知道每一秒该以什么为主。
4. **十二个敌人写成持续压力，不是轮流送**
   多方向同时进攻、独立恢复、持续追击，负面清单里再禁 idle opponents、waiting turns。群战最容易生成成排队挨打，这条从正反两面堵。
5. **音效拟声词写进分镜，台词只有两句**
   TAK-TAK-KRAAAK 这类拟声直接嵌在动作段里，音频段定 SFX only、无 BGM，两句日语台词分别放在 10–15 秒和终局。声音节奏和打击节奏绑在一起，不靠后期配。
6. **终局只给一次子弹时间**
   全片唯一 0.35 秒 bullet-time 留给最后一击，配四帧定格和音频真空。慢动作越省，终局那一下越重；前面全程高速，靠两到四帧的接触定格打点。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/aanggaamc/status/2136503555720941573](https://x.com/aanggaamc/status/2136503555720941573)

```text
Kling 4.5 preview  act//xxx xx- 

BREAKPOINT II — 双節棍
45 SEC | 16:9 | EXTREME TECHNICAL NUNCHAKU COMBAT
MASTER REFERENCE LOCK
@{{Image 1}} — SINGLE COMPOSITE MASTER REFERENCE BOARD.

TOP LEFT PANEL — Absolute protagonist identity. Preserve exact facial features, wet wild black hair, muscular scarred physique, black hand wraps, distressed black pants and bare feet.

TOP RIGHT PANEL — Absolute nunchaku property reference. Preserve exact black hardwood handles, material textures, metal connectors, chain length and mechanical proportions. Exactly one nunchaku throughout.

BOTTOM FULL-WIDTH PANEL — Exact cinematic starting frame, rooftop parking environment, protagonist positioning, enemy distribution, lighting, architectural geography and color grading.

Begin exclusively from the bottom panel as a full-screen cinematic sequence. Extend the environment naturally to fill 16:9 without stretching the composition.

Never animate the reference board. No visible panel divisions, white backgrounds, character sheets or split screens.
MASTER COMBAT DIRECTION
EXTREMELY FAST, AGGRESSIVE, TECHNICALLY COMPLEX, CONTINUOUS NUNCHAKU MARTIAL ARTS CHOREOGRAPHY.

Twelve aggressive adult underground fighters simultaneously attack from multiple directions. Overlapping attacks, immediate counterattacks, independent recovery and relentless pursuit.

The protagonist remains extraordinarily calm. Relaxed shoulders, emotionless expression, controlled breathing, sharp observational eyes. Increasingly explosive movement without exaggerated facial aggression.

Nunchaku Kobudo × Jeet Kune Do × Wushu × Taekwondo × Pencak Silat × Capoeira × Martial Arts Tricking.

80% nunchaku combat, 15% complementary martial arts, 5% explosive throws and acrobatics.
ABSOLUTE WEAPON CONTACT LOCK
Every offensive nunchaku swing must visibly connect with an opponent.

Show the complete weapon trajectory, visible handle contact, physical recoil, responsive chain movement and corresponding stunt reaction within the same continuous shot.

The free handle must physically reach the receiving opponent. Maintain realistic distance and consistent weapon length.

Every rotation serves the choreography. No decorative spinning. No empty offensive swings. No disconnected reactions.
[00:00–00:05] — ZERO WARNING
Immediate continuation from the bottom reference panel.

An opponent already lunges into the foreground.

The protagonist narrowly slips sideways and instantly unleashes a rapid sequence of connected nunchaku strikes.

First contact.

Immediate rebound.

Second contact.

Rapid hand exchange.

Reverse rotational contact against another advancing fighter.

TAK-TAK-TAK-KRAAAK!

He ducks beneath a horizontal punch, rotates through a compact elbow and immediately reconnects with the nunchaku.

TWO-FRAME CONTACT FREEZE.

The opponent crashes across a parked sedan, violently denting its hood.

Camera accelerates alongside the moving weapon, pulls outward during contact and immediately swings toward another incoming attacker.
[00:05–00:10] — MULTIDIRECTIONAL RHYTHM
Three opponents converge simultaneously.

Continuous alternating nunchaku combinations with distinct physical contacts against different opponents.

The protagonist shifts between rapid triangular footwork and deep evasive movements.

Behind-the-back exchange.

Double connected weapon combination.

Switching roundhouse kick.

Immediate returning nunchaku impact.

An attacker attempts to counter before recovering his balance.

The protagonist calmly leans backward, allowing the punch to narrowly miss, then immediately resumes his weapon combination.

TAKATAKATAK — BOOM!

The opponent crashes against a steel parking barrier.

Camera performs a tight 120-degree accelerating orbit before dropping into ground-level pursuit through splashing puddles.
[00:10–00:15] — BLIND-SIDE PRESSURE
Two attackers emerge from between parked vehicles while another charges from behind.

The protagonist changes direction without interrupting his weapon momentum.

Rapid reverse-grip transition, consecutive connected weapon impacts and a jumping switch kick.

He lands directly beneath another incoming attack.

A compact rotational throw sends one fighter crashing across the wet pavement.

KRAAAAM!

Water erupts outward.

The protagonist immediately rises into another nunchaku combination against the approaching heavyweight.

[JP — quietly irritated]

「……きりがないな。」

Camera dives alongside the falling opponent, transitions through an overhead angle and rapidly descends toward the next visible weapon collision.
[00:15–00:20] — TECHNICAL OVERDRIVE
Four fighters aggressively compress the available space around him.

The protagonist accelerates.

Alternating weapon contacts.

Shoulder rebound.

Instant hand exchange.

Reverse rotational contact.

Independent double kicking combination.

Returning nunchaku impact.

Every movement flows through uninterrupted centrifugal momentum.

Camera performs a rapid figure-eight pursuit between the fighters, maintaining a clear view of the weapon and receiving opponents.

BAM-BAM — TAKATAKATAK!

Three-frame contact freeze.

A fighter crashes sideways into a parked vehicle.

The door folds inward. Side windows fracture. Accumulated rainwater erupts from the roof.

The protagonist continues attacking before the glass reaches the ground.
[00:20–00:26] — RELENTLESS PURSUIT
The heavyweight aggressively advances through the destruction.

The protagonist evades consecutive swinging punches through minimal head movement and precise angular footwork.

Rapid nunchaku combinations repeatedly interrupt the heavyweight's forward momentum.

The heavyweight remains active, immediately attempting another counterattack.

The protagonist transitions into a spinning elbow, airborne turning kick and another explosive weapon combination.

TAK-TAK-KRAK — DDUUARRR!

The heavyweight crashes against a concrete pillar, releasing fractured plaster and accumulated dust.

Another fighter attacks through the dust cloud.

Instant weapon exchange.

Visible reverse contact.

Camera slingshots around the pillar, briefly revealing the protagonist's completely composed expression before tracking the next collision.
[00:26–00:32] — INVERTED COMBAT
Three opponents pursue him through the narrow passage between vehicles.

The protagonist rebounds from a structural pillar into a horizontal airborne kick.

He lands into an extremely low evasive movement.

Immediately transitions through a one-handed cartwheel while maintaining secure nunchaku control with his opposite hand.

Two consecutive aerial kick contacts.

The camera partially rolls with his inverted movement.

Upon landing, he immediately releases another rapid sequence of connected nunchaku strikes.

TAKATAKATAK — KRAAAK!

One opponent crashes through a parking payment booth.

Glass fractures, aluminum panels collapse and fragments scatter across the rooftop.

Camera races through the falling debris and reconnects with the protagonist's movement.
[00:32–00:38] — MAXIMUM VELOCITY
Previously fallen fighters recover and charge simultaneously.

The protagonist exhales quietly.

Maximum acceleration begins.

A relentless sequence of multidirectional nunchaku contacts, rapid alternating hand exchanges, compact elbows, reverse spinning kicks and uninterrupted weapon rebounds.

Every opponent reacts independently.

TAK-TAK-TAK-TAK!

Two-frame freeze.

BAM! BAM! KRAAAK!

Sudden vertical top-down tracking shot.

The protagonist moves continuously through the surrounding formation.

Camera spirals downward into close lateral pursuit, following each weapon collision before accelerating toward the next opponent.

A fighter crashes onto a parked vehicle. Its suspension violently compresses.

The heavyweight emerges from behind the damaged sedan and charges again.
[00:38–00:45] — FINAL ROTATION
The heavyweight unleashes a desperate combination of consecutive punches.

The protagonist calmly slips through the incoming attacks.

[JP — low, composed]

「……もう帰るで。」

Instant acceleration.

Consecutive nunchaku contacts.

Reverse hand exchange.

Compact elbow.

Jumping knee.

Returning weapon combination.

Spinning side kick.

BAM-BAM-TAKATAKATAK!

The heavyweight staggers toward a parked SUV but remains standing.

The protagonist immediately launches into an explosive airborne rotational finishing movement.

ONLY BULLET-TIME MOMENT — 0.35 SECONDS.

Camera sweeps 120 degrees alongside the extending nunchaku.

Individual chain links under tension.

Suspended rainwater.

Rotating black hardwood.

Twisting fabric.

Completely emotionless protagonist.

Absolute audio vacuum.

CLEAR VISIBLE NUNCHAKU CONTACT.

FOUR-FRAME IMPACT FREEZE.

EXTREME SPEED RAMP.
DDDDDUUUUUAAAAARRRRRR!!!
The heavyweight crashes across the SUV hood.

Metal violently collapses. The windshield fractures. Suspension compresses. Water explodes outward. Broken glass and debris scatter across the rooftop.

The nunchaku visibly recoils from the collision.

The protagonist lands smoothly and casually catches the returning handle beneath his arm.

CLACK!

He walks away without looking back as the vehicle alarm begins sounding.

HARD CUT TO BLACK.
CAMERA & EDITING
Ultra-photorealistic practical martial arts stunt cinematography. Extremely kinetic camera movement synchronized with physical momentum.

Weapon-level tracking, aggressive reverse pursuit, overhead diving shots, low-angle lateral acceleration, rapid orbital transitions, controlled barrel rolls, whip pans, crash zooms, slingshot camera and macro-to-medium transitions.
- 70% continuous readable combat choreography.
- 20% dynamic camera transitions.
- 10% precise weapon-contact inserts.
- Two-to-four-frame impact freezes.
- Selective 0.08-second impact flashes.
- One brief bullet-time exclusively during the finale.
- Immediate explosive acceleration after contact.
Never cut away before weapon contact. Preserve collision and opponent reaction within the same shot.
IMPACT VFX
Realistic hardwood recoil, articulated chain inertia, directional sweat displacement, physical clothing compression, transparent atmospheric distortion, explosive water displacement, shattered glass, buckling vehicle panels, fractured concrete and persistent environmental destruction.

Every environmental consequence originates from a visible physical collision.
AUDIO — SFX ONLY
Rapid hardwood impacts, metallic chain articulation, sharp rotational air displacement, deep cinematic sub-bass boosters, controlled breathing, barefoot splashes, vehicle deformation, collapsing structures and sudden audio vacuum before the final collision.

FWHIP-TAK-TAK-KRAK — BAM — TAKATAKATAK — DUARRR!

NO BGM.
NEGATIVE CONSTRAINTS
No empty offensive swings, no air hitting, no decorative nunchaku demonstrations, no disconnected reactions, no invisible attacks, no premature knockback, no weapon clipping, no duplicated nunchaku, no stretching chains, no disappearing handles, no excessive punching, no idle opponents, no waiting turns, no repeated choreography, no excessive slow motion, no screaming, no aura, no magical trails, no supernatural energy, no POV, no hero shots, no subtitles, no text overlays, no reference board animation, no CGI appearance.
```
