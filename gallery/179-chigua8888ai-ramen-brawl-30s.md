# 179｜拉面店混战里一碗面不洒 30 秒（@chigua8888ai）

![首帧](../assets/gallery/179-chigua8888ai-ramen-brawl-30s-firstframe.jpg)

- **原作者**：阿肥AIGC（[@chigua8888ai](https://x.com/chigua8888ai)）
- **原帖与视频直达**：[https://x.com/chigua8888ai/status/2137622511143784770](https://x.com/chigua8888ai/status/2137622511143784770)（2026-12-29 02:51 发布）
- **作者公开提示词的帖子**：[https://x.com/chigua8888ai/status/2137622716559884725](https://x.com/chigua8888ai/status/2137622716559884725)（02:52 作者自回复，含做法说明、英文原始提示词与中文翻译）
- **热度**：原帖 0 赞 / 36 查看 / 1 回复；提示词自回复 0 赞 / 97 查看（约 04:35 接口核查）
- **模型与规格**：作者自述在 Higgsfield 选 Kling 4.5 Preview 参考模式，上传女主照片、提示词里用 @ 选中对应「@图片 1」，只参考脸和发色；横屏 16:9、1080p、30 秒、开声音。成片 30.4 秒、1920×1080、24fps
- **核心标签**：`一镜到底` · `左手托盘锁` · `路线拆站` · `参考图只取脸` · `无配乐现场声`

> 出处说明：作者在自回复完整公开做法与提示词，下方逐字嵌入自回复全文（3847 字符，含英文原始提示词和作者自带中文翻译）。原帖标注付费合作，正文带 Higgsfield 推广链接，已注明；无已知 IP，女主为参考图人物。封面取成片 25 秒圆窗前巨人客人帧裁 4:3，首帧取 0.5 秒厨房托盘帧原生 16:9，均已 ffmpeg 压缩（宽上限 1152、-q:v 6）。与 gallery 152/155/160/163/168 同作者不同作。

---

## 一、为什么这条值得收（可复用心法）

1. **先写死一个不变动作**
   左手始终托着黑色圆盘、汤不洒。混战再乱，观众的视线锚点只有一个，模型也有一个每秒都要守的约束。
2. **路线拆成站点，镜头跟着站点走**
   厨房、门帘、凳子、隔间、圆窗五站，每站一个笑点和一个镜头位置：正面倒退、降到凳面高度、绕到身后。长一镜不靠形容词，靠地理。
3. **参考图只取脸和发色**
   服装、发型、动作全部文字指定，并在提示词第一行写明只参考什么。参考模式最常见的翻车是把参考图的衣服背景一起带进来，这条先堵住。
4. **人数和体型差写成数字**
   11 个闹事男人、客人约 3 米、筷子像火柴棍。数字让群演数量和喜剧比例可控，不靠「很多」「很高」。
5. **声音只留现场声，台词只有一句**
   无配乐，锅具、凳子、纸张、木屐逐项列出，最后碗落桌近乎无声再出一句日语台词。静默点就是 punchline 的落点。
6. **结尾用蒸汽收束**
   眼镜被热气蒸白，把「一碗面」的锚点从动作变成画面记忆点，30 秒的因果闭环。

---

## 二、完整原版提示词（可直接参考/复用结构）

作者公开原文：[https://x.com/chigua8888ai/status/2137622716559884725](https://x.com/chigua8888ai/status/2137622716559884725)

```text
怎么让观众在混战里一直盯着一碗面？

① 在 Higgsfield 视频页选 Kling 4.5 Preview，进入参考模式，上传一张女主照片。在提示词里用 @ 选中这张图，对应下文的「@图片 1」。原作只参考脸和发色，服装、发型和动作都用文字指定。

② 选横屏 16:9、1080p、30 秒，开启声音。社区原片为 1920×1080、24 帧/秒，文件时长约 30.38 秒。

③ 先写死一个动作：左手始终托着黑色圆盘。再把路线拆成厨房、门帘、凳子、隔间、圆窗，让镜头从正面倒退跟拍，降到凳面高度，再绕到她身后。原词要求一镜到底，成片的节拍比脚本快，约第 20 秒就能看见圆窗前的客人，最后两秒切到眼镜起雾的特写。

原始提示词

@图片 1 is SHINO: use only her face and hair colour.

Photorealistic live-action action-comedy, 30 seconds, ONE continuous handheld take. A waitress carries a full bowl of ramen through a long narrow old Japanese restaurant past eleven rowdy men and does not spill a drop. Tone: effortless, rhythmic, cool. Playful stunt choreography, nobody is hurt.

SHINO: the woman from @图片 1, low bun with two lacquer pins, dark-blue work kimono, sleeves tied with a white cord, short white apron, white split-toe socks, wooden sandals. Her left hand always holds a round black tray with a steaming bowl. THE ELEVEN: men in striped shirts with black armbands. THE GUEST: a gentle giant about 3 m tall, long curly dark hair, short beard, round glasses, long charcoal wool coat, cream scarf, brown leather gloves.

0:00–0:02 Steamy kitchen. A hand reaches at the lens; SHINO calmly catches the wrist. The soup tilts to the rim and settles.
0:02–0:06 Camera backs away ahead of her, her face to the lens. She spins the first man into hanging pans, trips the second, ducks, and the third stumbles into a rack of steel bowls.
0:06–0:11 Doorway. She pulls down the cloth curtain, drops it over two men and slips between them as they tangle; the third trips over them. The bowl hops and lands back on the tray.
0:11–0:15 Camera at stool level. She nudges one stool, the whole row spins, two men topple like dominoes.
0:15–0:19 Booth corridor. A man drops from a beam; she steps aside, guides him by the collar, and he rolls through a paper screen into his friend.
0:19–0:23 Camera circles her. The largest man lunges three times; she slips past with the tray above her head and tips him off balance with one open palm. Brief slow motion as he sits down hard. Behind him, a huge seated silhouette against a round window.
0:23–0:30 Camera follows her to a tiny low table and tilts up the GUEST. She kneels, serves the bowl without a ripple, smiles and says in Japanese: 「お待たせしました。」 He looks at the messy room, then at the bowl, and delicately picks up chopsticks that look like matchsticks in his hand. Steam fogs his glasses.

Wide lens, real motion blur, warm lantern light, backlit steam, cool blue evening light from the round window. Real weight and fabric, fine film grain, 24 fps, stable face and outfit, correct hands. Signs show simple pictograms only.

AUDIO: no background music, no score, no singing. Only natural location sound: bubbling stock, ringing pans, clattering stools, rustling cloth, tearing paper, wooden sandals on boards, breathing, near silence when the bowl touches the table, then her one spoken line.

中文翻译

@图片 1 是 SHINO，只参考她的脸和发色。

写实真人动作喜剧，30 秒，手持摄影一镜到底。女服务员端着满满一碗拉面，穿过狭长的日式老餐馆，经过 11 个闹事的男人，一滴汤都没洒。基调轻松、节奏明快、帅气。特技动作俏皮，无人受伤。

SHINO：@图片 1 中的女子，低发髻插两支漆簪，深蓝色工作和服，白绳扎袖，白色短围裙，白色分趾袜，木屐。左手始终端着黑色圆托盘，盘上是一碗冒着热气的面。11 名男子：条纹衬衫，黑色臂章。客人：身高约 3 米的温和巨人，深色长卷发，短胡须，圆眼镜，炭灰色羊毛长大衣，奶油色围巾，棕色皮手套。

0:00–0:02 热气腾腾的厨房。一只手伸向镜头，SHINO 从容抓住对方的手腕。汤晃到碗边又平静下来。
0:02–0:06 镜头在她前方倒退，她面朝镜头。她把第一个人转向挂着的锅具，绊倒第二个人，低头闪过，第三个人撞进放满钢碗的架子。
0:06–0:11 门口。她扯下布帘罩住两人，趁他们缠在一起时从中间穿过，第三人被他们绊倒。碗弹起又落回托盘。
0:11–0:15 镜头降到凳面高度。她轻推一张凳子，整排凳子旋转，两人像多米诺骨牌一样倒下。
0:15–0:19 隔间走廊。一名男子从房梁跳下，她侧身让开，顺势一带他的衣领，他翻滚着穿破纸屏风，撞上同伴。
0:19–0:23 镜头环绕她。块头最大的男子连扑三次，她高举托盘闪过，单掌一拨让他失去平衡。他重重跌坐下去，短暂慢动作。身后圆窗映出巨大的坐姿剪影。
0:23–0:30 镜头跟她来到小矮桌前，向上摇拍客人。她跪坐下来，端上面，汤面波澜不惊，微笑着用日语说「お待たせしました。」（让您久等了。）他看看狼藉的餐馆，又看看碗，小心地拿起筷子，筷子在他手里像火柴棍。蒸汽让眼镜起雾。

广角镜头，真实运动模糊，温暖的灯笼光，逆光蒸汽，圆窗透进冷蓝色暮光。真实的重量感和布料质感，细腻胶片颗粒，每秒 24 帧，面容和服装保持一致，手部准确。招牌只用简单图形符号。

声音：无背景音乐、配乐或歌声。只保留自然现场声：高汤翻滚、锅具碰响、凳子磕碰、衣料摩擦、纸张撕裂、木屐踩在木板上、呼吸声。碗触到桌面时近乎无声，随后只有她的那一句台词。
```
