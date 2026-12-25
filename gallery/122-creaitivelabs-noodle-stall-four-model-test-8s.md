# 122｜同一提示词四模型对照：雨夜面摊三镜 8 秒（@CreaitiveLabs）

![首帧](../assets/gallery/122-creaitivelabs-noodle-stall-four-model-test-8s-firstframe.jpg)

- **原作者**：ReAiLity Labs（[@CreaitiveLabs](https://x.com/CreaitiveLabs)）
- **原帖与视频直达**：[https://x.com/CreaitiveLabs/status/2136294045928300551](https://x.com/CreaitiveLabs/status/2136294045928300551)
- **作者公开提示词的帖子**：同上（长文章末尾「The prompt」小节全文公开）
- **热度**：原帖 0 赞 / 57 查看（2026-12-25 约 11:16 FxTwitter 核查，原帖 2026-12-25 10:52 发布）
- **模型与规格**：同一文生视频提示词四模型对照（本地 MiniMax H3 / Seedance 2.6 Flash / Seedance 2.6 / Kling 4.5 Preview），每模型 8 秒单次生成、首抽未重抽，合辑 32.0 秒 1280×720 四宫格；Kling 4.5 Preview 为 1080p，经 OpenArt credits 生成，作者按 API 价估算约 $1.97/条；提示词全文 1,604 字符，三镜 + Sound 一段
- **核心标签**：`模型对照` · `文生视频` · `三镜切点` · `招牌文字` · `成本对照`

> 出处说明：作者在长文章末尾完整公开提示词，下方逐字嵌入，未删改（FxTwitter 长文章原文核对）。公开的是带 [Shot] 标签版，作者说明 Kling 与 Seedance 版为去掉 H3 专用标签、其余逐字相同，未单独贴出 Kling 版原文。无付费合作标注，无 IP 参考，场景与人物为作者原创。封面取约 1.5 秒 Kling 格火焰帧裁 4:3，首帧取约 0.5 秒 Kling 格原生比例，已 ffmpeg 压缩（宽上限 1152、-q:v 6）。

---

## 一、为什么这条值得收（可复用心法）

1. **纯文生对照，不给首帧兜底**
   没有起始图、没有参考照，厨师、摊位、灯光、招牌全靠文字。作者的理由成立：首帧会替模型把人物、构图、招牌都定好，弱模型也显得不弱。想测一个模型自己设计场景和保持人物一致的能力，文生对照比图生对照更狠。
2. **一镜一个难点，专挑易翻车处**
   三镜分别压火焰、双手挑面入汤、人物推碗说话，另加一块必须拼对的 LUCKY NOODLES 霓虹招牌。火、手、面条、可读文字、跨镜同脸，全是生成视频的常见翻车点。写测试提示词就该这样选场景：每镜只考一件事，成败一眼能判。
3. **切点写法和官方建议不同，作者自己点明了**
   提示词用 At 3 seconds, the camera cuts to 写切点，而不是两家付费模型指南建议的 0-3s 时间区间。作者明说这可能更照顾本地模型、付费模型换成区间写法也许更好。抄结构时注意这个变量，别把对照结果当模型上限。
4. **Kling 格的得失很具体**
   作者评价 Kling 4.5 Preview 特写最好，霓虹在汤面反光、脸最真实；但招牌被厨师挡住拆成两半。招牌这种要完整读出的元素，提示词只写位置（柜台上方）不够，还得写清人物与招牌的遮挡关系。
5. **成本账算到每分钟**
   本地 $0（不含已有的 RTX 4090 和约两分钱电费，渲染 37 分钟），Kling 4.5 Preview 约 $1.97/条、$14.76/分钟。作者的结论可直接借用：要一次到位付费，要大量试错本地。数字为作者 2026 年 12 月自报的 API 价，未独立核实。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/CreaitiveLabs/status/2136294045928300551](https://x.com/CreaitiveLabs/status/2136294045928300551)

```text
[Shot 1] Live-action, cinematic, 35mm anamorphic film look with fine grain. A medium-wide shot frames a narrow night-market noodle stall in the rain, wet asphalt in front of it reflecting pink and teal neon. Above the counter a glowing neon sign reads "LUCKY NOODLES". Behind the counter stands a cook in her sixties with short silver hair, a dark blue apron and rolled-up sleeves. She tosses noodles in a black steel wok, and a tall orange flame bursts up around it, lighting her face and the falling raindrops. The camera pushes in at slow speed toward the wok.

[Shot 2] At 3 seconds, the camera cuts to an extreme close-up of her weathered hands lifting a tangle of glossy noodles with wooden chopsticks out of the wok and lowering them into a white ceramic bowl of clear broth. Steam curls upward, broth ripples and small droplets splash on the rim. The camera holds a static shot with shallow depth of field.

[Shot 3] At 5.5 seconds, the camera cuts to a medium close-up of the same silver-haired cook in the dark blue apron, neon light on her cheeks and steam drifting past. She slides the bowl forward across the counter toward the camera, looks up and smiles warmly. The elderly woman with a warm, slightly raspy voice says in English: "Eat while it's hot." The camera pushes in with small amplitude at slow speed.

Sound: Steady rain patters on a canvas awning and wet pavement over a low murmur of a night-market crowd. The wok flame roars and oil sizzles sharply, then broth splashes softly into the bowl. The ceramic bowl scrapes across the wooden counter near the end. No background music.
```
