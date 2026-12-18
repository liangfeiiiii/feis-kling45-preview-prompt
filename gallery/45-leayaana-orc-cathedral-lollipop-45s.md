# 45｜45 秒兽人大教堂夺棒棒糖 Orc Cathedral Lollipop（@leayaana）

![首帧](../assets/gallery/45-leayaana-orc-cathedral-lollipop-45s-firstframe.jpg)

- **原作者**：Leayana（[@leayaana](https://x.com/leayaana)）
- **原帖与视频直达**：[https://x.com/leayaana/status/2133624380936863798](https://x.com/leayaana/status/2133624380936863798)
- **作者公开提示词的帖子**：[https://x.com/leayaana/status/2133624701117444292](https://x.com/leayaana/status/2133624701117444292)（原帖自回复，完整 JSON）
- **热度**：13 赞 · 413 播放（2026-12-19 04:24 FxTwitter 核查）
- **模型与规格**：Kling 4.5 Preview · `45 秒` · `4:3` · 无参考图 · 真人奇幻大片质感，紫发精灵游侠闯兽人守卫的大教堂，只为夺走宝箱里的粉色棒棒糖
- **核心标签**：`JSON提示词` · `16镜时间码` · `第一人称段落` · `反差叙事`

> 出处说明：作者在原帖自回复公开完整提示词。原帖正文带 Picsart 平台推广语和引流链接，成片左下角有 Picsart 水印，属平台推广倾向，已在此注明；无付费合作标注，无 IP 参考。提示词全文 6,600 字符。

---

## 一、为什么这条值得收（可复用心法）

1. **反差目标撑起全片**
story 字段一句话讲清：千军万马守的宝藏是一根粉色棒棒糖。目标越小，排场越大，45 秒的追逐和潜入都有了喜剧张力，不需要对白解释。
2. **角色字段分开锁外观**
elf / captain / shaman / army 四个角色各写 look、outfit、gear、personality。精灵的紫发、圆框眼镜、雀斑、耳骨钉逐项点名，16 镜里人物不漂移靠的就是这份清单。
3. **第一人称只用在中段**
12–24 秒四镜切第一人称跑酷跳梁，观众跟着她进教堂；前后用第三人称交代军队和结局。视角切换写在每镜 camera 字段里，节奏有呼吸感。
4. **色彩在 style 里先分配**
冷灰雪原打底，绿色魔法、粉色糖果、紫色烟雾三个高饱和点各归一个叙事节点。style.color 一句写完，全片色点不乱。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/leayaana/status/2133624701117444292](https://x.com/leayaana/status/2133624701117444292)

```json
{
  "model": "Kling 4.5 Preview",
  "type": "photorealistic cinematic fantasy short film",
  "aspect_ratio": "4:3",
  "duration": "45 seconds",
  "fps": 24,
  "story": "a purple haired elf ranger fights her way through a snowy ruined city full of orcs, breaks into a cathedral, opens a guarded chest and takes the treasure inside, a pink lollipop, then vanishes in purple smoke right in front of the orc captain and his army",
  "style": {
    "look": "live action fantasy blockbuster, practical prosthetic makeup, real costumes and props, no cartoon look",
    "color": "cold desaturated winter palette, white stone, gray sky, accents of green magic, pink candy and purple smoke",
    "light": "overcast daylight outside, volumetric god rays inside the cathedral, warm golden glow from the chest",
    "texture": "real skin with pores, worn leather, rusted metal, wet snow, subtle film grain"
  },
  "characters": {
    "elf": {
      "look": "young female elf ranger, beautiful natural face, shoulder length messy violet purple bob, pointed ears with a silver leaf ear cuff, round thin metal glasses, freckles, three small silver bar piercings on the cheekbone, soft green eyes",
      "outfit": "dark green hooded wool cloak with gold leaf embroidery, fitted dark green leather tunic, brown leather straps, dark leather gloves, tall worn leather boots",
      "gear": "carved wooden recurve bow, leather quiver with fletched arrows",
      "personality": "fearless, playful, always one step ahead"
    },
    "captain": {
      "look": "massive bald orc captain, grayish olive scarred skin, heavy brow, small lower tusks, short stubble beard",
      "outfit": "layered rusted iron plate armor, large pauldrons, chainmail sleeves, bronze sun brooch on the chest, torn dark red cloak",
      "gear": "long rusted straight sword"
    },
    "shaman": {
      "look": "ancient orc shaman, long gray stringy hair, braided gray beard with bronze rings, small tusks, deep wrinkles",
      "outfit": "ragged layered dark wool robes, maroon inner robe, rope belt with fang and stone charms",
      "gear": "twisted wooden staff with a glowing green crystal caged in roots"
    },
    "army": "dozens of orc soldiers with green skin, brown and green leather armor, short swords"
  },
  "location": {
    "city": "ruined medieval city of white limestone, collapsed roofs with exposed timber, rubble, light snow on everything, black smoke rising from fires, snowy mountains in the distance, stormy gray sky",
    "cathedral": "enormous white gothic cathedral with a tall spire, rose window, flying buttresses and a wide stone staircase",
    "hall": "dark cathedral interior, tall columns, broken stained glass windows, snow on the stone floor, god rays from above, a stone pedestal in the center with an ornate carved chest"
  },
  "shots": [
    {
      "time": "0-3s",
      "shot": "medium shot, the elf kneels on a snowy rooftop and draws her bow, aiming down at the street, wind moving her hair and cloak",
      "camera": "slow handheld push in"
    },
    {
      "time": "3-6s",
      "shot": "an orc soldier runs toward the camera between ruined houses, an arrow flies past him",
      "camera": "fast tracking shot, heavy motion blur"
    },
    {
      "time": "6-9s",
      "shot": "the shaman raises his staff on the rooftop, a green glowing spell shatters a gothic window into glowing shards, the elf ducks behind the wall",
      "camera": "over the shoulder shot from behind the elf"
    },
    {
      "time": "9-12s",
      "shot": "wide shot of the street leading to the cathedral, the captain in his red cloak leads the whole army running uphill",
      "camera": "high angle, slow forward move"
    },
    {
      "time": "12-15s",
      "shot": "first person view of the elf running and jumping across broken roofs, the army running below in the snow, her gloved hands in frame",
      "camera": "first person action camera, energetic movement"
    },
    {
      "time": "15-18s",
      "shot": "a green magic blast hits the roof right next to her, snow and roof tiles explode around the camera",
      "camera": "first person, camera shake"
    },
    {
      "time": "18-21s",
      "shot": "she runs along a broken wooden beam over the cathedral stairs full of orcs",
      "camera": "first person, fast forward motion"
    },
    {
      "time": "21-24s",
      "shot": "she leaps from the beam and falls into the dark cathedral hall, arms spread, the window light far ahead",
      "camera": "first person fall, wide angle"
    },
    {
      "time": "24-27s",
      "shot": "the elf walks through the snowy hall in god rays toward the stone pedestal with the chest",
      "camera": "wide shot from behind, slow follow"
    },
    {
      "time": "27-30s",
      "shot": "close up, she lifts the lid of the ornate carved chest and warm golden light spills on her smiling face",
      "camera": "close up, slight push in"
    },
    {
      "time": "30-32s",
      "shot": "macro shot of a glossy pink swirl lollipop lying on red velvet inside the chest, golden light rays",
      "camera": "slow top down push in"
    },
    {
      "time": "32-35s",
      "shot": "she holds the lollipop up with a big smile, puts it in her mouth and closes her eyes happily",
      "camera": "close up portrait, shallow depth of field"
    },
    {
      "time": "35-38s",
      "shot": "the cathedral doors burst open, the captain walks in with the whole army behind him and raises his hand to stop them",
      "camera": "over the shoulder from the elf, then frontal wide shot"
    },
    {
      "time": "38-40s",
      "shot": "the elf glances over her shoulder with the lollipop in her mouth, winks and shows a small metal token between her fingers",
      "camera": "close up"
    },
    {
      "time": "40-42s",
      "shot": "the token hits the floor and a thick cloud of purple smoke explodes and fills the hall, she is gone",
      "camera": "wide shot, static"
    },
    {
      "time": "42-45s",
      "shot": "the smoke clears, the captain leans over the empty chest, then slowly looks around and turns to the open door, confused, fade to black",
      "camera": "medium shot, slow push in, fade out"
    }
  ],
  "sound": "cold wind, footsteps in snow, arrow whoosh, green magic blast, roof tiles breaking, army roar, heavy doors opening, chest lid creak, soft magical shimmer, smoke burst, silence at the end",
  "negative": "cartoon, anime, 3d game render, plastic skin, deformed hands, extra fingers, bad anatomy, flickering faces, text, subtitles, watermark, logo"
}
```
