# 117｜Jobs vs Gates 两分钟动漫打斗，四段末帧接力全流程（@Alex_TCTR）

![首帧](../assets/gallery/117-alextctr-jobs-vs-gates-anime-fight-120s-firstframe.jpg)

- **原作者**：Alex（[@Alex_TCTR](https://x.com/Alex_TCTR)）
- **原帖与视频直达**：[https://x.com/Alex_TCTR/status/2135481176106397834](https://x.com/Alex_TCTR/status/2135481176106397834)（长文章，内嵌成片）
- **作者公开提示词的帖子**：同上长文章末尾「The full prompts」一节（LLM brief + 4 段 Kling 提示词）
- **热度**：13 赞 / 11,163 查看（2026-12-25 约 09:50 FxTwitter 核查，原帖 2026-12-23 05:02 CST 发布）
- **模型与规格**：Kling 4.5 Preview 图生视频 480p · 4 段 × 30 秒末帧接力拼成约 119.8 秒；角色设定表由 Muse Image 2 生成，提示词由 GPT-6.3 Astra 写，作者公开成本：成片 $7.08、含废片共 $18.74
- **核心标签**：`末帧接力` · `LLM 写提示词` · `角色设定表` · `真人戏仿`

> 出处说明：作者在长文章完整公开 brief 与 4 段 Kling 提示词，下方逐字嵌入（FxTwitter 接口取文章原文核对）。真人戏仿：Steve Jobs 与 Bill Gates，作者自标 AI parody；画风借 @Skyebrows 的 Shaolin fight（gallery 01/28 同源风格），文中已致谢。无付费合作标注。封面与首帧取文章封面图，封面裁 4:3，已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **不自己写 4 段提示词，先写一份给 LLM 的 brief**
   brief 里把规则定死：0.5/1.0/1.5 秒镜头颗粒、每段末尾干净定格帧、下一段 OPENING FRAME 复述上一段结尾、LOOK/FIGHTERS 固定块逐段复用。LLM 产出的 4 段提示词直接进 Kling，作者只补 REFERENCE IMAGE 块。长片一致性靠 brief 的规则，不靠逐段手改。
2. **末帧接力代替首尾帧**
   每段 30 秒、下一段首帧取上一段末帧，2 分钟打斗只用图生视频一种模式。段与段的衔接点在提示词里预先写成可复述的定格画面，接力才不断。
3. **角色设定表当首帧，提示词里先声明它不是视频帧**
   REFERENCE IMAGE 块明说首帧是设定表、左右半边各是谁的哪几个视图，防止模型把设定表当场景开场。真人戏仿换角只需换设定表和 FIGHTERS 块，骨架可整套复用。
4. **只留音效不加音乐，成本全公开**
   声音段只写同步音效、音乐后期整轨铺；$7.08 成片成本与废片总账都写在文里，预算口径可直接对照。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者长文章：[https://x.com/Alex_TCTR/status/2135481176106397834](https://x.com/Alex_TCTR/status/2135481176106397834)

### 给 LLM 的 brief（原文）

```text
You are a top action-animation director and an expert in prompting AI video models (Kling 4.5 Preview, image-to-video, the model follows written timing literally).

THE OWNER'S NOTE: the fight must be SUPER DYNAMIC, like the viral "girl vs mosquito" anime short made with the same model. The attached images are frame sheets of that short (2 frames per second, the time is written in each frame). Below is our breakdown of it (in Russian). Study how it works: shots of 0.5-1.5 seconds, full-screen flashes on hits, an escalation ladder where each step is bigger than the last and fails for a clear funny reason, an opponent with personality, a false calm before the finale, a ring ending, every beat following from the previous one.

Images 6 and 7 are our own drawn character sheets of the two fighters: image 6 = D, image 7 = E. These same sheets go into Kling as the reference image.

=== TASK ===
Below are your three current Kling prompts (version 3). They have not been filmed yet. The owner read the story and asks for the changes below. Rewrite the three prompts.

What to change:
- Exchanges of series of blows. The owner's note: "and there can be exchanges of series of blows - there are none at all". Right now the moves come one at a time. Add hand-to-hand exchanges between the two: series of punches, kicks, blocks and counters. You decide how many, where they stand and how to write a series inside the shot rules below.
- Rumours, legends and memes as skills. The owner read the list below and wants ALL of them in the fight ("give all of them, all of them are fun"). Each one is a visual gag in the same hand-drawn style, with no text on screen, a wink to the viewer who knows the story. You decide how each one looks and works as a move, in which part it stands and where in the escalation. The COVID-19 vaccine stays. You may cut or shorten weaker beats of version 3 to make room.
- Length. The owner's note: "if the model thinks 90 seconds is not enough, the length can be increased". If all of this does not fit into three parts without becoming a blur of half-second gags, add parts: four or five parts of exactly 30 seconds each instead of three. You decide the number of parts. Do not stretch: add a part only if the story needs it.

  E (glasses, blue shirt):
  1. Microchip and 5G: the continuation of the syringe - a chip lights up on D, E steers him like a puppet with an antenna.
  2. Blue screen: the world freezes in solid blue, D is stuck; or the crash hits E himself at the worst moment.
  3. Ctrl+Alt+Del: a three-finger strike, the opponent "restarts" into his starting pose.
  4. Mosquitoes: a swarm released from a jar.
  5. Dimming the sun: the light goes out, the fight continues in the dark, only the effects are visible.
  6. The paperclip assistant: a living paperclip that ties up legs and pops up with advice at the wrong moment.
  7. Copy-paste: E repeats D's last move exactly.
  8. A cream pie in the face - it hits E.
  9. The jump over the chair from a standing start (already in the story).

  D (black turtleneck, jeans):
  1. Reality distortion field (already in the story; may be stronger: bends walls, floor, the size of things).
  2. "One more thing" (already in the story as the final move).
  3. "You're holding it wrong": E's grip "loses signal", his hand slips off.
  4. Fired in the elevator: elevator doors open under E, he drops into the shaft.
  5. The envelope: D pulls a huge object out of a thin paper envelope.
  6. The hammer of the 1984 ad: E grows huge on a wall-sized screen, D throws a hammer into it.
  7. The closet of identical turtlenecks: a torn one is instantly replaced by a new one, or a row of identical decoy D's.
  8. A silver car without a number plate crashes in through the wall.
  9. The music player in the aquarium: D squeezes the opponent's object down to a crumb.
  10. Bitten apples as projectiles.

  Shared gag: in the middle of the fight E throws D a bag of money and D gets back up.

- Sound. Every prompt gets this block right before SHOT TIMELINE, these words exactly:
  SOUND
  Synchronized sound effects only: hits, impacts, crashes, whooshes, footsteps, breaking objects. No background music, no score, no soundtrack, no dialogue, no narration.

What stays:
- The two fighters, their look and the FIGHTERS block word for word. The LOOK block word for word. D on screen left facing right, E on screen right facing left whenever both are in one shot on the ground; when the place changes, set the sides again in the first shot there.
- The cause of the fight (one chair), the false calm before the finale, the ring ending with the chair, nobody wins.
- Every prompt is exactly 30 seconds, local time 00.0-30.0 in each (three prompts, or four or five if you add parts). Shots of 0.5, 1.0 or 1.5 seconds mixed, never more than three of the same length in a row, at most 45 shots per part. One shot = one whole action. Every shot line names the camera, who does what with which hand or foot, and the effect on contact.
- Each prompt stands alone: LOOK, FIGHTERS, the place, CAMERA AND EDITING, EFFECTS, SOUND, then SHOT TIMELINE. Part 1 begins with the line [REFERENCE IMAGE MAPPING - WE INSERT IT]. Every later part begins with OPENING FRAME, which describes exactly the final frame of the previous part: place, poses, hands, every damage already done.
- The last shot of every part except the final one is a clean, sharp, readable frame with both fighters, no flash and no motion blur, because the next part starts from it. The last 3 seconds of the final part must not be one still shot: the story lasts to 30.0 and ends on the fingertips meeting above the chair in close view.
- Continuity: only big simple permanent changes, each one repeated in every later shot where that place is visible; no "the same" or "already"; objects in hands named in every shot; emotions without bared teeth; no dialogue, no text on screen, no logos, no blood, no rain.
- The effects list is open, as before: hand-drawn 2D, gold for D, electric blue for E, white for simultaneous hits.

=== ANSWER FORMAT ===
One code block per part: PROMPT PART 1, PROMPT PART 2, PROMPT PART 3 and so on, each ready to paste into Kling. Then at most 8 lines: what you changed (new skills, new places, new camera ideas). Then at most 3 lines: the main risks. Nothing else.
```

### Kling prompt, part 1 of 4（原文）

```text
REFERENCE IMAGE
The supplied first frame is a character reference sheet, not a video frame. Its left half shows fighter D in two views: front, and three-quarter from behind. Its right half shows fighter E in two views: front, and three-quarter from behind. Use it only for the design of the two men and for the drawing style. Never show the sheet, its grey background or four standing figures in the video. Open directly inside the office with the first shot, full bleed.

PROMPT PART 1 — ONE CHAIR / COPY AND PASTE / THE WRONG GRIP
Duration: exactly 30 seconds. 16:9 landscape. Execute every shot in chronological order at its specified local time. Hard cuts at the specified boundaries.

LOOK
Hand-drawn Japanese anime. Gritty theatrical 2D realism. Anatomically precise hands and weight shifts, expressive fine tapering ink, rough little dry-brush accents, incisive planes of cel shadow across the eyes, restrained film grain.

FIGHTERS
D — Designer, screen left facing right. Tall, lean, angular face, prominent cheekbones, light stubble, high receding hairline, closely cropped salt-and-pepper hair, thin round wire-frame glasses. Black long-sleeved mock turtleneck, medium-blue straight-leg jeans, black socks, gray-and-white lace-up running sneakers. Economical movements, extraordinary precision, dry composure. Gold energy.
E — Engineer, screen right facing left. Average build, slightly rounded shoulders, clean-shaven softly lined face, thick wavy brown hair, large rectangular metal-frame glasses with rounded corners. Light-blue crew-neck sweater with ribbed cuffs and hem over a blue-and-white striped collared shirt, dark charcoal trousers, black lace-up dress shoes. Relentless combinations, ingenious counters, mischievous confidence. Electric-blue energy.
Preserve their exact faces, proportions, clothing, glasses and footwear throughout. Both pairs of glasses stay on. Express emotions through eyebrows, eyes and closed-mouth expressions. Never bare teeth.

PLACE
The top office floor of a rectangular glass skyscraper above a sunlit metropolitan city. Warm horizontal daylight through Venetian blinds covering the rear windows. Ivory acoustic ceiling, cool gray-blue carpet, beige desks, bulky beige CRT computers, keyboards and dangling cables. Broad central fighting aisle.
Foreground center: exactly one empty dark upholstered swivel chair on five casters beside an intact central beige workstation with a CRT, keyboard and wired single-button mouse.
Left: a broad beige desk carrying a black touchscreen phone and a bowl of real red apples. Behind it, a tall closed wooden clothes closet.
Right: a beige refreshment counter carrying one cream pie on a silver tray. A clear glass aquarium filled with water stands on a separate steel pedestal.
Behind the workstation: a large rectangular transparent structural glass floor panel overlooking a double-height executive conference room directly below.
Downstairs: polished dark stone floor, enormous long walnut table, beige walls, full-height rear windows, wall-sized black presentation screen on the right, closed stainless-steel elevator doors on the left. No chairs downstairs.
The central workstation and single swivel chair survive intact. Permanent physical damage. No additional people.

CAMERA AND EDITING
Explosive theatrical anime choreography with precise physical comedy. Alternate extreme foreground foreshortening, real fighter POV through barely visible glasses rims, floor-level tracking, ceiling-mounted overheads, moving-object cameras and abrupt long-lens compression.
D remains screen left facing right and E screen right facing left in grounded shared shots. Never cross the fighting axis. Reestablish these positions immediately downstairs.
A combination is one continuous choreographed action inside one uninterrupted shot. Show distinct successive contacts, alternating limbs, visible weight transfer and accumulating recoil. No disconnected poses, duplicate bodies or simultaneous extra limbs. Blocks redirect attacks directly into counters. Cut between combinations, not randomly inside them.
Use brief slow motion for the instant of realization before a visual joke. Closed-mouth confidence gives way to startled eyes. Every failed attack creates the next opportunity.

EFFECTS
All effects hand-drawn in 2D. GOLD FLASH, BLUE FLASH and WHITE FLASH mean exactly two full-screen frames of the named color at impact, immediately revealing the physical consequence. Gold belongs to D, electric blue to E, white to simultaneous and environmental collisions. Combination contacts receive crisp localized ink stars and short colored crescents; the finishing contact receives the full-screen flash. Major impacts receive one black-ink silhouette drawing, violent lens recoil and an expanding pressure ring.
E's copy-paste power records an attack as a thin electric-blue outline of its exact movement. E physically performs the recorded movement himself in reverse screen direction. No second fighter body.
D's wrong-grip power causes five tiny blue signal bars beside a gripping hand to extinguish progressively. The grip becomes impossibly slippery. No numerical indicators.
E's restart uses exactly three extended fingertips and three blank square sparks. The target returns physically to his starting pose, with no duplicate body.
Real bitten apples are irregular three-dimensional fruit with wet pale bite marks, never graphic emblems.
No dialogue, lettering, subtitles, readable screens, logos, blood, rain or live-action imagery. Additional imaginative hand-drawn effects permitted.

SOUND
Synchronized sound effects only: hits, impacts, crashes, whooshes, footsteps, breaking objects. No background music, no score, no soundtrack, no dialogue, no narration.

SHOT TIMELINE — LOCAL SECONDS

00.0–01.0 — Race forward between beige desks toward the single empty swivel chair. D left reaches with his empty right hand and E right reaches with his empty left hand. Their index fingertips meet directly above the chair back; a tiny white spark stops both hands.

01.0–01.5 — Extreme frontal macro between their glasses. D's right index and E's left index press harder against each other, fingertips flattening while their eyes narrow.

01.5–02.5 — Caster-mounted tracking shot. D hooks the chair base with his right sneaker and kicks it toward E. GOLD FLASH; all five wheels accelerate rightward.

02.5–04.0 — Low full-body side view retaining the entire chair silhouette. From a completely stationary two-foot stance, E springs vertically with both dress shoes together, tucks both knees and clears the approaching chair back without touching it. The chair rolls beneath him; E looks smugly down at D.

04.0–04.5 — Carpet-level whip toward E's landing. Both black dress shoes plant together behind the passing chair; BLUE FLASH and two dust crescents launch E leftward.

04.5–06.0 — Tight lateral tracking at shoulder height. E unleashes a continuous left jab, right cross, left hook. D redirects the jab with his right palm, checks the cross with his left forearm and ducks the hook; three separate blue contact slashes climb past his glasses.

06.0–07.0 — Camera rising from D's bent knees. D counters with a right body punch followed immediately by a rising left elbow. E blocks the punch with his right forearm but the elbow catches his guard under the chin. GOLD FLASH; E lifts onto his toes.

07.0–07.5 — Extreme close-up reflected in E's rectangular lenses. E's left index traces the disappearing gold elbow arc; a thin electric-blue recording outline locks around the movement.

07.5–08.5 — Compressed side profile. E repeats D's exact body-punch-to-rising-elbow combination with mirrored screen direction, left fist then right elbow. D recognizes the trajectory one beat late. BLUE FLASH; his crossed forearms recoil against his chest.

08.5–09.5 — Low orbit around their hips. D whips a right low kick into E's raised left shin, pivots through a left spinning heel kick and stops it against E's right forearm. GOLD FLASH; E slides toward the refreshment counter.

09.5–10.0 — Ankle-height insert. E's right heel bumps the counter base. The silver tray carrying the cream pie tips over the edge directly behind his shoulder.

10.0–11.0 — E'S POV through rectangular glasses. D reaches toward the falling cream pie with his right palm; E confidently catches D's right wrist in his left hand. Five bright blue signal bars appear beside E's thumb.

11.0–12.0 — Macro orbit around the locked wrists. D rotates his trapped right wrist a precise quarter-turn. The five blue signal bars extinguish one after another; E's left fingers slide helplessly off the black sleeve.

12.0–12.5 — Tray-mounted camera. D taps the silver tray upward with his freed right fingertips. GOLD FLASH; the cream pie rotates face-first toward E's rectangular glasses.

12.5–13.5 — Dead-center telephoto portrait. The entire cream pie lands squarely across E's face. WHITE FLASH; cream erupts around both ears while the silver tray drops out of frame.

13.5–14.0 — Macro lateral slide across E's lenses. E wipes the cream away with his right palm, revealing one perfectly focused, deeply offended eye. Remaining cream slides cleanly off his face.

14.0–15.0 — Under-counter tracking toward D. E drives his left palm into D's right shoulder and his right knee into D's crossed forearms in one advancing counter. BLUE FLASH; D skids left toward the apple bowl.

15.0–15.5 — Desktop-level crash-zoom. D plants his left palm on the left beige desk; his right elbow bumps the apple bowl, launching three red apples vertically.

15.5–16.5 — Extreme close arc around D's face. D catches the first apple in his right hand, takes one enormous clean bite and flicks the bitten fruit toward E. A gold pressure spiral follows the uneven bite mark.

16.5–17.5 — Long-lens frontal tracking between the airborne fruit. D's alternating left and right fingertips launch two more gold-edged bitten apples behind the first, creating a tight descending three-projectile volley.

17.5–18.5 — E'S POV through rectangular glasses. E punches the first apple apart with his right fist, chops the second with his left palm and catches the third between his forearms. BLUE FLASH; juice and apple fragments burst sideways.

18.5–19.0 — Abrupt macro push into E's forearms. The last bitten apple splits open under E's grip, revealing D's incoming right sneaker through the two separating halves.

19.0–20.0 — Violent low tracking. D drives his right sole against E's crossed arms. GOLD FLASH; E slides across the carpet while D's momentum carries him toward the wooden clothes closet.

20.0–20.5 — Tight reverse dolly. E catches D's black collar with his right fingertips during the recoil; a strip of black fabric tears away as D pulls leftward.

20.5–21.5 — Frontal symmetrical closet reveal. D pulls the wooden doors apart with both hands. An absurdly long immaculate row of identical black mock turtlenecks hangs inside, receding into impossible depth.

21.5–22.5 — Camera tucked between hanging sleeves. D sweeps one fresh black turtleneck off its hanger with his right hand. A single circular gold cloth wipe replaces the torn garment instantly; D emerges perfectly dressed, empty-handed.

22.5–23.0 — Extreme close-up at E's shoulder. E extends exactly his right index, middle and ring fingers together. Three blank electric-blue square sparks ignite at their tips.

23.0–24.0 — Sharp forward dolly. E strikes D's upper chest with the three extended right fingertips. BLUE FLASH; D folds into a single blue horizontal scan line traveling toward the chair.

24.0–25.0 — Match cut to the opening chair angle. D reappears on the left in his original forward-reaching pose, empty right index hovering above the empty swivel chair. The reset stops him completely; his embarrassed eyes glance sideways at E.

25.0–25.5 — Macro beside the upholstery. E's left index deliberately taps D's extended right fingertip. A tiny blue spark knocks D's hand upward, exposing his ribs.

25.5–26.5 — Fast waist-level tracking. E chains a left body jab, right straight punch and left knee into D's guard. D absorbs the first two with alternating forearms; the knee lifts him backward onto the rectangular glass floor panel. BLUE FLASH.

26.5–27.0 — Under-glass upward view. D plants his right sneaker against the transparent panel and kicks upward with his left heel into E's descending right shoe. WHITE FLASH; a star-shaped fracture spreads across the glass.

27.0–28.0 — Ceiling-mounted plunge. E drives both dress shoes downward while D pushes upward with both palms against E's soles. WHITE FLASH; their opposing force disintegrates the entire rectangular glass floor panel.

28.0–29.0 — Conference-room camera falling beside the fighters. D left and E right land simultaneously on opposite ends of the enormous walnut table, both pairs of shoes planted. WHITE FLASH; the tabletop buckles permanently into a deep central V.

29.0–30.0 — Frontal pullback braking into a sharp medium-wide conference-room frame. D stands screen left facing right on the elevated left end of the V-shaped broken walnut table, knees bent, empty right hand forward, empty left hand near his ribs. E stands screen right facing left on the elevated right end, knees bent, empty left hand forward, empty right fist beside his shoulder. Both pairs of glasses on. Large rectangular ceiling opening directly overhead, scattered glass on polished dark stone, intact rear windows, closed stainless-steel elevator doors left, blank wall-sized black presentation screen right. No active energy, no flash, no motion blur. Finish sharply at 30.0.
```


### Kling prompt, part 2 of 4（原文）

```text
OPENING FRAME
Sharp medium-wide conference-room frame. D stands screen left facing right on the elevated left end of a V-shaped broken walnut table, knees bent, empty right hand forward, empty left hand near his ribs. E stands screen right facing left on the elevated right end, knees bent, empty left hand forward, empty right fist beside his shoulder. Both pairs of glasses on. Large rectangular ceiling opening directly overhead, scattered glass on polished dark stone, intact rear windows, closed stainless-steel elevator doors left, blank wall-sized black presentation screen right. No active energy.
Upstairs: intact rear windows and ceiling, rectangular glass floor panel missing, open wooden closet filled with black turtlenecks, intact left desk with black phone and empty apple bowl, intact refreshment counter without pie, intact aquarium on steel pedestal. Intact central workstation and single empty swivel chair. No damage to either fighter's clothing.

PROMPT PART 2 — THE JAR / THE VACCINE / REMOTE CONTROL
Duration: exactly 30 seconds. 16:9 landscape. Execute every shot in chronological order at its specified local time. Hard cuts at the specified boundaries.

LOOK
Hand-drawn Japanese anime. Gritty theatrical 2D realism. Anatomically precise hands and weight shifts, expressive fine tapering ink, rough little dry-brush accents, incisive planes of cel shadow across the eyes, restrained film grain.

FIGHTERS
D — Designer, screen left facing right. Tall, lean, angular face, prominent cheekbones, light stubble, high receding hairline, closely cropped salt-and-pepper hair, thin round wire-frame glasses. Black long-sleeved mock turtleneck, medium-blue straight-leg jeans, black socks, gray-and-white lace-up running sneakers. Economical movements, extraordinary precision, dry composure. Gold energy.
E — Engineer, screen right facing left. Average build, slightly rounded shoulders, clean-shaven softly lined face, thick wavy brown hair, large rectangular metal-frame glasses with rounded corners. Light-blue crew-neck sweater with ribbed cuffs and hem over a blue-and-white striped collared shirt, dark charcoal trousers, black lace-up dress shoes. Relentless combinations, ingenious counters, mischievous confidence. Electric-blue energy.
Preserve their exact faces, proportions, clothing, glasses and footwear throughout. Both pairs of glasses stay on. Express emotions through eyebrows, eyes and closed-mouth expressions. Never bare teeth.

PLACE
Double-height executive conference room of a glass skyscraper. Large rectangular ceiling opening exposing the office floor above. Polished dark stone scattered with broken structural glass. Enormous V-shaped broken walnut table. Intact full-height rear windows overlooking the sunlit city. Closed stainless-steel elevator doors on the left, blank wall-sized black presentation screen on the right.
A narrow right equipment shelf beneath the presentation screen carries one transparent screw-top jar containing a dense electric-blue mosquito swarm and one pocket-size silver music player with a circular control wheel.
The top office directly above has a clear aquarium filled with water on a steel pedestal beside the right edge of the rectangular floor opening. Central workstation and chair stand safely away from that opening.
Permanent physical destruction. No additional people.

CAMERA AND EDITING
Build from close martial-arts exchanges into absurdly precise supernatural control. Hard cuts between ceiling perspectives, first-person vision through glasses rims, microscopic insect views, underwater shots, extreme mechanical close-ups and broad architectural reveals.
D screen left facing right, E screen right facing left in grounded shared shots. Establish these positions immediately after any change of floor. No axis crossing.
Each combination is one uninterrupted attack-and-counter phrase. Show separate contacts in order with no extra limbs. The attacker's momentum continues into the next shot. Make the comic reversals visible before accelerating.
Give E clear mischievous enjoyment when his tricks work. Give D restrained disbelief rather than exaggerated facial distortion.

EFFECTS
All effects hand-drawn in 2D. GOLD FLASH, BLUE FLASH and WHITE FLASH mean exactly two full-screen frames of the named color at contact, immediately revealing the consequence. Gold belongs to D, electric blue to E, white to simultaneous and environmental impacts. Local contact stars for successive combination strikes; full-screen flash on the finishing contact. Major hits receive an ink silhouette, shock ring and abrupt camera recoil.
The mosquitoes are tiny stylized blue energy insects with delicate angular wings, needle-shaped noses and expressive eyes. They move as one coherent swarm with a single cheeky scout at its tip. No injuries.
The COVID-19 vaccine, microchip and 5G sequence is an unmistakably fictional cartoon conspiracy parody, entirely magical, no medical claim. One oversized translucent electric-blue syringe-shaped energy construct with a tiny crown-spiked virus pictogram suspended inside. Its blunt luminous tip touches clothing only. A glowing blue square chip appears ON TOP of the fabric. A miniature telescoping antenna emits impossible visible blue puppet strings. No realistic injection, wounds or medical procedure.
D compresses selected objects with gold contour lines. Tiny bubbles escaping underwater reveal unused internal space before an object shrinks.
The original paperclip assistant is a springy copper wire loop with two small asymmetrical round eyes, expressive eyebrows and a pointed free end used for gestures. No speech bubble, no lettering.
No dialogue, subtitles, readable screens, logos, blood, rain or live-action imagery. Additional imaginative 2D effects permitted.

SOUND
Synchronized sound effects only: hits, impacts, crashes, whooshes, footsteps, breaking objects. No background music, no score, no soundtrack, no dialogue, no narration.

SHOT TIMELINE — LOCAL SECONDS

00.0–00.5 — Low tracking down the broken walnut slope. D pushes from his left sneaker while E pushes from his right dress shoe; opposing dust streaks converge at the bottom of the V.

00.5–02.0 — Tight side dolly along the broken table. E launches a left jab, right cross and left hook. D rolls beneath the jab, parries the cross with his right palm and counters the hook with a left straight into E's guard. GOLD FLASH; E's right shoulder twists backward.

02.0–03.0 — Camera beneath their knees. E checks D's incoming right knee with his left shin and sweeps D's supporting left ankle with his right instep. BLUE FLASH; D rotates horizontally above the tabletop.

03.0–03.5 — D'S POV through round glasses during the rotation. D catches E's right ankle with his left hand, stopping the sweeping shoe abruptly against a gold grip spark.

03.5–04.5 — Sweeping overhead crane. D swings E by the captured right ankle with his left arm and releases him toward the right equipment shelf. E's back strikes the shelf edge; WHITE FLASH, the mosquito jar and silver music player lift into the air.

04.5–05.0 — Jar-mounted rotating close-up. E catches the transparent mosquito jar in his right hand. The silver music player falls onto the narrow shelf beneath the blank screen.

05.0–06.0 — Extreme macro inside the jar. E twists off the lid with his left hand while holding the jar in his right hand. One tiny blue mosquito presses its face against the opening, eyebrows rising mischievously.

06.0–07.0 — Rapid dolly backward through the jar mouth. E swings the open jar leftward with his right hand and releases its lid from his left. A dense spiraling mosquito swarm bursts toward D; E drops the empty jar onto the carpeted shelf.

07.0–07.5 — Scout-mosquito POV diving at D. D brings both empty palms together around the attacking scout. GOLD FLASH; the scout slips cleanly between his fingertips.

07.5–08.5 — Fast orbit around D's upper body. D unleashes a continuous right palm chop, left backhand and right elbow sweep through the swarm. Each strike opens a gold tunnel; blue insects immediately close the gaps behind his arms.

08.5–09.0 — Intimate macro on D's round glasses. The tiny scout lands on the bridge of his glasses and folds its front legs smugly. D's pupils converge toward it.

09.0–10.0 — E'S POV through rectangular glasses. D snaps his right thumb against his middle finger beside his face. GOLD FLASH; a transparent spherical pressure wave blows the scout and entire swarm backward toward E.

10.0–10.5 — Compressed close-up on E. E ducks behind his raised left forearm. The returning mosquito swarm strikes the blank presentation screen and dissolves into blue sparks.

10.5–11.5 — Low diagonal push beside the equipment shelf. E sweeps the silver music player into his left hand and draws a large electric-blue syringe construct into his right hand. A crown-spiked virus pictogram turns inside the transparent barrel.

11.5–12.0 — Extreme foreground tracking along the syringe. E thrusts the glowing syringe with his right hand while gripping the silver music player in his left. Its blunt tip stops against D's black upper sleeve.

12.0–13.0 — Sleeve-level macro. E presses the syringe's luminous plunger with his right thumb, silver music player in his left hand. BLUE FLASH; the syringe vanishes and an absurd glowing square chip clicks onto the outside of D's sleeve.

13.0–13.5 — Tight push into E's closed-mouth smile. E extends a miniature telescoping antenna from the silver music player held in his left hand, pulling its tip upward with his right fingertips.

13.5–14.5 — Wide lateral tracking across the broken V-shaped table. E tilts the antenna left with his right index while holding the silver player in his left hand. Blue strings snap from the chip to D's wrists and ankles, jerking him upright like a marionette.

14.5–15.5 — Frontal full-body compression. E rotates the silver player's circular wheel with his right thumb, player in his left hand. D's unwilling right fist punches his own open left palm repeatedly while his legs march in place. Blue impact stars; D's eyes radiate humiliation.

15.5–16.0 — Macro on the silver player. E rolls the wheel backward with his right thumb, left hand gripping the player. The antenna bends into a tight blue arc; puppet strings pull taut.

16.0–17.0 — Floor-level backward tracking. D's controlled right foot kicks his own left heel out from beneath him. BLUE FLASH; D tumbles backward up the broken table's left incline, his furious eyes fixed on the antenna.

17.0–18.0 — Vertical crane through the rectangular ceiling opening. E flicks the antenna upward with his right index while gripping the silver player in his left hand. The strings yank D upward through the opening on the left; E springs after him from both shoes on the right.

18.0–18.5 — Upper-office floor-level two-shot. D lands screen left facing right on both sneakers beside the rectangular floor opening. E lands screen right facing left beside the intact aquarium, silver antenna player in his left hand, right index on its wheel. WHITE FLASH; carpet dust expands.

18.5–19.5 — Extreme close-up over E's left shoulder. D deliberately relaxes his controlled right wrist, letting its blue string go slack. His free left hand catches the string between thumb and index, forming a gold pinch.

19.5–20.0 — Antenna-mounted camera. D jerks the blue string with his left hand. GOLD FLASH; the silver player tears from E's left grip and flies toward D.

20.0–21.0 — Top-down shot beside the rectangular floor opening. D catches the silver antenna player in his right hand and plunges it into the intact aquarium. His sleeve chip and puppet strings extinguish in a burst of blue bubbles.

21.0–22.0 — Underwater macro looking upward through the aquarium. D holds the silver music player between his right thumb and index finger. A ridiculous quantity of trapped air escapes from its casing in large shining bubbles; D raises one unimpressed eyebrow.

22.0–23.0 — Side macro through aquarium glass. D squeezes the submerged silver music player with his right thumb and index finger. GOLD FLASH; its entire casing compresses into one metallic crumb and the antenna curls into a tiny spiral.

23.0–23.5 — Tight portrait beside the aquarium. D opens his right fingertips underwater, releasing the metallic crumb toward the tank bottom. E's wide eyes follow its microscopic descent.

23.5–24.5 — Carpet-level tracking away from the aquarium. E snaps his empty right fingers. A living copper-wire paperclip springs from his cuff, lands beside D's sneakers and wraps tightly around both ankles with a blue locking spark.

24.5–25.0 — Overhead insert looking down. D tries to separate his right and left sneakers; the paperclip draws its wire tighter around both ankles and raises two delighted eyebrows.

25.0–26.0 — Violent reverse dolly along the rectangular floor opening. E drives a right straight punch into D's crossed forearms. BLUE FLASH; D pitches backward over the opening with his ankles bound. E follows with both shoes leaving the carpet.

26.0–26.5 — Falling close-up beside E's face. The paperclip unwinds from D's ankles and suddenly springs between E's glasses and the approaching broken table, pointing urgently downward with its free wire end.

26.5–27.5 — E'S POV through rectangular glasses. E swats the obstructing paperclip aside with his left hand. The enormous walnut tabletop fills his vision too late; the paperclip dissolves into blue sparks.

27.5–28.5 — Conference-room floor-level wide. D left and E right crash back-first onto opposite halves of the V-shaped broken walnut table. WHITE FLASH; the entire table collapses permanently into a low heap of shattered timber.

28.5–29.0 — Fast close lateral track through settling splinters. E pushes upright with his right palm while D remains flat on his back, both empty hands spread, eyes shut behind round glasses.

29.0–30.0 — Frontal pullback braking into a sharp medium-wide conference-room frame. D lies screen left on his back atop scattered walnut timber, head toward the left wall, legs toward center, empty right palm resting on his chest, empty left arm extended on the floor, eyes shut. E kneels screen right facing left on his right knee, left shoe planted, empty right hand resting on his thigh, empty left palm on the stone, looking toward D with concerned raised eyebrows. Both pairs of glasses on. Rectangular ceiling opening, scattered glass and demolished walnut table, intact rear windows, closed steel elevator doors left, blank intact presentation screen right. No active energy, no flash, no motion blur. Finish sharply at 30.0.
```


### Kling prompt, part 3 of 4（原文）

```text
OPENING FRAME
Sharp medium-wide conference-room frame. D lies screen left on his back atop scattered walnut timber, head toward the left wall, legs toward center, empty right palm resting on his chest, empty left arm extended on the floor, eyes shut. E kneels screen right facing left on his right knee, left shoe planted, empty right hand resting on his thigh, empty left palm on the stone, looking toward D with concerned raised eyebrows. Both pairs of glasses on. Rectangular ceiling opening, scattered glass and demolished walnut table, intact rear windows, closed steel elevator doors left, blank intact presentation screen right. No active energy.
Upstairs: intact rear windows and ceiling, rectangular glass floor panel missing, open wooden closet filled with black turtlenecks, intact left desk with black phone and empty apple bowl, intact refreshment counter without pie, intact aquarium containing a metallic crumb on its steel pedestal. Central workstation and single empty swivel chair intact.

PROMPT PART 3 — THE BAILOUT / THE HAMMER / REALITY BREAKS
Duration: exactly 30 seconds. 16:9 landscape. Execute every shot in chronological order at its specified local time. Hard cuts at the specified boundaries.

LOOK
Hand-drawn Japanese anime. Gritty theatrical 2D realism. Anatomically precise hands and weight shifts, expressive fine tapering ink, rough little dry-brush accents, incisive planes of cel shadow across the eyes, restrained film grain.

FIGHTERS
D — Designer, screen left facing right. Tall, lean, angular face, prominent cheekbones, light stubble, high receding hairline, closely cropped salt-and-pepper hair, thin round wire-frame glasses. Black long-sleeved mock turtleneck, medium-blue straight-leg jeans, black socks, gray-and-white lace-up running sneakers. Economical movements, extraordinary precision, dry composure. Gold energy.
E — Engineer, screen right facing left. Average build, slightly rounded shoulders, clean-shaven softly lined face, thick wavy brown hair, large rectangular metal-frame glasses with rounded corners. Light-blue crew-neck sweater with ribbed cuffs and hem over a blue-and-white striped collared shirt, dark charcoal trousers, black lace-up dress shoes. Relentless combinations, ingenious counters, mischievous confidence. Electric-blue energy.
Preserve their exact faces, proportions, clothing, glasses and footwear throughout. Both pairs of glasses stay on. Express emotions through eyebrows, eyes and closed-mouth expressions. Never bare teeth.

PLACE
Double-height executive conference room below the top office of a rectangular glass skyscraper. Rectangular ceiling opening, ruined walnut table reduced to a low timber heap, scattered structural glass on polished dark stone. Intact full-height rear windows overlooking a sunlit metropolitan skyline. Stainless-steel elevator doors on the left and an enormous blank black presentation screen covering the right wall.
A wide underground-looking elevator shaft extends vertically through the tower. Dark steel rails, taut cables and small amber maintenance lights.
Outside: sheer reflective glass skyscraper facade, distant streets far below and an intact flat concrete rooftop with a low parapet and one enormous circular recessed ventilation fan at rear center.
The upper office remains intact apart from its missing rectangular floor panel. The single chair and workstation remain upstairs.
All physical destruction is permanent. The skyscraper remains structurally upright. No additional people or vehicles except the single summoned silver car.

CAMERA AND EDITING
Start with an intimate visual joke, immediately accelerate into connected martial-arts combinations, then enlarge the scale from furniture to an entire skyscraper. One continuous action per shot. Combination shots show distinct successive strikes and recoil in real time, not separate limbs frozen together.
Alternate macro reflections, tabletop tracking through splinters, spinning hammer cameras, plunging elevator-shaft perspectives, impossible architectural wides and vertiginous exterior tracking.
D stays screen left facing right and E screen right facing left whenever grounded together. Set the positions immediately on reaching the roof. The giant screen portrait is a transformation of E, never an additional fighter.
Comedy through closed mouths, eye direction and delayed realization. No decorative pauses.

EFFECTS
All effects hand-drawn in 2D. GOLD FLASH, BLUE FLASH and WHITE FLASH mean exactly two full-screen frames of the named color at impact, immediately revealing the consequence. Gold belongs to D, electric blue to E, white to simultaneous and environmental collisions. Combination contacts carry localized sharp ink stars and directional arcs, full-screen flash on the final contact. Major hits receive a brutal silhouette, pressure ring and violent lens kick.
The shared money gag uses a bulging unmarked cloth sack spilling bundled green paper money and gold coins, no symbols, letters or numbers.
D's ordinary thin manila envelope has impossible internal volume. A massive industrial sledgehammer emerges from its paper opening, solid and singular.
D's elevator power rotates the actual steel elevator doorway into a horizontal opening beneath E. The doors slide apart like trapdoors over a deep vertical shaft. After the shaft closes, the steel doors return to the left wall.
The silver two-door sports car has a smooth unbranded body, empty recessed license-plate mounts front and rear, no visible driver. D summons it with a gold finger gesture.
D's reality-distortion field physically bends walls, floor, scale and perspective into flexible geometric surfaces. Gold contours follow real architectural edges; the distortion moves objects without duplicating them. Unbroken architecture straightens when the field releases.
No dialogue, lettering, subtitles, readable screens, logos, blood, rain or live-action imagery. Additional imaginative 2D effects permitted.

SOUND
Synchronized sound effects only: hits, impacts, crashes, whooshes, footsteps, breaking objects. No background music, no score, no soundtrack, no dialogue, no narration.

SHOT TIMELINE — LOCAL SECONDS

00.0–01.0 — Close lateral dolly through walnut splinters. E lifts his empty left palm off the floor and waves it cautiously above D's closed eyes. D's right palm remains motionless on his chest.

01.0–01.5 — Tight portrait of kneeling E. E looks toward the distant empty chair visible through the rectangular ceiling opening, then back toward D; his triumphant smile fades into reluctant concern.

01.5–02.5 — Low-angle push beside E's right knee. E reaches behind his back with his right hand and pulls out a huge bulging cloth money sack. Bundles of green notes and gold coins protrude from its open neck.

02.5–03.5 — Sack-mounted camera sailing leftward. E tosses the money sack with his right hand onto D's chest. WHITE FLASH; the sack compresses against D's right palm, spraying a fan of coins above his round glasses.

03.5–04.0 — Extreme macro through a spinning gold coin. D's eyes snap open. His right fingers clamp around the sack's neck as gold light races through his glasses.

04.0–05.0 — Fast vertical crane. D springs directly upright from his back, gripping the money sack in his right hand. He releases the sack into the walnut rubble and lands on both sneakers in a perfect fighting stance. GOLD FLASH; cash flutters around him.

05.0–05.5 — Compressed portrait. E raises his empty left hand expectantly for a friendly handshake, eyebrows lifted. D's incoming right fist appears in the reflection of his rectangular glasses.

05.5–07.0 — Aggressive shoulder-height lateral tracking. D launches a right straight, left body hook and right elbow. E catches the straight in his left palm, blocks the hook with his right elbow and barely covers his face with crossed forearms. GOLD FLASH; the finishing elbow drives him backward through falling bills.

07.0–08.0 — Ground-level countertracking. E counters with a right shin kick followed by a left rising knee. D lifts his left shin to check the kick and catches the knee between both forearms. BLUE FLASH; his heels skid through walnut splinters.

08.0–09.0 — Tight overhead rotation. D redirects E's captured left knee with both palms and sweeps E's supporting right foot with his right sneaker. GOLD FLASH; E spins horizontally toward the blank wall-sized presentation screen.

09.0–09.5 — Screen-surface perspective. E plants his right palm against the black screen. His entire body flattens into electric-blue scan lines and flows into the glass.

09.5–11.0 — Dramatic wide-angle retreat across the demolished walnut table. E's face expands inside the wall-sized screen until his rectangular glasses span the full right wall. His enormous right fist presses outward from within the glowing screen, bulging the glass toward tiny D.

11.0–11.5 — D'S POV through round glasses. The giant screen fist fills the room. D lifts a perfectly flat thin manila envelope in his left hand, casually pinching its opening with his right fingertips.

11.5–13.0 — Lateral dolly emphasizing the envelope's paper-thin profile. D pulls an enormous steel sledgehammer out of the envelope with his right hand, long wooden handle first. The hammerhead drops heavily onto the stone. GOLD FLASH; D releases the empty envelope from his left hand.

13.0–14.0 — Low circular tracking around D. D grips the massive sledgehammer with both hands and completes one powerful turning throw toward the giant screen portrait. The released steel head spins forward inside a thick gold pressure spiral.

14.0–14.5 — Hammerhead-mounted accelerating shot. The spinning sledgehammer strikes the exact center of E's projected forehead. GOLD FLASH; a black star-shaped fracture consumes the luminous screen.

14.5–15.5 — Extreme wide from the left elevator doors. The entire right presentation screen explodes into a permanent black wreckage heap. E materializes once in physical form above the rubble, both empty arms flailing. The sledgehammer disappears beneath broken screen panels.

15.5–16.0 — Macro on D's right hand. D points his right index sharply downward while closing his left fist. Gold architectural lines trace from the left elevator doors across the stone toward E's descending shoes.

16.0–17.0 — Plunging overhead. The steel elevator doorway rotates out of the left wall and becomes a horizontal pair of doors beneath E. D flicks his right index apart from his middle finger; the doors slide open under E's feet.

17.0–18.0 — Vertical camera descending inside the shaft. E drops between steel rails, both empty hands grabbing at passing cables. Far above, D leans over the opening and delivers one tiny dismissive wave with his right hand.

18.0–18.5 — Cable-level close-up. E catches a descending elevator cable in his right hand and hooks his left dress shoe around a second cable. BLUE FLASH; both cables stretch downward like giant elastic bands.

18.5–19.5 — Rocket upward inside the shaft. E releases his right-hand cable grip and unhooks his left shoe simultaneously. The stretched cables catapult his body upward, both fists leading inside a blue acceleration cone.

19.5–20.0 — Conference-room floor-level view. E bursts through the horizontal elevator opening on the right and drives his left fist into D's crossed forearms on the left. BLUE FLASH; D shoots backward. The closed steel doors rotate back into the left wall.

20.0–21.0 — Tight dolly beside sliding D. D plants his left sneaker among walnut splinters and snaps his right thumb against his middle finger. A thin gold outline of two approaching headlights burns across his round lenses.

21.0–21.5 — Extreme exterior frontal view. An unbranded silver sports car with a conspicuously empty front plate recess launches through open air toward the conference room's intact rear windows. Both front wheels spin inside gold rings.

21.5–22.5 — Low interior camera racing ahead of the silver car. The car crashes through the entire rear window wall. WHITE FLASH; glass and steel mullions erupt inward around E's raised forearms. The whole rear wall remains missing.

22.5–23.5 — Side tracking beside the silver hood. E catches the approaching car with both palms against its hood. BLUE FLASH; his black dress shoes plow through walnut rubble while the car pushes him toward D.

23.5–24.0 — D'S POV through round glasses. E's determined eyes rise above the approaching silver hood. D raises his empty right thumb and index finger around the car's apparent width.

24.0–25.0 — Impossible architectural pullback. D spreads his right thumb and index instead of closing them. GOLD FLASH; the conference floor stretches into a steep ramp, the left wall bends inward and the entire silver car shrinks to toy size between E's outstretched palms.

25.0–25.5 — Extreme close-up of E's hands. E's palms clap together around empty air as the tiny silver car slips between them and rolls away into the demolished walnut timber. E's eyes widen.

25.5–26.5 — Exterior side view through the missing rear wall. D sweeps his right arm upward. The distorted stone floor curls outward like a giant springboard and launches D left and E right through the open rear wall into daylight.

26.5–27.5 — Ultra-wide aerial tracking alongside the tower. D presses his right palm against the passing glass facade. Gold contours bend an entire vertical strip of skyscraper into a colossal upward-curving ramp beneath both fighters.

27.5–28.0 — E'S POV through rectangular glasses looking down. E plants both dress shoes against the curved glass facade and skates upward along it. The city drops away beneath his soles.

28.0–29.0 — Rooftop-level whip-pan. D pushes from the curved facade with his left sneaker while E pushes with his right dress shoe. Both vault over the parapet, D left and E right. The undamaged facade straightens; the conference room's rear wall remains missing.

29.0–30.0 — Frontal rooftop dolly braking into a perfectly sharp medium-wide frame. D lands screen left facing right on his bent left leg, right knee slightly raised, empty right palm touching the concrete, empty left hand behind his hip. E lands screen right facing left in a low squat on both black dress shoes, empty left palm touching the roof, empty right fist beside his cheek. Both pairs of glasses on. Intact flat concrete rooftop, low parapet, enormous circular ventilation fan recessed at rear center, sunlit skyline and layered white clouds. No active energy, no flash, no motion blur. Finish sharply at 30.0.
```


### Kling prompt, part 4 of 4（原文）

```text
OPENING FRAME
Perfectly sharp medium-wide rooftop frame. D screen left facing right on his bent left leg, right knee slightly raised, empty right palm touching the concrete, empty left hand behind his hip. E screen right facing left in a low squat on both black dress shoes, empty left palm touching the roof, empty right fist beside his cheek. Both pairs of glasses on. Intact flat concrete rooftop, low parapet, enormous circular ventilation fan recessed at rear center, sunlit skyline and layered white clouds. No active energy.
Below: the top office has intact ceiling and rear windows, rectangular glass floor panel missing, open wooden closet filled with black turtlenecks, intact left desk with black phone and empty apple bowl, intact refreshment counter without pie, intact aquarium containing a metallic crumb on its steel pedestal. Intact central workstation with CRT, keyboard and wired single-button mouse. Single empty swivel chair beside it.
Conference room beneath the rectangular opening: demolished walnut table, scattered glass, cash, abandoned money sack and tiny silver car among timber, destroyed right presentation screen, closed steel elevator doors left, entire rear window wall missing. Tower upright.

PROMPT PART 4 — LIGHTS OUT / BLUE SCREEN / ONE MORE THING
Duration: exactly 30 seconds. 16:9 landscape. Execute every shot in chronological order at its specified local time. Hard cuts at the specified boundaries.

LOOK
Hand-drawn Japanese anime. Gritty theatrical 2D realism. Anatomically precise hands and weight shifts, expressive fine tapering ink, rough little dry-brush accents, incisive planes of cel shadow across the eyes, restrained film grain.

FIGHTERS
D — Designer, screen left facing right. Tall, lean, angular face, prominent cheekbones, light stubble, high receding hairline, closely cropped salt-and-pepper hair, thin round wire-frame glasses. Black long-sleeved mock turtleneck, medium-blue straight-leg jeans, black socks, gray-and-white lace-up running sneakers. Economical movements, extraordinary precision, dry composure. Gold energy.
E — Engineer, screen right facing left. Average build, slightly rounded shoulders, clean-shaven softly lined face, thick wavy brown hair, large rectangular metal-frame glasses with rounded corners. Light-blue crew-neck sweater with ribbed cuffs and hem over a blue-and-white striped collared shirt, dark charcoal trousers, black lace-up dress shoes. Relentless combinations, ingenious counters, mischievous confidence. Electric-blue energy.
Preserve their exact faces, proportions, clothing, glasses and footwear throughout. Both pairs of glasses stay on. Express emotions through eyebrows, eyes and closed-mouth expressions. Never bare teeth.

PLACE
Flat concrete skyscraper roof, low parapet, enormous circular metal ventilation fan at rear center. Bright daylight over a dense metropolitan skyline and layered white clouds.
Directly beneath the fan: the top office's clear foreground fighting aisle. Warm daylight through Venetian blinds, ivory acoustic ceiling, gray-blue carpet.
Left: intact beige desk holding black touchscreen phone and empty apple bowl, open wooden closet filled with identical black turtlenecks.
Right: intact refreshment counter without pie and intact aquarium containing a tiny metallic crumb on a steel pedestal.
Center: one intact beige workstation with CRT, keyboard and wired beige single-button mouse. Exactly one empty dark upholstered swivel chair on five casters beside it.
Large rectangular floor opening behind the workstation exposes demolished conference-room timber and the missing rear window wall downstairs.
The fighters break through the fan into the foreground aisle, never through the chair or workstation. The final collision removes the entire roof and rear wall and flattens the side furniture, leaving the central workstation and chair standing. No additional people. Nobody wins.

CAMERA AND EDITING
The opening rooftop exchange is the fastest hand-to-hand passage of the fight. Use continuous combination shots with distinct ordered contacts, readable alternating limbs and cumulative recoil. In darkness, exact color-coded motion trails describe every strike.
The false calm from 10.0 to 15.0 must feel sincere. Gentle moving close-ups, almost suspended dust, soft hand gestures and no aggressive camera shake. At 15.0 the smallest possible movement initiates the largest possible attack.
Alternate fighter POV through the assigned glasses rims, rotating mechanical cameras, impossible vertical tracking, extreme exterior wides, skyline-scale shockwaves and an intimate final close-up.
D screen left facing right, E screen right facing left in grounded shared shots. Establish these positions immediately after returning to the office. Preserve left-right orientation even during the darkness.
Every cut advances the story. The final three seconds contain several separate moving shots. End precisely on two fingertips meeting above the still-empty chair.

EFFECTS
All effects hand-drawn in 2D. GOLD FLASH, BLUE FLASH and WHITE FLASH mean exactly two full-screen frames of the named color at impact, immediately revealing the physical consequence. Gold belongs to D, electric blue to E, white to simultaneous and environmental impacts. Individual combination contacts receive sharp local ink stars; the finishing contact receives the full-screen flash. Major hits receive a graphic silhouette, pressure ring, large readable debris and lens recoil.
E's sun-dimming power covers the visible sun with a flat blue disk. The environment becomes completely black; during darkness show only thin gold and electric-blue contour drawings of moving limbs, glasses highlights, colored trails and contact bursts. No ambient illumination. The sun returns when the disk breaks.
E's blue-screen crash replaces the entire world with one flat solid electric-blue field. The immobilized target is drawn as a dark blue rigid silhouette in the exact interrupted pose. No lettering, icons or interface decoration. A tiny floating blue hourglass identifies the stalled fighter after reality returns.
D's final one-more-thing gesture is a single raised index finger followed by an unexpected ordinary beige wired mouse from behind his back. One physical mouse projects a colossal solid gold mechanical mouse and arrow cursor. Holding the button grabs E; dragging moves him; releasing drops him.
E's ultimate counter produces a connected cascading staircase of blank translucent blue rectangular panes. The panes compress together under pressure, expanding the collision far beyond both fighters' control.
Never duplicate either fighter, chair or workstation. No dialogue, subtitles, lettering, readable screens, logos, blood, rain or live-action imagery. Additional imaginative hand-drawn effects permitted.

SOUND
Synchronized sound effects only: hits, impacts, crashes, whooshes, footsteps, breaking objects. No background music, no score, no soundtrack, no dialogue, no narration.

SHOT TIMELINE — LOCAL SECONDS

00.0–00.5 — Concrete-level lateral launch. D drives his left sneaker against the roof while E drives his right dress shoe against it. WHITE FLASH; twin dust cones propel them together.

00.5–02.0 — Tight tracking beside the ventilation fan. E delivers a left jab, right cross and left roundhouse kick. D brushes the jab aside with his right palm, ducks the cross and catches the kick against his left forearm. BLUE FLASH; D skids one full step left.

02.0–03.0 — Low upward orbit. D immediately counters with a right body hook, left palm strike and rising right knee. E checks the hook with his right elbow and deflects the palm with his left hand; the knee strikes his guard. GOLD FLASH; E lifts backward.

03.0–03.5 — Extreme close-up against the sun. E raises his empty right thumb and index finger around the distant solar disk and pinches them together. A flat electric-blue circle snaps over the sun.

03.5–04.0 — Ultra-wide skyline view. E closes his right fist. The sun disappears behind the blue disk, sweeping complete blackness across the city and rooftop.

04.0–05.5 — Black-background lateral tracking, only colored contour drawings visible. E's blue left jab and right cross collide with D's alternating gold right and left palms; D's gold right hook immediately meets E's blue left forearm. Three distinct contact stars build into WHITE FLASH.

05.5–06.5 — Ankle-level moving darkness shot. D's gold left sweeping kick forces E's blue right foot upward. E counters in midair with his blue left heel against D's rising gold right shin. WHITE FLASH; two opposing pressure crescents tear upward.

06.5–07.0 — Vertical view toward the invisible sky. D's rising gold right fist drives a pressure spear through the blue disk covering the sun. GOLD FLASH; the disk shatters and full daylight floods the roof.

07.0–07.5 — Extreme close-up on E's descending left palm. E slaps the concrete with his left hand. BLUE FLASH; a flat blue square-pattern wave races beneath D's airborne right fist.

07.5–08.5 — Fast orbit inside a completely solid electric-blue world. D freezes as a rigid dark-blue silhouette, right fist one centimeter from E's glasses. E casually leans aside and raises his empty right hand to snap his fingers.

08.5–09.0 — Macro on E's right fingertips. E snaps his right thumb against his middle finger. The blue world fractures around him instead; his own body locks rigid in the snapping pose beneath a tiny blue hourglass. D regains motion.

09.0–09.5 — Rotating fan-hub camera in restored daylight. D plants his right sneaker on the spinning ventilation hub and whips his left heel into frozen E's chest. GOLD FLASH; E's rigid body drops through the fan grille.

09.5–10.0 — Interior office camera retreating from the foreground aisle. The entire fan collapses into a large circular ceiling opening. D lands left on both sneakers facing right; frozen E lands upright on the right facing left, right fingers touching beneath the hourglass. WHITE FLASH; concrete fragments scatter away from the intact chair.

10.0–11.0 — Gentle moving portrait beside the circular ceiling opening. D approaches from the left with his empty right fist raised toward frozen E's glasses. His fist stops a centimeter away; the gold knuckle glow dwindles and his eyes soften.

11.0–12.0 — Delicate over-E's-shoulder close-up. D opens his right fist and gently brushes white plaster from E's wavy hair. E remains rigid, right fingertips touching beneath the blue hourglass. A single plaster flake drifts down.

12.0–13.0 — Slow downward crane. D straightens E's striped shirt collar with his empty left hand. E's right fingers remain touching; the blue hourglass turns slowly above his head.

13.0–14.5 — Quiet lateral dolly beside the intact workstation. D draws the single empty swivel chair backward with his right hand and turns its seat invitingly toward E. His left hand passes discreetly behind his back beside the workstation. The casters settle; D smiles graciously.

14.5–15.0 — Intimate close-up reflected in E's rectangular lens. The final grain falls through the blue hourglass. E's right fingers separate as the hourglass vanishes; his eyes settle gratefully on the offered chair.

15.0–15.5 — Sudden frontal push toward D. D releases the chair with his right hand and raises exactly one empty right index finger. A tiny gold glint crosses his round glasses; his left hand stays concealed behind his back.

15.5–16.0 — Extreme close-up behind D's left hip. D reveals the ordinary beige wired single-button mouse in his left palm. Its long cord curves back to the intact central workstation.

16.0–16.5 — Tight reaction through the chair back. E's approaching left hand stops just above the empty seat. His eyes follow the mouse cord toward D; his grateful smile disappears.

16.5–17.5 — Violent frontal pullback. D presses the beige mouse button with his right index finger, mouse held in his left palm. GOLD FLASH; an enormous solid gold arrow cursor erupts beneath E's shoes, lifting him away before he can sit.

17.5–18.5 — Vertical camera chasing E through the circular ceiling opening. D drags his right index forward along the beige mouse held in his left hand. The arrow carries E high above the tower, leaving a gold acceleration cone.

18.5–19.0 — Arrowhead-mounted camera looking backward. Airborne E plants both black dress shoes on the gold cursor and stretches his empty arms sideways for balance. His frightened eyes become calculating.

19.0–20.0 — Rolling exterior aerial. E crouches and grips the arrowhead with both hands, converting the enormous cursor into a diving surfboard. Its gold nose turns straight toward the circular roof opening.

20.0–20.5 — D'S POV through round glasses from beneath the ceiling hole. E dives toward the office gripping the arrowhead with both hands. D holds the beige mouse in his left palm, right index pressing its button.

20.5–21.0 — Mechanical macro on D's right fingertip. D releases the beige mouse button in his left palm. The solid gold arrow vanishes instantly, leaving E falling alone.

21.0–22.0 — Falling camera beside E. E spreads both empty palms outward. Two luminous blue rectangular panes open beneath his shoes and extend into a deep connected staircase of descending windows aimed at the office.

22.0–22.5 — Interior upward close-up. D transfers the physical beige mouse into his right hand and spreads his empty left thumb and index around it. A gold mechanical contour appears across the office ceiling.

22.5–23.5 — Explosive backward dolly through the foreground aisle. D widens his left thumb and index while gripping the beige mouse in his right hand. An immense projected gold one-button mouse expands beneath E's descending blue staircase, its enormous button facing skyward.

23.5–24.0 — Extreme mechanical cross-section perspective. D depresses the physical mouse button with his right index finger. The gigantic projected button sinks beneath E's two dress shoes and the lowest blue pane; opposing powers compress into a single white point.

24.0–24.5 — Rooftop-level impact view. E drives both heels downward as the colossal gold button springs upward. WHITE FLASH; the collision tears the remaining concrete roof completely away from the top office.

24.5–25.5 — Exterior camera racing backward over the city. A gold-blue pressure sphere expands from the roofless office, expelling the entire rear wall and crushing the left desk, open closet, right refreshment counter and aquarium into low side wreckage. WHITE FLASH; the central workstation and single chair remain standing.

25.5–26.0 — Tight orbit inside the pressure sphere. E pushes both palms against the descending blue panes while D grips the beige mouse in his right hand and pinches inward with his left fingers. Their powers buckle outward uncontrollably; both fighters' eyes widen together.

26.0–27.0 — Extreme aerial retreat above the cloud deck. The compressed gold projection and electric-blue windows erupt into one monumental white-core vertical column above the tower. Concentric gold-blue rings punch an enormous circular opening through the clouds and race beyond the skyline.

27.0–27.5 — Abrupt mechanical macro. The tiny beige mouse button pops free beneath D's right index finger. D releases the broken mouse from his right hand; the projected gold mouse and blue panes extinguish instantly.

27.5–28.0 — Symmetrical wide recoil in the roofless office. The collapsing pressure throws D left and E right onto the carpet in seated positions, hands empty. WHITE FLASH; the single empty chair spins between them beside the intact workstation. Open sky, missing rear wall, flattened side furniture and rectangular floor opening behind.

28.0–28.5 — Carpet-level tracking through spinning chair spokes. Seated D's right sneaker and seated E's left dress shoe press against opposite casters. Both wheels stop together with a tiny rubber compression.

28.5–29.0 — Short foreground arc over the stationary empty chair back. D left and E right lift their eyes toward each other, exhausted and incredulous. Behind them: open sky, missing rear wall, flattened side furniture, intact workstation and rectangular floor opening.

29.0–29.5 — Intimate rapid dolly along the chair upholstery. Seated D extends his empty right hand from the left while seated E extends his empty left hand from the right. Their index fingers accelerate toward one point above the empty chair back.

29.5–30.0 — Extreme frontal close-up matching the opening confrontation. D's right index fingertip enters from the left and E's left index fingertip enters from the right. They meet precisely above the single empty chair back at 30.0, gently flattening against each other. No flash, no magic. Their determined eyes remain recognizable behind round and rectangular glasses in the shallow-focus background. Sunlight streams through the missing roof and rear wall. Finish sharply on fingertip contact. Nobody gets the chair.
```

