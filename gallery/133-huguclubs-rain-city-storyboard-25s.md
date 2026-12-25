# 133｜雨城双姝对决，分镜板逐格锚定 25 秒（@HuguClubs）

![首帧](../assets/gallery/133-huguclubs-rain-city-storyboard-25s-firstframe.jpg)

- **原作者**：JamesL（[@HuguClubs](https://x.com/HuguClubs)）
- **原帖与视频直达**：[https://x.com/HuguClubs/status/2136551553419145378](https://x.com/HuguClubs/status/2136551553419145378)
- **作者公开提示词的帖子**：[https://x.com/HuguClubs/status/2136551555054907441](https://x.com/HuguClubs/status/2136551555054907441)（原帖自回复）
- **热度**：原帖 0 赞 / 8 查看（2026-12-26 约 04:35 FxTwitter 核查，原帖 2026-12-26 03:56 发布）
- **模型与规格**：原帖只标 #Kling45Preview，未写平台；成片 25.0 秒、横屏 16:9（1920×1080）；提示词帖全文 6942 字符，9 个镜头时间码 0–25 秒
- **核心标签**：`分镜板锚定` · `逐格对应` · `雨夜打斗` · `水滴转场` · `声音收束`

> 出处说明：无付费合作标注。作者说明可绑定资产、也可直接文生视频；提示词引用的两张分镜板图（Rain-City-V6-01-15.jpg / 16-30.jpg）未随帖单独公开，复用时需自备分镜板或改文生。首帧图未单独公开，取成片约 0.5 秒帧；封面取约 18 秒双人对冲帧裁 4:3。图片 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **先锚定资产，再写镜头**
   开头 Asset Anchoring 把两张分镜板共 30 格逐格点名角色与场景，后面每个镜头只引用格号。角色长相不用在每镜重复描述，模型对着格子找人。
2. **镜头表就是格号表**
   9 个镜头各带时间码和对应的分镜格范围，时长分配和画面内容一一对上。分镜板先行时，提示词退化成调度表，反而更稳。
3. **用水滴做跨格连接**
   第 6 镜专门用一滴水把不相邻的两格接起来，雨夜题材里现成的转场物。跳格子时给一个物理媒介，比硬切顺。
4. **声音段收在水滴上**
   结尾环境声抽空、只剩一滴水声，和转场的水滴呼应。打斗片的声音收束点写死在提示词里，不靠后期。
5. **文生也能跑的退路写在帖子里**
   作者明说不绑资产也能直接文生。同一条提示词两种用法，粉丝没分镜板也能先试文生版看调度。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/HuguClubs/status/2136551555054907441](https://x.com/HuguClubs/status/2136551555054907441)

```text
Please feel free to bind any assets, or you can also just use text-to-video directly.
--prompt--
**Asset Anchoring**

**[Rain-City-V6-01-15.jpg]** Image 1, panels 01–15.  
The silver-haired woman in the yellow jacket in 02, 06, and 14 is Shark Sister. In 03, 07, and 15, note her blue-gray shark tail and white boots with black accents. In 08 and 09, observe the direction of her kicks. The black-hooded woman in 05, 11, and 12 is the Twin-Horned General. 11 fixes her mouth corner and the brim of her hood; 12 and 13 establish her black-steel mechanical left hand. In 15, the figure suspended on the left is Shark Sister; the one on the right gripping her right boot is the General.

**[Rain-City-V6-16-30.jpg]** Image 2, panels 16–30.  
16 continues directly from Image 1 panel 15; the General’s left hand is still gripping the same right boot. The bare hand in 19, the shark tail in 21, and the silver hair, blue eyes, and fangs in 22 all belong to Shark Sister from Image 1 panel 02. 23 is the same Twin-Horned General from Image 1 panel 11: black horns, gold shoulder tassels, dark-red cape lining, and eye-covering hood brim remain consistent. In 26, the yellow sleeve extending from the left is Shark Sister’s right bare fist; the right side with the red line is the General’s left mechanical fist. The water droplet in 30 reflects the red light from Image 1 panel 08.

Both images are laid out in three columns and five rows; read left to right, row by row. Only these two adult women appear. Open directly into the live-action bridge scene of panel 01, full-frame single shot. Numbers and grid lines are only for reading the reference boards. Between key poses, connect naturally according to force, weight, and line of sight.

---

**Storyboard Concept**

Approx. 25 seconds, 16:9, 24 fps. Japanese theatrical 2D hand-drawn animation. Midnight cargo port. Black steel elevated tracks cut through cold blue-green rain fog. Warm white train windows sweep past behind the two figures. Close-ups use thick-and-thin ink lines and hard-edged shadows; distant shots press the city into the rain. Let the viewer first see a red light between the boot tip and the armored forearm, and remember that one kick was stopped. When the red light appears again between the fists, neither of them pulls back.

**Shot 1 | 0–2.9 s** — Follow 01–04.  
Skim past the red light housing and dive down to the track surface. The General drives a punch into the yellow sleeve. Shark Sister’s back and shoulder slam into a support pillar; she uses the impact to flip. Cut inside the glass curtain wall: the white boot sole comes straight at camera, cracks spidering outward from the heel. She kicks off; shattered glass is still falling.

**Shot 2 | 2.9–5.1 s** — Follow 05–08.  
Look past the General’s gold shoulder tassels as Shark Sister reverses. Track low along the water, following her fingertips. Her left foot plants and takes the weight, tail fin counters, right boot sweeps toward the side of the head. The General raises her arm and blocks the high line. Cut to extreme close-up: the white boot tip stops one palm’s width in front of the forearm guard. Through the rain threads, that small red glow is still visible.

**Shot 3 | 5.1–7.2 s** — Follow 09–12.  
The right boot lands and shatters the red light’s reflection. Force travels through the hip into the right fist, striking under the raised elbow into the abdominal armor. The General’s mouth corner actually lifts. The yellow sleeve has barely pulled back when the right knee rises again. In the foreground, five steel fingers are already open.

**Shot 4 | 7.2–9.9 s** — Follow 13–17.  
The mechanical left palm rises from below and cups the boot heel. Steel fingers close; a thin red electric arc races along the wrist line to the boot buckle. Shark Sister reaches and grabs empty air; her left foot is also lifted off the rail. Follow the turn past the General’s shoulder for half a circle, using the cape’s sweep across frame to cut to a direct overhead view. The yellow-clad shoulders and back slam down and crack the rail sleeper; only then do the steel fingers release.

**Shot 5 | 9.9–12.3 s** — Follow 18–20.  
Under the bridge, low-angle looking up. Debris and the yellow jacket fall together through the broken opening. A bare hand suddenly catches the wet beam; fingertips slip a short distance before the other hand follows. Cut to extreme long shot: she hangs beneath a large span of black steel beams while a ferry slowly passes in the distance.

**Shot 6 | 12.3–14.5 s** — Use the water droplet from 30 to connect to 21.  
Rain continues to fall all around, but only the single droplet reflecting the red light rises and re-attaches to the lamp housing. Cut back to the beam edge: water streams reverse along the outer side of the tail fin. Shark Sister contracts her core, presses with her palm, and uses this counter-current to flip up onto the intact track beside her.

**Shot 7 | 14.5–17.4 s** — Follow 22, 23.  
Thumb wipes blood from the corner of the mouth; the ice-blue eyes flash once. Slowly push in. Hold for one second as the glint fades, revealing her fangs. Cut to low angle: the General raises the same hand that just gripped the boot to chin level; steel fingers close segment by segment. The final finger locks just as the train roars past.

**Shot 8 | 17.4–19.3 s** — Follow 24–26.  
Across the broken bridge, both start running at the same moment. Yellow sleeve pulls left; red cape flares right. Close to shoulder level, then cut between the two fists. The red light is again dead center. At approximately 18.7 s, bare fist and steel fist collide at equal height; the red point vanishes. Fist faces lock; rain bursts upward and downward from the seam.

**Shot 9 | 19.3–25 s** — Follow 27–30.  
Cut to black. Only a single vertical white slit remains. Hold still for a moment, then cut between two buildings: a cold white point of light is visible on the bridge. Cut again to a distant view of the port city; a thin white rain ring spreads outward along the rooftops. When the rain ring passes the front row of buildings, the explosion finally arrives. Return to the same lamp housing. This time the water droplet elongates downward, carrying that point of red light as it detaches. Cut to black.

---

**Sound Design**

Rain runs continuously across the bridge surface. High sweeps are only wind-cutting air. The dull impact of the abdominal armor is heard only after the right boot strikes water. Steel fingers locking the boot produce a short electric discharge. Under the bridge, only residual vibration in the steel beams and distant rain remain. After the eye glint, let the rain re-emerge; the sound of the gauntlet closing leads into the train. The fist collision is a hard impact, then all ambient sound is stripped away. The distant explosion decays naturally; at the end, only a single drop of water is heard. No dialogue, no BGM, no subtitles.
```
