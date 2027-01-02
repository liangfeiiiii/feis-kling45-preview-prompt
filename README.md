<div align="center">

# feis-kling45-preview-prompt

> **可灵 Kling 4.5 Preview 长视频与首尾帧提示词专家技能**
> 把白话创意、单首帧参考图或粗糙的长脚本，直接重构为 3 至 45 秒高连贯、音画同步、镜头不跳轴的 Kling 4.5 Preview 结构化提示词

[![Agent Skill](https://img.shields.io/badge/AI-Agent%20Skill-1D1D1F)](SKILL.md)
[![45s Video](https://img.shields.io/badge/单次直出-3--45秒长分镜-2997FF)](references/model-architecture-and-guide.md)
[![Draft Mode](https://img.shields.io/badge/生产工作流-480p%20Draft%20%E2%86%92%201080p-30D158)](references/model-architecture-and-guide.md)
[![License](https://img.shields.io/badge/License-MIT-FF8C00)](LICENSE)

</div>

---

## 优秀作品画廊（Community Gallery）

持续收录 X 及社区实测惊艳的 Kling 4.5 Preview 优质作品与完整提示词拆解，点击封面直达原提示词与技巧提炼：

<table>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/01-skyebrows-sakuga-fight.md">
        <img src="assets/gallery/01-skyebrows-sakuga-cover.jpg" alt="01 剧场版手绘格斗作画" width="100%" />
      </a>
      <p>
        <strong>01 · 剧场版手绘格斗作画</strong><br />
        <sub>作者 <a href="https://x.com/Skyebrows">@Skyebrows</a> · 45s · 30 动作因果链</sub>
      </p>
      <p>持续物理战损与反作用力连招，零静帧格斗范本。</p>
      <p><a href="gallery/01-skyebrows-sakuga-fight.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Skyebrows/status/2132574470049255778">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/02-tennis-girl-45s.md">
        <img src="assets/gallery/02-tennis-girl-cover.jpg" alt="02 二维手绘网球女孩对决" width="100%" />
      </a>
      <p>
        <strong>02 · 二维手绘网球女孩对决</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 45s · 单首帧 480p 实测</sub>
      </p>
      <p>3 锚点多角色零漂移，撞网急停反差喜剧。</p>
      <p><a href="gallery/02-tennis-girl-45s.md">查看海报、首帧与提示词 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/03-red-vs-gold-sakuga-30s.md">
        <img src="assets/gallery/03-red-vs-gold-cover.jpg" alt="03 红与白的终焉战线" width="100%" />
      </a>
      <p>
        <strong>03 · 红与白的终焉战线</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 30s · 1080p 实测</sub>
      </p>
      <p>贴身近景 19 步短爆句，1.2s 子弹时间与碎玻璃雨定格。</p>
      <p><a href="gallery/03-red-vs-gold-sakuga-30s.md">查看海报、首帧与提示词 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/04-yellow-vs-white-sakuga-30s.md">
        <img src="assets/gallery/04-yellow-vs-white-cover.jpg" alt="04 尽头的骚乱狂想曲" width="100%" />
      </a>
      <p>
        <strong>04 · 尽头的骚乱狂想曲</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 30s · 24 步瞬移格斗</sub>
      </p>
      <p>高频折线瞬移对冲，1s 子弹时间与三柱连断塌顶。</p>
      <p><a href="gallery/04-yellow-vs-white-sakuga-30s.md">查看海报、首帧与提示词 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/05-elf-knight-forest-30s.md">
        <img src="assets/gallery/05-elf-knight-forest-cover.jpg" alt="05 白衣精灵骑士与活体森林" width="100%" />
      </a>
      <p>
        <strong>05 · 白衣精灵骑士与活体森林</strong><br />
        <sub>作者 <a href="https://x.com/imhealmachine">@imhealmachine</a> · 30s · 奇幻动作短片</sub>
      </p>
      <p>前 5 秒静动三连钩子，活体环境反派与快切转悬疑慢推。</p>
      <p><a href="gallery/05-elf-knight-forest-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/imhealmachine/status/2132610163685347562">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/06-ukiyoe-ronin-fox-45s.md">
        <img src="assets/gallery/06-ukiyoe-ronin-fox-cover.jpg" alt="06 浮世绘剑戟水月破金面" width="100%" />
      </a>
      <p>
        <strong>06 · 浮世绘剑戟：水月破金面</strong><br />
        <sub>作者 <a href="https://x.com/MANISH1027512">古一 @MANISH1027512</a> · 45s · 9:16 竖屏首尾帧</sub>
      </p>
      <p>运动中起止首尾帧，水滴静寂破月与迟到半拍巨浪轰鸣。</p>
      <p><a href="gallery/06-ukiyoe-ronin-fox-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/MANISH1027512/status/2132761462506663976">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/07-akuai33-table-tennis-45s.md">
        <img src="assets/gallery/07-akuai33-table-tennis-cover.jpg" alt="07 手绘乒乓球对决" width="100%" />
      </a>
      <p>
        <strong>07 · 手绘乒乓球对决</strong><br />
        <sub>作者 <a href="https://x.com/akuai33">JIN @akuai33</a> · 45s · 20 分镜单首帧</sub>
      </p>
      <p>先锁首帧画风再快切 20 镜，透视畸变把小球速度感拉满。风格源头致谢 Tapnow 创作者 KF。</p>
      <p><a href="gallery/07-akuai33-table-tennis-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/akuai33/status/2132032184437637246">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/08-techhalla-paper-avalanche-45s.md">
        <img src="assets/gallery/08-techhalla-paper-avalanche-cover.jpg" alt="08 剪纸定格雪崩逃生" width="100%" />
      </a>
      <p>
        <strong>08 · 剪纸定格雪崩逃生</strong><br />
        <sub>作者 <a href="https://x.com/techhalla">TechHalla @techhalla</a> · 45s · 13 分镜单首帧</sub>
      </p>
      <p>先锁剪纸材质世界再排 13 镜逃生线，12fps 定格加纯环境音卡点。</p>
      <p><a href="gallery/08-techhalla-paper-avalanche-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/techhalla/status/2132440401092997335">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/09-goodmanprotocol-cobalt-armor-45s.md">
        <img src="assets/gallery/09-goodmanprotocol-cobalt-armor-cover.jpg" alt="09 钴蓝机甲着装" width="100%" />
      </a>
      <p>
        <strong>09 · 钴蓝机甲着装</strong><br />
        <sub>作者 <a href="https://x.com/Goodmanprotocol">Saul Goodman @Goodmanprotocol</a> · 45s · 双参考图</sub>
      </p>
      <p>双图锁脸锁徽记，机甲模块自下而上逐件拼装，着装顺序就是叙事。</p>
      <p><a href="gallery/09-goodmanprotocol-cobalt-armor-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Goodmanprotocol/status/2132544359795146935">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/10-techhalla-summer89-43s.md">
        <img src="assets/gallery/10-techhalla-summer89-cover.jpg" alt="10 蒸汽波夏日 SUMMER '89" width="100%" />
      </a>
      <p>
        <strong>10 · 蒸汽波夏日《SUMMER '89》</strong><br />
        <sub>作者 <a href="https://x.com/techhalla">TechHalla @techhalla</a> · 43s · 10 时间段单参考图</sub>
      </p>
      <p>磁带 Side A 到 Side B 闭环叙事，火车车窗翻页动画里白马撞进现实。</p>
      <p><a href="gallery/10-techhalla-summer89-43s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/techhalla/status/2132623978258923588">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/11-mdmadeit-skyrunner-20s.md">
        <img src="assets/gallery/11-mdmadeit-skyrunner-cover.jpg" alt="11 屋顶钩索跑酷" width="100%" />
      </a>
      <p>
        <strong>11 · 屋顶钩索跑酷</strong><br />
        <sub>作者 <a href="https://x.com/mdmadeit">MD @mdmadeit</a> · 20s · 首尾帧桥接</sub>
      </p>
      <p>MJ 首尾帧定格跳楼与落地，Kling 补 20 秒钩索跑酷，5215 赞。</p>
      <p><a href="gallery/11-mdmadeit-skyrunner-20s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/mdmadeit/status/2132631621824028955">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/12-yun-monster-rumble-45s.md">
        <img src="assets/gallery/12-yun-monster-rumble-cover.jpg" alt="12 手绘怪兽大乱斗" width="100%" />
      </a>
      <p>
        <strong>12 · 手绘怪兽大乱斗</strong><br />
        <sub>作者 <a href="https://x.com/Yun_HDY">Yun @Yun_HDY</a> · 45s · 72 张分镜表</sub>
      </p>
      <p>两张 6x6 分镜表作首尾帧，72 个姿势展开成手绘动作大片。</p>
      <p><a href="gallery/12-yun-monster-rumble-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Yun_HDY/status/2133541561375817912">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/13-craftcapitallab-winter-picturebook-45s.md">
        <img src="assets/gallery/13-craftcapitallab-winter-picturebook-cover.jpg" alt="13 冬日绘本短片" width="100%" />
      </a>
      <p>
        <strong>13 · 冬日绘本短片</strong><br />
        <sub>作者 <a href="https://x.com/craftcapitallab">ててつろう @craftcapitallab</a> · 45s · 三コマ打ち</sub>
      </p>
      <p>无台词冬日绘本，三コマ打ち手绘帧率，9.4 万播放。</p>
      <p><a href="gallery/13-craftcapitallab-winter-picturebook-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/craftcapitallab/status/2132813066618470659">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/14-blackfalconsw-tatsunoko-scifi-45s.md">
        <img src="assets/gallery/14-blackfalconsw-tatsunoko-scifi-cover.jpg" alt="14 龙之子风科幻大片" width="100%" />
      </a>
      <p>
        <strong>14 · 龙之子风科幻大片</strong><br />
        <sub>作者 <a href="https://x.com/blackfalconsw">@blackfalconsw</a> · 45s</sub>
      </p>
      <p>MASTER VIDEO PROMPT 全文公开，龙之子视觉锚点。</p>
      <p><a href="gallery/14-blackfalconsw-tatsunoko-scifi-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/blackfalconsw/status/2133490248008990935">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/15-heyrobinai-neon-ronin-45s.md">
        <img src="assets/gallery/15-heyrobinai-neon-ronin-cover.jpg" alt="15 霓虹雨夜浪人对决" width="100%" />
      </a>
      <p>
        <strong>15 · 霓虹雨夜浪人对决</strong><br />
        <sub>作者 <a href="https://x.com/heyrobinai">Robin @heyrobinai</a> · 45s · 单条直出</sub>
      </p>
      <p>时间轴切到秒的动漫对决，提示词在原帖正文。</p>
      <p><a href="gallery/15-heyrobinai-neon-ronin-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/heyrobinai/status/2133199020679975152">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/16-eattheethos-redcoat-train-45s.md">
        <img src="assets/gallery/16-eattheethos-redcoat-train-cover.jpg" alt="16 红大衣追火车一镜到底" width="100%" />
      </a>
      <p>
        <strong>16 · 红大衣追火车一镜到底</strong><br />
        <sub>作者 <a href="https://x.com/eattheethos">Kyle Salazar @eattheethos</a> · 45s · 文生视频一镜到底</sub>
      </p>
      <p>无起始帧单条提示词，红大衣女子穿门追火车一镜到底。</p>
      <p><a href="gallery/16-eattheethos-redcoat-train-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/eattheethos/status/2133014676091142508">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/17-maxescu-gothic-duchess-45s.md">
        <img src="assets/gallery/17-maxescu-gothic-duchess-cover.jpg" alt="17 哥特蝙蝠公爵夫人赶日出" width="100%" />
      </a>
      <p>
        <strong>17 · 哥特蝙蝠公爵夫人赶日出</strong><br />
        <sub>作者 <a href="https://x.com/maxescu">Alex Patrascu @maxescu</a> · 45s · 50 镜头快切</sub>
      </p>
      <p>45 秒 50 镜头哥特喜剧，中途切换动画风格。</p>
      <p><a href="gallery/17-maxescu-gothic-duchess-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/maxescu/status/2133161774132101134">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/18-glitterpixely-swordswomen-op-45s.md">
        <img src="assets/gallery/18-glitterpixely-swordswomen-op-cover.jpg" alt="18 三剑客动画片头排版测试" width="100%" />
      </a>
      <p>
        <strong>18 · 三剑客动画片头排版测试</strong><br />
        <sub>作者 <a href="https://x.com/GlitterPixely">Glitter Gal @GlitterPixely</a> · 45s · JSON 提示词</sub>
      </p>
      <p>JSON 结构化提示词，测标题卡与角色名卡排版。</p>
      <p><a href="gallery/18-glitterpixely-swordswomen-op-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/GlitterPixely/status/2132486054884122638">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/19-glitterpixely-witch-broom-30s.md">
        <img src="assets/gallery/19-glitterpixely-witch-broom-cover.jpg" alt="19 女巫学骑扫帚" width="100%" />
      </a>
      <p>
        <strong>19 · 女巫学骑扫帚</strong><br />
        <sub>作者 <a href="https://x.com/GlitterPixely">Glitter Gal @GlitterPixely</a> · 30s · 首尾帧一镜到底</sub>
      </p>
      <p>工具链全公开，结构化提示词加音乐提示词，445 赞。</p>
      <p><a href="gallery/19-glitterpixely-witch-broom-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/GlitterPixely/status/2133501236662190133">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/20-glitterpixely-kitchen-cat-45s.md">
        <img src="assets/gallery/20-glitterpixely-kitchen-cat-cover.jpg" alt="20 厨房猫与少女混乱作画" width="100%" />
      </a>
      <p>
        <strong>20 · 厨房猫与少女混乱作画</strong><br />
        <sub>作者 <a href="https://x.com/GlitterPixely">Glitter Gal @GlitterPixely</a> · 45s · 9:16 JSON 提示词</sub>
      </p>
      <p>竖屏 JSON 提示词，夸张作画与日语对白写进字段。</p>
      <p><a href="gallery/20-glitterpixely-kitchen-cat-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/GlitterPixely/status/2132308542375837805">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/21-lansenai-spiral-syndrome-45s.md">
        <img src="assets/gallery/21-lansenai-spiral-syndrome-cover.jpg" alt="21 螺旋综合征" width="100%" />
      </a>
      <p>
        <strong>21 · 螺旋综合征 SPIRAL SYNDROME</strong><br />
        <sub>作者 <a href="https://x.com/lansenai">澜森 @lansenai</a> · 45s · 单首帧</sub>
      </p>
      <p>六段式中文提示词，世界螺旋扭曲、少女不动，无 BGM。</p>
      <p><a href="gallery/21-lansenai-spiral-syndrome-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/lansenai/status/2133104033355448503">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/22-iamemily2050-shrine-blade-45s.md">
        <img src="assets/gallery/22-iamemily2050-shrine-blade-cover.jpg" alt="22 神社薙刀少女对决魔将" width="100%" />
      </a>
      <p>
        <strong>22 · 神社薙刀少女对决魔将</strong><br />
        <sub>作者 <a href="https://x.com/IamEmily2050">Emily @IamEmily2050</a> · 45s · JSON 提示词</sub>
      </p>
      <p>JSON 分字段写规格、人物、场景与红线，变身前后状态锁定。</p>
      <p><a href="gallery/22-iamemily2050-shrine-blade-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/IamEmily2050/status/2132223767879569417">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/23-ozansihay-ebru-turkiye-30s.md">
        <img src="assets/gallery/23-ozansihay-ebru-turkiye-cover.jpg" alt="23 Ebru 水纹画土耳其旅游片" width="100%" />
      </a>
      <p>
        <strong>23 · Ebru 水纹画土耳其旅游片</strong><br />
        <sub>作者 <a href="https://x.com/ozansihay">Ozan Sihay @ozansihay</a> · 30s · 单条提示词</sub>
      </p>
      <p>颜料在水面流动变形出地标，六段时间码一镜到底，6531 赞。</p>
      <p><a href="gallery/23-ozansihay-ebru-turkiye-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ozansihay/status/2133164375494009126">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/24-eiycamara-flooded-shrine-45s.md">
        <img src="assets/gallery/24-eiycamara-flooded-shrine-cover.jpg" alt="24 水淹神社千拳蓄势" width="100%" />
      </a>
      <p>
        <strong>24 · 水淹神社千拳蓄势</strong><br />
        <sub>作者 <a href="https://x.com/eIycamara">camara @eIycamara</a> · 45s · 能力机制</sub>
      </p>
      <p>落空的拳全部存进空气，响指一次性引爆，1.2 万字提示词。</p>
      <p><a href="gallery/24-eiycamara-flooded-shrine-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/eIycamara/status/2132694708182741299">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/25-openart-out-of-ink-30s.md">
        <img src="assets/gallery/25-openart-out-of-ink-cover.jpg" alt="25 跑出漫画格 OUT OF INK" width="100%" />
      </a>
      <p>
        <strong>25 · 跑出漫画格 OUT OF INK</strong><br />
        <sub>作者 <a href="https://x.com/openart_ai">OpenArt @openart_ai</a> · 30s · 单首帧</sub>
      </p>
      <p>主角跑出漫画格，折纸盖住墨狼，元叙事追逐。</p>
      <p><a href="gallery/25-openart-out-of-ink-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/openart_ai/status/2133342568356433974">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/26-berryxia-final-second-42s.md">
        <img src="assets/gallery/26-berryxia-final-second-cover.jpg" alt="26 手绘篮球终场一秒" width="100%" />
      </a>
      <p>
        <strong>26 · 手绘篮球《终场一秒》</strong><br />
        <sub>作者 <a href="https://x.com/berryxia">Berryxia.AI @berryxia</a> · 42s · 中文提示词</sub>
      </p>
      <p>两次攻防互为镜像，压哨绝杀，中文提示词范本。</p>
      <p><a href="gallery/26-berryxia-final-second-42s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/berryxia/status/2132706147828384061">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/27-liyue-ink-wuxia-45s.md">
        <img src="assets/gallery/27-liyue-ink-wuxia-cover.jpg" alt="27 水墨武侠高燃打斗" width="100%" />
      </a>
      <p>
        <strong>27 · 水墨武侠高燃打斗</strong><br />
        <sub>作者 <a href="https://x.com/liyue_ai">李岳 @liyue_ai</a> · 45s · 中文提示词</sub>
      </p>
      <p>参考《雾山五行》水墨美学，画风死锁加五段大招调度。</p>
      <p><a href="gallery/27-liyue-ink-wuxia-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/liyue_ai/status/2132846705657971043">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/28-skyebrows-eye-for-hawk-45s.md">
        <img src="assets/gallery/28-skyebrows-eye-for-hawk-cover.jpg" alt="28 白与黑剧场版作画对决" width="100%" />
      </a>
      <p>
        <strong>28 · 白与黑剧场版作画对决</strong><br />
        <sub>作者 <a href="https://x.com/Skyebrows">Skye Freeman @Skyebrows</a> · 45s · 设定表首帧</sub>
      </p>
      <p>参考《剑风传奇》，3140 赞，无音乐纯音效八段调度。</p>
      <p><a href="gallery/28-skyebrows-eye-for-hawk-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Skyebrows/status/2133264283098362262">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/29-craftiankeskin-boy-alien-45s.md">
        <img src="assets/gallery/29-craftiankeskin-boy-alien-cover.jpg" alt="29 男孩与外星生物上学" width="100%" />
      </a>
      <p>
        <strong>29 · 男孩与外星生物上学</strong><br />
        <sub>作者 <a href="https://x.com/craftian_keskin">Keskin @craftian_keskin</a> · 45s · 3:4 竖幅</sub>
      </p>
      <p>原创 2D 手绘短片，一致性专节加七段叙事时间码。</p>
      <p><a href="gallery/29-craftiankeskin-boy-alien-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/craftian_keskin/status/2133897607651242323">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/30-zdk-infinity-castle-fight-45s.md">
        <img src="assets/gallery/30-zdk-infinity-castle-fight-cover.jpg" alt="30 无限城 18 镜对决" width="100%" />
      </a>
      <p>
        <strong>30 · 无限城 18 镜对决</strong><br />
        <sub>作者 <a href="https://x.com/zdk003zdk">Diko @zdk003zdk</a> · 45s · 18 镜</sub>
      </p>
      <p>长文章开源的完整打斗提示词，双人同动与冲击帧分级。</p>
      <p><a href="gallery/30-zdk-infinity-castle-fight-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/zdk003zdk/status/2133896344322650144">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/31-mayz1169-greninja-lucario-45s.md">
        <img src="assets/gallery/31-mayz1169-greninja-lucario-45s-cover.jpg" alt="31 雨夜神社双雄对决" width="100%" />
      </a>
      <p>
        <strong>31 · 雨夜神社双雄对决</strong><br />
        <sub>作者 <a href="https://x.com/Mayz1169">Kiki @Mayz1169</a> · 45s · 参考宝可梦</sub>
      </p>
      <p>首帧承接既有动作，五幕战术对决，无音乐纯音效。</p>
      <p><a href="gallery/31-mayz1169-greninja-lucario-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Mayz1169/status/2133874438185828515">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/32-pound75423-doraemon-kaguya-45s.md">
        <img src="assets/gallery/32-pound75423-doraemon-kaguya-45s-cover.jpg" alt="32 哆啦A梦对辉夜" width="100%" />
      </a>
      <p>
        <strong>32 · 哆啦A梦对辉夜</strong><br />
        <sub>作者 <a href="https://x.com/pound75423">Good FortuneX @pound75423</a> · 45s · 中文提示词</sub>
      </p>
      <p>繁体中文结构化提示词，道具喜剧攻防链，左右站位锁死。</p>
      <p><a href="gallery/32-pound75423-doraemon-kaguya-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/pound75423/status/2133842640332616105">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/33-aichugo-vagabond-ichijoji-30s.md">
        <img src="assets/gallery/33-aichugo-vagabond-ichijoji-30s-cover.jpg" alt="33 一乘寺一对七十" width="100%" />
      </a>
      <p>
        <strong>33 · 一乘寺一对七十</strong><br />
        <sub>作者 <a href="https://x.com/AIC_Hugo">Hugo @AIC_Hugo</a> · 30s · 无参考图</sub>
      </p>
      <p>参考《浪客行》，无参考图靠文字锁铅笔水彩速写风格。</p>
      <p><a href="gallery/33-aichugo-vagabond-ichijoji-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/AIC_Hugo/status/2133834658768929130">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/34-ponzponz15-nested-worlds-23s.md">
        <img src="assets/gallery/34-ponzponz15-nested-worlds-23s-cover.jpg" alt="34 嵌套微缩世界" width="100%" />
      </a>
      <p>
        <strong>34 · 嵌套微缩世界一镜变焦</strong><br />
        <sub>作者 <a href="https://x.com/ponzponz15">ぽんず @ponzponz15</a> · 23s · 一镜到底</sub>
      </p>
      <p>宏距变焦穿过层层微缩世界，秒级锚点控节奏。</p>
      <p><a href="gallery/34-ponzponz15-nested-worlds-23s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ponzponz15/status/2133613376442085645">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/35-imastudio-ccd-cafe-13s.md">
        <img src="assets/gallery/35-imastudio-ccd-cafe-13s-cover.jpg" alt="35 CCD咖啡馆日常" width="100%" />
      </a>
      <p>
        <strong>35 · CCD 咖啡馆日常</strong><br />
        <sub>作者 <a href="https://x.com/ImaStudio_ai">Ima Studio @ImaStudio_ai</a> · 13s · 参考图首帧</sub>
      </p>
      <p>真实感来自不完美，CCD 手持加五段微表情时间轴。</p>
      <p><a href="gallery/35-imastudio-ccd-cafe-13s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ImaStudio_ai/status/2133872376689435125">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/36-trendyvers-bronze-bell-45s.md">
        <img src="assets/gallery/36-trendyvers-bronze-bell-45s-cover.jpg" alt="36 云端巨钟决斗" width="100%" />
      </a>
      <p>
        <strong>36 · 云端巨钟双武者决斗</strong><br />
        <sub>作者 <a href="https://x.com/trendyvers">Trendy @trendyvers</a> · 45s · 13镜头</sub>
      </p>
      <p>场景崩塌当倒计时，物理连续性独立成节。</p>
      <p><a href="gallery/36-trendyvers-bronze-bell-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/trendyvers/status/2133473521313661030">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/37-awesomevisuals-samurai-cat-30s.md">
        <img src="assets/gallery/37-awesomevisuals-samurai-cat-30s-cover.jpg" alt="37 武士猫对忍者浣熊" width="100%" />
      </a>
      <p>
        <strong>37 · 武士猫对忍者浣熊</strong><br />
        <sub>作者 <a href="https://x.com/awesome_visuals">@awesome_visuals</a> · 30s · 短提示词</sub>
      </p>
      <p>不到两千字符的完整样本，11 段时间码加喜剧收尾。</p>
      <p><a href="gallery/37-awesomevisuals-samurai-cat-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/awesome_visuals/status/2133934063111283042">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/38-heyabhishek-piece-of-bread-30s.md">
        <img src="assets/gallery/38-heyabhishek-piece-of-bread-30s-cover.jpg" alt="38 一块面包" width="100%" />
      </a>
      <p>
        <strong>38 · 一块面包</strong><br />
        <sub>作者 <a href="https://x.com/HeyAbhishek">Abhishek @HeyAbhishek</a> · 30s · 首尾帧</sub>
      </p>
      <p>分镜图加首尾帧，2 秒一段的情感文戏。</p>
      <p><a href="gallery/38-heyabhishek-piece-of-bread-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/HeyAbhishek/status/2133536970647474415">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/39-itspixieverse-cassia-silverbell-44s.md">
        <img src="assets/gallery/39-itspixieverse-cassia-silverbell-44s-cover.jpg" alt="39 银铃骑士" width="100%" />
      </a>
      <p>
        <strong>39 · 银铃骑士</strong><br />
        <sub>作者 <a href="https://x.com/itsPixieVerse">PIXEL @itsPixieVerse</a> · 44s · 13段时间码</sub>
      </p>
      <p>全局光独立成节的双角色奇幻对决。</p>
      <p><a href="gallery/39-itspixieverse-cassia-silverbell-44s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/itsPixieVerse/status/2133643267644497963">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/40-pixeldojoai-ramen-stand-16s.md">
        <img src="assets/gallery/40-pixeldojoai-ramen-stand-16s-cover.jpg" alt="40 雪夜拉面摊" width="100%" />
      </a>
      <p>
        <strong>40 · 雪夜拉面摊</strong><br />
        <sub>作者 <a href="https://x.com/PixelDojoAI">PixelDojo @PixelDojoAI</a> · 16s · 单段提示词</sub>
      </p>
      <p>无时间码单段动作链，一句台词打完全场。</p>
      <p><a href="gallery/40-pixeldojoai-ramen-stand-16s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/PixelDojoAI/status/2133707275110142288">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/41-linaidreams-plastic-chair-dunk-30s.md">
        <img src="assets/gallery/41-linaidreams-plastic-chair-dunk-30s-cover.jpg" alt="41 塑料椅扣篮翻车" width="100%" />
      </a>
      <p>
        <strong>41 · 塑料椅扣篮翻车</strong><br />
        <sub>作者 <a href="https://x.com/LinAiDreams">@LinAiDreams</a> · 30s · YAML提示词</sub>
      </p>
      <p>YAML 字段拆手机实拍感的一镜翻车喜剧。</p>
      <p><a href="gallery/41-linaidreams-plastic-chair-dunk-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/LinAiDreams/status/2133321521338941889">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/42-charltontechie-flooded-torii-duel-45s.md">
        <img src="assets/gallery/42-charltontechie-flooded-torii-duel-45s-cover.jpg" alt="42 水没鸟居双剑对决" width="100%" />
      </a>
      <p>
        <strong>42 · 水没鸟居双剑对决</strong><br />
        <sub>作者 <a href="https://x.com/charltontechie">Charlton @charltontechie</a> · 45s · 地理地图锁</sub>
      </p>
      <p>一万九千字符的 sakuga 长提示词，地图与道具状态逐镜锁死。</p>
      <p><a href="gallery/42-charltontechie-flooded-torii-duel-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/charltontechie/status/2133971421349237104">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/43-endfolding79421-red-sonja-snake-god-45s.md">
        <img src="assets/gallery/43-endfolding79421-red-sonja-snake-god-45s-cover.jpg" alt="43 红发索尼娅对蛇神" width="100%" />
      </a>
      <p>
        <strong>43 · 红发索尼娅对蛇神</strong><br />
        <sub>作者 <a href="https://x.com/EndFolding79421">FoldingEnd A.I. @EndFolding79421</a> · 45s · 一镜到底</sub>
      </p>
      <p>真人黑暗奇幻一镜长片，配乐也按时间段同步写。</p>
      <p><a href="gallery/43-endfolding79421-red-sonja-snake-god-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/EndFolding79421/status/2133968570644082857">原帖视频 ↗</a></p>
    </td>
        <td width="50%" align="left" valign="top">
      <a href="gallery/44-leayaana-glacier-avalanche-29s.md">
        <img src="assets/gallery/44-leayaana-glacier-avalanche-29s-cover.jpg" alt="44 冰川断裂雪崩" width="100%" />
      </a>
      <p>
        <strong>44 · 冰川断裂雪崩吞没镜头</strong><br />
        <sub>作者 <a href="https://x.com/leayaana">Leayana @leayaana</a> · 29s · JSON提示词</sub>
      </p>
      <p>不到两千字符的短 JSON，竖屏拟真手机实拍雪崩全过程。</p>
      <p><a href="gallery/44-leayaana-glacier-avalanche-29s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/leayaana/status/2134002711708545059">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/45-leayaana-orc-cathedral-lollipop-45s.md">
        <img src="assets/gallery/45-leayaana-orc-cathedral-lollipop-45s-cover.jpg" alt="45 兽人大教堂夺棒棒糖" width="100%" />
      </a>
      <p>
        <strong>45 · 兽人大教堂夺棒棒糖</strong><br />
        <sub>作者 <a href="https://x.com/leayaana">Leayana @leayaana</a> · 45s · JSON提示词</sub>
      </p>
      <p>千军万马守一根棒棒糖，16 镜 JSON 中段切第一人称跑酷。</p>
      <p><a href="gallery/45-leayaana-orc-cathedral-lollipop-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/leayaana/status/2133624380936863798">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/46-magsimich-anime-fight-guide-45s.md">
        <img src="assets/gallery/46-magsimich-anime-fight-guide-45s-cover.jpg" alt="46 动漫对决三段母提示词指南" width="100%" />
      </a>
      <p>
        <strong>46 · 动漫对决三段母提示词指南</strong><br />
        <sub>作者 <a href="https://x.com/magsimich">magsimich @magsimich</a> · 45s · 母提示词模板</sub>
      </p>
      <p>2160 赞长文章：剧本、分镜表、Kling 终稿三段母提示词整套复用。</p>
      <p><a href="gallery/46-magsimich-anime-fight-guide-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/magsimich/status/2133521935325614472">原帖长文章 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/47-tsukasa-oni-no-ko-45s.md">
        <img src="assets/gallery/47-tsukasa-oni-no-ko-45s-cover.jpg" alt="47 鬼の子山峡决战" width="100%" />
      </a>
      <p>
        <strong>47 · 《鬼の子》山峡决战</strong><br />
        <sub>作者 <a href="https://x.com/tsukasa_i_140">つかさ @tsukasa_i_140</a> · 45s · 日文提示词</sub>
      </p>
      <p>原创赛璐璐决战：水的时间差规则先行，22 镜编号时间码。</p>
      <p><a href="gallery/47-tsukasa-oni-no-ko-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/tsukasa_i_140/status/2133759096478376198">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/48-abulu8-flooded-server-cathedral-45s.md">
        <img src="assets/gallery/48-abulu8-flooded-server-cathedral-45s-cover.jpg" alt="48 积木定格服务器大教堂" width="100%" />
      </a>
      <p>
        <strong>48 · 积木定格《FLOODED SERVER CATHEDRAL》</strong><br />
        <sub>作者 <a href="https://x.com/abulu8">Syed Abuthahir @abulu8</a> · 45s · 角色参考锁</sub>
      </p>
      <p>乐高式积木小人穿越被淹服务器大教堂，参考《黑客帝国》，18 镜时间码。</p>
      <p><a href="gallery/48-abulu8-flooded-server-cathedral-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/abulu8/status/2134064397677219878">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/49-itspixieverse-glass-crucible-45s.md">
        <img src="assets/gallery/49-itspixieverse-glass-crucible-45s-cover.jpg" alt="49 熔金大剑对决" width="100%" />
      </a>
      <p>
        <strong>49 · 《THE GLASS CRUCIBLE》熔金大剑对决</strong><br />
        <sub>作者 <a href="https://x.com/itsPixieVerse">PIXEL @itsPixieVerse</a> · 45s · 首尾帧</sub>
      </p>
      <p>手办质感双骑士对决，沙地熔成玻璃，13 段时间码加台词收尾。</p>
      <p><a href="gallery/49-itspixieverse-glass-crucible-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/itsPixieVerse/status/2134057484101062676">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/50-edizkan-how-clouds-are-made-30s.md">
        <img src="assets/gallery/50-edizkan-how-clouds-are-made-30s-cover.jpg" alt="50 云是怎么造出来的" width="100%" />
      </a>
      <p>
        <strong>50 · 《So this is how clouds are made…》</strong><br />
        <sub>作者 <a href="https://x.com/edizkan_">Edizkan @edizkan_</a> · 30s · 一镜到底</sub>
      </p>
      <p>单参考图一镜到底：白毛小兽潜入水下，气泡升空变成云。</p>
      <p><a href="gallery/50-edizkan-how-clouds-are-made-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/edizkan_/status/2134057117195583896">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/51-janmexico-ember-kitchen-45s.md">
        <img src="assets/gallery/51-janmexico-ember-kitchen-45s-cover.jpg" alt="51 火焰厨房14镜" width="100%" />
      </a>
      <p>
        <strong>51 · 《Ember Kitchen》火焰厨房 14 镜</strong><br />
        <sub>作者 <a href="https://x.com/janmexico">Jan @janmexico</a> · 45s · 文生视频</sub>
      </p>
      <p>写实美食广告：胶片器材先行，14 镜每镜一个卖点，无音乐纯现场音。</p>
      <p><a href="gallery/51-janmexico-ember-kitchen-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/janmexico/status/2134091670119411964">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/52-tomw852-out-of-my-way-45s.md">
        <img src="assets/gallery/52-tomw852-out-of-my-way-45s-cover.jpg" alt="52 精灵少女重力拆地铁怪" width="100%" />
      </a>
      <p>
        <strong>52 · 《Out of my way》重力 sakuga</strong><br />
        <sub>作者 <a href="https://x.com/Tomw852">Tom𝕎 @Tomw852</a> · 45s · 单首帧</sub>
      </p>
      <p>MJ v9 首帧加一手一线锁：精灵少女用方向重力拆解地铁怪物。</p>
      <p><a href="gallery/52-tomw852-out-of-my-way-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Tomw852/status/2134093104445628747">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/53-sexinfochina-warhammer40k-45s.md">
        <img src="assets/gallery/53-sexinfochina-warhammer40k-45s-cover.jpg" alt="53 战锤40K极限战士列队" width="100%" />
      </a>
      <p>
        <strong>53 · 战锤 40K 三幕长镜头《For the Emperor》</strong><br />
        <sub>作者 <a href="https://x.com/sexinfochina">AI大骆驼 @sexinfochina</a> · 45s · 单关键帧</sub>
      </p>
      <p>一张关键帧单次直出：9 段时间码写完雨夜机甲决战，结尾一句台词收束。</p>
      <p><a href="gallery/53-sexinfochina-warhammer40k-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/sexinfochina/status/2134120868808908812">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/54-iamzvai-tokusatsu-evolution-45s.md">
        <img src="assets/gallery/54-iamzvai-tokusatsu-evolution-45s-cover.jpg" alt="54 特摄进化变身符文光环对决" width="100%" />
      </a>
      <p>
        <strong>54 · 无武器特摄进化变身 30 镜</strong><br />
        <sub>作者 <a href="https://x.com/iamzvai">iamzv @iamzvai</a> · 45s · 5 图参考</sub>
      </p>
      <p>5 张参考图分工锁变身前后：30 镜每镜 1.5 秒，能力 A/B 编号逐级解锁。</p>
      <p><a href="gallery/54-iamzvai-tokusatsu-evolution-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/iamzvai/status/2134151748591710358">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/55-kaizenbuild-kiiro-eme-chase-32s.md">
        <img src="assets/gallery/55-kaizenbuild-kiiro-eme-chase-32s-cover.jpg" alt="55 Kiiro 与 EME 屋顶追逐" width="100%" />
      </a>
      <p>
        <strong>55 · 屋顶追逐救猫《Kiiro vs EME》</strong><br />
        <sub>作者 <a href="https://x.com/kaizenbuild">Kaizen @kaizenbuild</a> · 32s · 单首帧 JSON</sub>
      </p>
      <p>高速段光点化、三段慢动作露脸：15 镜 JSON 加独立音频时间轴。</p>
      <p><a href="gallery/55-kaizenbuild-kiiro-eme-chase-32s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/kaizenbuild/status/2134181464866435359">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/56-mrdascreates-radio-static-sakuga-30s.md">
        <img src="assets/gallery/56-mrdascreates-radio-static-sakuga-30s-cover.jpg" alt="56 电台静电怪 glitch sakuga" width="100%" />
      </a>
      <p>
        <strong>56 · 电台静电怪 glitch sakuga</strong><br />
        <sub>作者 <a href="https://x.com/MrDasCreates">Mr Das @MrDasCreates</a> · 30s · 首帧绑定</sub>
      </p>
      <p>三千多字符写完 30 秒：压抑、glitch 混战、模拟胶片收尾三段切换。</p>
      <p><a href="gallery/56-mrdascreates-radio-static-sakuga-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/MrDasCreates/status/2134182809262829827">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/57-anjmaxx-shibuya-swordsmen-36s.md">
        <img src="assets/gallery/57-anjmaxx-shibuya-swordsmen-36s-cover.jpg" alt="57 涩谷十字路口双剑客对决" width="100%" />
      </a>
      <p>
        <strong>57 · 涩谷十字路口双剑客对决</strong><br />
        <sub>作者 <a href="https://x.com/anjmaxx">anj @anjmaxx</a> · 36s · 单条提示词</sub>
      </p>
      <p>16 镜逐秒时间表先行：角色、焦段、音频全锁定，慢动作只给穿身一瞬。</p>
      <p><a href="gallery/57-anjmaxx-shibuya-swordsmen-36s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/anjmaxx/status/2134199227677040842">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/58-nicuks-cyborg-geisha-dragons-45s.md">
        <img src="assets/gallery/58-nicuks-cyborg-geisha-dragons-45s-cover.jpg" alt="58 赛博艺伎与双龙41镜对决" width="100%" />
      </a>
      <p>
        <strong>58 · 赛博艺伎与双龙 41 镜对决</strong><br />
        <sub>作者 <a href="https://x.com/Nicuks_">Nico Kohl @Nicuks_</a> · 45s · 纯文生零参考图</sub>
      </p>
      <p>41 镜硬切塞进 45 秒：每镜 CAMERA/MOVE 加逐秒 ACT、FACE、BODY 三条动作链。</p>
      <p><a href="gallery/58-nicuks-cyborg-geisha-dragons-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Nicuks_/status/2134265053801296317">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/59-abulu8-brickstreet-burn-45s.md">
        <img src="assets/gallery/59-abulu8-brickstreet-burn-45s-cover.jpg" alt="59 积木小镇枪战 BRICKSTREET BURN" width="100%" />
      </a>
      <p>
        <strong>59 · 积木小镇枪战《BRICKSTREET BURN》</strong><br />
        <sub>作者 <a href="https://x.com/abulu8">Syed Abuthahir @abulu8</a> · 45s · 手持 DV 积木动画</sub>
      </p>
      <p>八段式先锁后拍：对白地图、手持瑕疵、谁不在画内，逐项写死。</p>
      <p><a href="gallery/59-abulu8-brickstreet-burn-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/abulu8/status/2134273613725667623">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/60-primee32-kitchen-comeback-20s.md">
        <img src="assets/gallery/60-primee32-kitchen-comeback-20s-cover.jpg" alt="60 厨房三连拍反击短剧" width="100%" />
      </a>
      <p>
        <strong>60 · 厨房三连拍反击短剧</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 20s · 写实真人竖屏</sub>
      </p>
      <p>媒介声明放第一段，硬切点写到小数秒，左右手逐镜锁定。</p>
      <p><a href="gallery/60-primee32-kitchen-comeback-20s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2134289246240243784">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/61-andikur-knife-fight-15s.md">
        <img src="assets/gallery/61-andikur-knife-fight-15s-cover.jpg" alt="61 2.5D无描边概念画刀战" width="100%" />
      </a>
      <p>
        <strong>61 · 2.5D 无描边概念画刀战</strong><br />
        <sub>作者 <a href="https://x.com/Andikur_x">Andikur @Andikur_x</a> · 15s · 无描边数字绘画</sub>
      </p>
      <p>画风用未完成感定义，特效全靠笔触，力量体系锁死物理层。</p>
      <p><a href="gallery/61-andikur-knife-fight-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Andikur_x/status/2134287326411161969">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/62-imhealmachine-cut-to-black-45s.md">
        <img src="assets/gallery/62-imhealmachine-cut-to-black-45s-cover.jpg" alt="62 水墨女剑客拆楼 Cut to Black" width="100%" />
      </a>
      <p>
        <strong>62 · 水墨女剑客拆楼《Cut to Black》</strong><br />
        <sub>作者 <a href="https://x.com/imhealmachine">imhealingmachine @imhealmachine</a> · 45s · 炭笔水墨两版提示词</sub>
      </p>
      <p>First Try 与 Second Try 两版全文对照，设定表首图加轴线锁定。</p>
      <p><a href="gallery/62-imhealmachine-cut-to-black-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/imhealmachine/status/2134283494721536183">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/63-ginacostag-skate-hillside-town-45s.md">
        <img src="assets/gallery/63-ginacostag-skate-hillside-town-45s-cover.jpg" alt="63 少女滑板滑下山城一镜到底" width="100%" />
      </a>
      <p>
        <strong>63 · 少女滑板滑下山城一镜到底</strong><br />
        <sub>作者 <a href="https://x.com/ginacostag_">Gina Acosta @ginacostag_</a> · 45s · 手绘动画一镜到底</sub>
      </p>
      <p>一句提示词无参考图跑满 45 秒，地标当节拍，终点写明停法。</p>
      <p><a href="gallery/63-ginacostag-skate-hillside-town-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ginacostag_/status/2134310235301142830">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/64-primee32-tall-boyfriend-stool-20s.md">
        <img src="assets/gallery/64-primee32-tall-boyfriend-stool-20s-cover.jpg" alt="64 高个男友够不着踩凳反转" width="100%" />
      </a>
      <p>
        <strong>64 · 高个男友够不着、踩凳反转俯视他</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 20s · 写实真人竖屏一镜</sub>
      </p>
      <p>身高差先量化，左右站位锁死，五段时间码不等长。</p>
      <p><a href="gallery/64-primee32-tall-boyfriend-stool-20s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2134385897705545834">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/65-itspixieverse-dawncrest-storm-knight-45s.md">
        <img src="assets/gallery/65-itspixieverse-dawncrest-storm-knight-45s-cover.jpg" alt="65 风暴骑士 DAWNCREST 游戏CG预告" width="100%" />
      </a>
      <p>
        <strong>65 · 风暴骑士《DAWNCREST》单首帧游戏 CG 预告</strong><br />
        <sub>作者 <a href="https://x.com/itsPixieVerse">PIXEL @itsPixieVerse</a> · 45s · 风格化3D游戏CG</sub>
      </p>
      <p>单首帧续接开场，全局光线抽段，13 段分镜每段带音效。</p>
      <p><a href="gallery/65-itspixieverse-dawncrest-storm-knight-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/itsPixieVerse/status/2134386839683563809">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/66-janmexico-neon-supercar-chase-45s.md">
        <img src="assets/gallery/66-janmexico-neon-supercar-chase-45s-cover.jpg" alt="66 霓虹雨夜双超跑城市追逐" width="100%" />
      </a>
      <p>
        <strong>66 · 霓虹雨夜双超跑城市追逐</strong><br />
        <sub>作者 <a href="https://x.com/janmexico">Jan @janmexico</a> · 45s · 写实胶片感文生视频</sub>
      </p>
      <p>胶片参数头定质感，14 镜每镜一个运镜动作，无音乐纯现场声。</p>
      <p><a href="gallery/66-janmexico-neon-supercar-chase-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/janmexico/status/2134454031758115252">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/67-milk75423-colonel-vs-clown-45s.md">
        <img src="assets/gallery/67-milk75423-colonel-vs-clown-45s-cover.jpg" alt="67 巴黎街头炸鸡爷爷对决汉堡小丑" width="100%" />
      </a>
      <p>
        <strong>67 · 巴黎街头炸鸡爷爷对决汉堡小丑</strong><br />
        <sub>作者 <a href="https://x.com/milk75423">【POUND】 @milk75423</a> · 45s · 写实电影感单首帧</sub>
      </p>
      <p>化名规避品牌角色，四幕 19 镜，破坏累积不重置，平局收尾。</p>
      <p><a href="gallery/67-milk75423-colonel-vs-clown-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/milk75423/status/2134495712893403553">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/68-nicuks-clan-head-iron-fan-45s.md">
        <img src="assets/gallery/68-nicuks-clan-head-iron-fan-45s-cover.jpg" alt="68 宗族女首领铁扇迎战夜袭者" width="100%" />
      </a>
      <p>
        <strong>68 · 宗族女首领铁扇迎战夜袭者</strong><br />
        <sub>作者 <a href="https://x.com/Nicuks_">Nico Kohl @Nicuks_</a> · 45s · 2.5D动画纯文生</sub>
      </p>
      <p>零参考图 36 镜硬切，逐秒 ACT/FACE/BODY，发型与烟的状态锁。</p>
      <p><a href="gallery/68-nicuks-clan-head-iron-fan-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Nicuks_/status/2134562368688734439">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/69-mgfx29-ink-monk-red-threads-45s.md">
        <img src="assets/gallery/69-mgfx29-ink-monk-red-threads-45s-cover.jpg" alt="69 水墨僧对红线傀儡" width="100%" />
      </a>
      <p>
        <strong>69 · 水墨僧对红线傀儡</strong><br />
        <sub>作者 <a href="https://x.com/mgfx29">MUSTAFA @mgfx29</a> · 45s · 2.5D动画首尾帧</sub>
      </p>
      <p>约 30 短镜硬切，能力物理化，黑墨对红线，血月睁眼收尾。</p>
      <p><a href="gallery/69-mgfx29-ink-monk-red-threads-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/mgfx29/status/2134563333751918783">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/70-ponzponz15-taisho-romance-26s.md">
        <img src="assets/gallery/70-ponzponz15-taisho-romance-26s-cover.jpg" alt="70 大正浪漫无限推镜一镜到底" width="100%" />
      </a>
      <p>
        <strong>70 · 大正浪漫无限推镜一镜到底</strong><br />
        <sub>作者 <a href="https://x.com/ponzponz15">ぽんず @ponzponz15</a> · 26s · 手绘2D一镜到底</sub>
      </p>
      <p>唱针到裙摆琴键到袖口跑道，嵌套 Zoom 只拉远一次揭晓。</p>
      <p><a href="gallery/70-ponzponz15-taisho-romance-26s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ponzponz15/status/2134591789365670358">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/71-primee32-roses-vs-daisy-24s.md">
        <img src="assets/gallery/71-primee32-roses-vs-daisy-24s-cover.jpg" alt="71 50朵玫瑰对1朵雏菊双线对比" width="100%" />
      </a>
      <p>
        <strong>71 · 50 朵玫瑰对 1 朵雏菊双线对比</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 24s · 竖屏真人感</sub>
      </p>
      <p>冷暖光分双线，五镜硬切写到小数点，分屏收尾合并。</p>
      <p><a href="gallery/71-primee32-roses-vs-daisy-24s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2134585955038154945">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/72-tngtng192073-eva-unit01-awakening-7s.md">
        <img src="assets/gallery/72-tngtng192073-eva-unit01-awakening-7s-cover.jpg" alt="72 EVA初号机觉醒纯文生" width="100%" />
      </a>
      <p>
        <strong>72 · EVA 初号机觉醒 7 秒纯文生</strong><br />
        <sub>作者 <a href="https://x.com/tngtng192073">Wasabi Bear @tngtng192073</a> · 7s · 纯文生视频</sub>
      </p>
      <p>无垫图五段时间码，灵魂巨影慢半拍同步，VHS 干扰绑事件。</p>
      <p><a href="gallery/72-tngtng192073-eva-unit01-awakening-7s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/tngtng192073/status/2134609109760774209">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/73-heyabhishek-lost-wind-chime-15s.md">
        <img src="assets/gallery/73-heyabhishek-lost-wind-chime-15s-cover.jpg" alt="73 The Lost Wind Chime分镜板到成片" width="100%" />
      </a>
      <p>
        <strong>73 · The Lost Wind Chime 分镜板到成片</strong><br />
        <sub>作者 <a href="https://x.com/HeyAbhishek">Abhishek @HeyAbhishek</a> · 15s · 分镜板工作流</sub>
      </p>
      <p>一张开发板锁角色与八镜，首帧重绘，焦段逐格对位。</p>
      <p><a href="gallery/73-heyabhishek-lost-wind-chime-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/HeyAbhishek/status/2134624136303722518">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/74-pound75423-tesla-vs-edison-45s.md">
        <img src="assets/gallery/74-pound75423-tesla-vs-edison-45s-cover.jpg" alt="74 特斯拉对爱迪生电流之战一镜到底" width="100%" />
      </a>
      <p>
        <strong>74 · 特斯拉对爱迪生 电流之战一镜到底</strong><br />
        <sub>作者 <a href="https://x.com/pound75423">Good FortuneX @pound75423</a> · 45s · 一镜到底</sub>
      </p>
      <p>暖黄对冷白灯光当记分牌，六段分秒叙事，三句台词收尾。</p>
      <p><a href="gallery/74-pound75423-tesla-vs-edison-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/pound75423/status/2134651364303421664">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/75-goodmanprotocol-cabaret-concert-45s.md">
        <img src="assets/gallery/75-goodmanprotocol-cabaret-concert-45s-cover.jpg" alt="75 午夜歌舞厅红羽扇演唱会" width="100%" />
      </a>
      <p>
        <strong>75 · 午夜歌舞厅红羽扇演唱会</strong><br />
        <sub>作者 <a href="https://x.com/Goodmanprotocol">Saul Goodman @Goodmanprotocol</a> · 45s · 写实真人演唱会</sub>
      </p>
      <p>五段 10 秒时间码，麦克风加红羽扇双道具锁人，景别走弧线。</p>
      <p><a href="gallery/75-goodmanprotocol-cabaret-concert-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Goodmanprotocol/status/2134664373356650588">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/76-primee32-caesar-cleopatra-bathroom-25s.md">
        <img src="assets/gallery/76-primee32-caesar-cleopatra-bathroom-25s-cover.jpg" alt="76 凯撒被赶出浴室抱爆米花" width="100%" />
      </a>
      <p>
        <strong>76 · 凯撒被赶出浴室，抱着爆米花回来</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 25s · 写实真人喜剧短剧</sub>
      </p>
      <p>11 镜硬切时间点写死，每镜一动作一句台词，爆米花桶当包袱道具。</p>
      <p><a href="gallery/76-primee32-caesar-cleopatra-bathroom-25s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2134693769366630785">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/77-leayaana-hotel-elevator-lipstick-10s.md">
        <img src="assets/gallery/77-leayaana-hotel-elevator-lipstick-10s-cover.jpg" alt="77 老酒店电梯涂口红转头直视镜头" width="100%" />
      </a>
      <p>
        <strong>77 · 老酒店电梯涂完口红，转头直视镜头</strong><br />
        <sub>作者 <a href="https://x.com/leayaana">Leayana @leayaana</a> · 10s · JSON 字段化提示词</sub>
      </p>
      <p>九字段 JSON 拆工种，四拍小动作链，缓慢推镜落到直视镜头。</p>
      <p><a href="gallery/77-leayaana-hotel-elevator-lipstick-10s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/leayaana/status/2134696329960153282">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/78-edizkan-last-forest-queen-30s.md">
        <img src="assets/gallery/78-edizkan-last-forest-queen-30s-cover.jpg" alt="78 最后的森林女王巨兽低头群兽跪拜" width="100%" />
      </a>
      <p>
        <strong>78 · 最后的森林女王，群兽跪拜成浪</strong><br />
        <sub>作者 <a href="https://x.com/edizkan_">Edizkan @edizkan_</a> · 30s · 暗黑奇幻单段运镜链</sub>
      </p>
      <p>一条提示词一条运镜链，巨兽低头臣服，跪拜像波浪扩散进森林。</p>
      <p><a href="gallery/78-edizkan-last-forest-queen-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/edizkan_/status/2134779628132970904">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/79-yeshanghui-mendeleev-vs-darwin-30s.md">
        <img src="assets/gallery/79-yeshanghui-mendeleev-vs-darwin-30s-cover.jpg" alt="79 门捷列夫对达尔文元素周期表对生命树" width="100%" />
      </a>
      <p>
        <strong>79 · 门捷列夫 vs 达尔文，13 镜 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/yeshanghui">HaiMo 星然 @yeshanghui</a> · 30s · 二维手绘动作戏</sub>
      </p>
      <p>三张参考图分工，受力反馈写到帧，一小块弧片埋全片伏笔。</p>
      <p><a href="gallery/79-yeshanghui-mendeleev-vs-darwin-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/yeshanghui/status/2134789121315057750">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/80-janmexico-neon-rain-night-market-45s.md">
        <img src="assets/gallery/80-janmexico-neon-rain-night-market-45s-cover.jpg" alt="80 霓虹雨夜市14镜美食蒙太奇" width="100%" />
      </a>
      <p>
        <strong>80 · 霓虹雨夜市，14 镜美食蒙太奇 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/janmexico">Jan @janmexico</a> · 45s · 纯文生一次直出</sub>
      </p>
      <p>胶片机身参数定质感，霓虹红青双英雄色，结尾 NO BGM 死命令只留现场声。</p>
      <p><a href="gallery/80-janmexico-neon-rain-night-market-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/janmexico/status/2134816208264253913">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/81-iamzvai-deep-sea-empress-vs-solar-sovereign-45s.md">
        <img src="assets/gallery/81-iamzvai-deep-sea-empress-vs-solar-sovereign-45s-cover.jpg" alt="81 深海腐蚀女帝对赤阳烈焰君主双变身死斗" width="100%" />
      </a>
      <p>
        <strong>81 · 深海女帝对赤阳君主，30 镜双变身 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/iamzvai">iamzv @iamzvai</a> · 45s · MJ V9 参考图</sub>
      </p>
      <p>五张参考图写成变身箭头，技能 A/B 编号加码，30 镜每镜 1.5 秒硬切。</p>
      <p><a href="gallery/81-iamzvai-deep-sea-empress-vs-solar-sovereign-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/iamzvai/status/2134853877019324847">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/82-sheep-newyear-intangible-45s.md">
        <img src="assets/gallery/82-sheep-newyear-cover.jpg" alt="82 非遗小羊过年：皮影窗花与盛世烟花" width="100%" />
      </a>
      <p>
        <strong>82 · 非遗小羊过年：皮影窗花与盛世烟花</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 45s · 18 段精细切片</sub>
      </p>
      <p>单首帧水墨小羊穿越泥塑青花皮影窗花，36s 半拍静音点睛接万家灯火烟花盛世。</p>
      <p><a href="gallery/82-sheep-newyear-intangible-45s.md">查看首帧与完整 45 秒提示词 ↗</a></p>
    </td>
        <td width="50%" align="left" valign="top">
      <a href="gallery/83-imastudio-forest-landslide-disaster-45s.md">
        <img src="assets/gallery/83-imastudio-forest-landslide-disaster-45s-cover.jpg" alt="83 原始森林山体滑坡双人灾难惊悚" width="100%" />
      </a>
      <p>
        <strong>83 · 原始森林山体滑坡，灾难惊悚 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/ImaStudio_ai">Ima Studio @ImaStudio_ai</a> · 45s · 双模型分屏对比</sub>
      </p>
      <p>灾难四级加码，14 段时间码，摄影器材清单加物理连续性专章。</p>
      <p><a href="gallery/83-imastudio-forest-landslide-disaster-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ImaStudio_ai/status/2134957256362062022">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/84-imhealmachine-super-robot-wars-45s.md">
        <img src="assets/gallery/84-imhealmachine-super-robot-wars-45s-cover.jpg" alt="84 机战风必杀技演出：半仿生少女的一击" width="100%" />
      </a>
      <p>
        <strong>84 · 机战风必杀技演出，半仿生少女 45 秒一击</strong><br />
        <sub>作者 <a href="https://x.com/imhealmachine">imhealingmachine @imhealmachine</a> · 45s · MJ 参考图加 GPT 叠 UI</sub>
      </p>
      <p>参考图静止 0.5 秒硬切，敌人 29 秒才登场，16 段时间码全程蓄力一击。</p>
      <p><a href="gallery/84-imhealmachine-super-robot-wars-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/imhealmachine/status/2134985854158565430">原帖视频 ↗</a></p>
    <td width="50%" align="left" valign="top">
      <a href="gallery/85-itspixieverse-empty-air-45s.md">
        <img src="assets/gallery/85-itspixieverse-empty-air-45s-cover.jpg" alt="85 EMPTY AIR 花瓣旋涡抽走脚下空气" width="100%" />
      </a>
      <p>
        <strong>85 · 《EMPTY AIR》花瓣旋涡抽走脚下空气 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/itsPixieVerse">PIXEL @itsPixieVerse</a> · 45s · 日式半写实3D CG</sub>
      </p>
      <p>起始帧动画，13 段时间码每段 Cut 加 ACTING 加 SFX，花瓣旋涡抽走对手脚下空气。</p>
      <p><a href="gallery/85-itspixieverse-empty-air-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/itsPixieVerse/status/2134996871945056757">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/86-justsharon7-pizza-vs-burger-45s.md">
        <img src="assets/gallery/86-justsharon7-pizza-vs-burger-45s-cover.jpg" alt="86 披萨大师 vs 汉堡王：食物属性变招式系统" width="100%" />
      </a>
      <p>
        <strong>86 · 披萨大师 vs 汉堡王 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Just_sharon7">Sharon Riley @Just_sharon7</a> · 45s · 日式动作动漫</sub>
      </p>
      <p>食物属性直接变招式系统，9 段时间码打一个完整回合，结尾融合反转回收标题梗。</p>
      <p><a href="gallery/86-justsharon7-pizza-vs-burger-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Just_sharon7/status/2135012307361202675">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/87-johnagi168-anime-romance-kiss-30s.md">
        <img src="assets/gallery/87-johnagi168-anime-romance-kiss-30s-cover.jpg" alt="87 动漫感情戏：上下反向的第一吻" width="100%" />
      </a>
      <p>
        <strong>87 · 动漫感情戏，上下反向的第一吻 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/johnAGI168">John @johnAGI168</a> · 30s · 纯文字生成</sub>
      </p>
      <p>先写站位几何再写情绪，13 镜硬切配焦段清单，两次吻各只发生一次、跨镜头延续。</p>
      <p><a href="gallery/87-johnagi168-anime-romance-kiss-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/johnAGI168/status/2135022518264369295">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/88-tokyovalentine-space-opera-duel-45s.md">
        <img src="assets/gallery/88-tokyovalentine-space-opera-duel-45s-cover.jpg" alt="88 太空歌剧：一人闯入机器帝国" width="100%" />
      </a>
      <p>
        <strong>88 · 太空歌剧，一人闯入机器帝国 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/tokyo_Valentine">とすくん @tokyo_Valentine</a> · 45s · 逐秒硬切</sub>
      </p>
      <p>三视图锁三组角色，45 段逐秒硬切清兵对决，断腕黑场落在金属落地声上。</p>
      <p><a href="gallery/88-tokyovalentine-space-opera-duel-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/tokyo_Valentine/status/2135065074033435125">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/89-janmexico-liquid-titanium-exploded-45s.md">
        <img src="assets/gallery/89-janmexico-liquid-titanium-exploded-45s-cover.jpg" alt="89 零重力产品爆炸拆解：Liquid Titanium" width="100%" />
      </a>
      <p>
        <strong>89 · 零重力产品爆炸拆解，Liquid Titanium 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/janmexico">Jan @janmexico</a> · 45s · 纯文生</sub>
      </p>
      <p>五件产品零重力拆开又同时飞回，14 镜每镜 3 秒，命名调色统一全片。</p>
      <p><a href="gallery/89-janmexico-liquid-titanium-exploded-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/janmexico/status/2135072892421361799">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/90-youralphamom-pizza-pinch-bonk-15s.md">
        <img src="assets/gallery/90-youralphamom-pizza-pinch-bonk-15s-cover.jpg" alt="90 无对白披萨喜剧：捏腰与平底锅" width="100%" />
      </a>
      <p>
        <strong>90 · 无对白披萨喜剧，捏腰换平底锅 15 秒</strong><br />
        <sub>作者 <a href="https://x.com/YourAlphaMom">Alpha Mom @YourAlphaMom</a> · 15s · DV手持真人喜剧</sub>
      </p>
      <p>一句对白没有，笑话全靠眼神和停顿，9 镜硬切最后落在垂下的披萨尖上。</p>
      <p><a href="gallery/90-youralphamom-pizza-pinch-bonk-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/YourAlphaMom/status/2135111125352288459">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/91-leayaana-grand-staircase-gown-8s.md">
        <img src="assets/gallery/91-leayaana-grand-staircase-gown-8s-cover.jpg" alt="91 一张自拍换上缎面礼服：大理石楼梯" width="100%" />
      </a>
      <p>
        <strong>91 · 一张自拍换上缎面礼服，大理石楼梯缓推 8 秒</strong><br />
        <sub>作者 <a href="https://x.com/leayaana">Leayana @leayaana</a> · 8s · 照片换装图生视频</sub>
      </p>
      <p>九字段 JSON 模板，身份锁写到眼镜，上传自己的照片就能套用。</p>
      <p><a href="gallery/91-leayaana-grand-staircase-gown-8s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/leayaana/status/2135133410905759846">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/92-bydancorral-tech-billionaire-anime-battle-107s.md">
        <img src="assets/gallery/92-bydancorral-tech-billionaire-anime-battle-107s-cover.jpg" alt="92 科技大佬接力动漫对战：金门大桥" width="100%" />
      </a>
      <p>
        <strong>92 · 科技大佬接力动漫对战，三段拼成 107 秒</strong><br />
        <sub>作者 <a href="https://x.com/bydancorral">Dan Corral @bydancorral</a> · 107s · 三段拼接接力对战</sub>
      </p>
      <p>Sam、Zuck、Bezos、Elon 在金门大桥接力单挑，每段首镜无缝承接上段结尾。</p>
      <p><a href="gallery/92-bydancorral-tech-billionaire-anime-battle-107s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/bydancorral/status/2135152047393747265">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/93-n1n3vasthr33h-watercolor-hand-dance-15s.md">
        <img src="assets/gallery/93-n1n3vasthr33h-watercolor-hand-dance-15s-cover.jpg" alt="93 水彩少女手势舞：参考图锁脸" width="100%" />
      </a>
      <p>
        <strong>93 · 水彩少女 15 秒手势舞，参考图锁脸锁装</strong><br />
        <sub>作者 <a href="https://x.com/N1n3VASthR33H">d!l3+ttant3 @N1n3VASthR33H</a> · 15s · 参考图手势舞</sub>
      </p>
      <p>特征清单逐项锁死螺旋瞳孔和碎花袖，五段三秒把手势按拍拆开。</p>
      <p><a href="gallery/93-n1n3vasthr33h-watercolor-hand-dance-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/N1n3VASthR33H/status/2135155442867446131">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/94-skyebrows-half-speed-fight-15s.md">
        <img src="assets/gallery/94-skyebrows-half-speed-fight-15s-cover.jpg" alt="94 半速慢动作打斗：黄运动服侧踢" width="100%" />
      </a>
      <p>
        <strong>94 · 半速慢动作打斗测试，0.5x 时钟压伪影</strong><br />
        <sub>作者 <a href="https://x.com/Skyebrows">Skye Freeman @Skyebrows</a> · 15s · 一镜到底打斗</sub>
      </p>
      <p>相机、拳头、重力、声音全走同一条半速时钟，接触帧明令不许用闪光遮。</p>
      <p><a href="gallery/94-skyebrows-half-speed-fight-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Skyebrows/status/2135171851370545639">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/95-janmexico-1984-coast-chase-45s.md">
        <img src="assets/gallery/95-janmexico-1984-coast-chase-45s-cover.jpg" alt="95 1984 金色黄昏海岸追逐：三辆跑车" width="100%" />
      </a>
      <p>
        <strong>95 · 1984 金色黄昏海岸追逐，三辆传奇跑车 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/janmexico">Jan @janmexico</a> · 45s · 纯文生追逐</sub>
      </p>
      <p>胶片机身参数加命名调色，15 镜每镜 3 秒，微距与直升机全景交替。</p>
      <p><a href="gallery/95-janmexico-1984-coast-chase-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/janmexico/status/2135178562038628806">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/96-saniaspeaks-home-renovation-anime-45s.md">
        <img src="assets/gallery/96-saniaspeaks-home-renovation-anime-45s-cover.jpg" alt="96 情侣装修旧屋：门廊挂灯" width="100%" />
      </a>
      <p>
        <strong>96 · 情侣装修旧屋，六段爱情动漫短片 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/saniaspeaks_">𝗦𝗮𝗻𝗶𝗮 @saniaspeaks_</a> · 45s · 2D手绘动画</sub>
      </p>
      <p>色彩从灰暗渐变到金绿，六段每段一个动词，无对白靠小互动推进感情。</p>
      <p><a href="gallery/96-saniaspeaks-home-renovation-anime-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/saniaspeaks_/status/2135239384270266829">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/97-mrdascreates-coffee-cup-miniature-30s.md">
        <img src="assets/gallery/97-mrdascreates-coffee-cup-miniature-30s-cover.jpg" alt="97 咖啡杯微缩世界：牛奶巨浪" width="100%" />
      </a>
      <p>
        <strong>97 · 咖啡杯里的微缩世界，一滴牛奶掀起巨浪 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/MrDasCreates">Mr Das @MrDasCreates</a> · 30s · 一镜尺度转换</sub>
      </p>
      <p>单段提示词三幕：推近进村、一滴牛奶成海啸、拉回原杯闭环。</p>
      <p><a href="gallery/97-mrdascreates-coffee-cup-miniature-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/MrDasCreates/status/2135232979379290200">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/98-techhalla-red-wedding-anime-40s.md">
        <img src="assets/gallery/98-techhalla-red-wedding-anime-40s-cover.jpg" alt="98 红色婚礼日式动画版：烛光宴会厅举杯" width="100%" />
      </a>
      <p>
        <strong>98 · 红色婚礼日式动画版，烛光宴会厅六段崩塌 40 秒</strong><br />
        <sub>作者 <a href="https://x.com/techhalla">TechHalla @techhalla</a> · 40s · 参考图构图锁</sub>
      </p>
      <p>三层构图锁群像，六段从举杯到全场崩塌，王冠状态全程点名。</p>
      <p><a href="gallery/98-techhalla-red-wedding-anime-40s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/techhalla/status/2135254015067758775">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/99-john3hdx-guangxi-sugarcane-kungfu-45s.md">
        <img src="assets/gallery/99-john3hdx-guangxi-sugarcane-kungfu-45s-cover.jpg" alt="99 广西老表的甘蔗地：真人功夫喜剧" width="100%" />
      </a>
      <p>
        <strong>99 · 广西老表的甘蔗地，真人功夫喜剧 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/John3hdx">27 @John3hdx</a> · 45s · 中文逐秒分镜</sub>
      </p>
      <p>击中反馈先写成七项清单再逐镜调用，八幕逐秒打完五人，最后递甘蔗收尾。</p>
      <p><a href="gallery/99-john3hdx-guangxi-sugarcane-kungfu-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/John3hdx/status/2135290106697367922">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/100-alexallinai-crows-zero-corridor-45s.md">
        <img src="assets/gallery/100-alexallinai-crows-zero-corridor-45s-cover.jpg" alt="100 热血高校式走廊一镜到底：走廊飞踢" width="100%" />
      </a>
      <p>
        <strong>100 · 热血高校式走廊一镜到底，踹开天台门 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Alex_allinai">Alex Zhang @Alex_allinai</a> · 45s · 一镜到底</sub>
      </p>
      <p>首帧逐项继承锁人锁景，走廊打到天台门，重击闪黑白漫画帧。</p>
      <p><a href="gallery/100-alexallinai-crows-zero-corridor-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alex_allinai/status/2135296033638817924">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/101-aiwitholiviaa-norway-travel-film-30s.md">
        <img src="assets/gallery/101-aiwitholiviaa-norway-travel-film-30s-cover.jpg" alt="101 挪威海岸情侣旅行片：营地并肩行走" width="100%" />
      </a>
      <p>
        <strong>101 · 挪威海岸情侣旅行片，九场景硬切 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/Aiwitholiviaa">Olivia Hayes @Aiwitholiviaa</a> · 30s · 写实旅行片</sub>
      </p>
      <p>不写时间码，九个场景一句话列完硬切，风与物理词撑写实感，一句旁白收尾。</p>
      <p><a href="gallery/101-aiwitholiviaa-norway-travel-film-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Aiwitholiviaa/status/2135305338270441943">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/102-yeshanghui-vangogh-vs-tesla-30s.md">
        <img src="assets/gallery/102-yeshanghui-vangogh-vs-tesla-30s-cover.jpg" alt="102 梵高 vs 特斯拉：巨型向日葵" width="100%" />
      </a>
      <p>
        <strong>102 · 梵高 vs 特斯拉，向日葵才是终极武器 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/yeshanghui">HaiMo 星然 @yeshanghui</a> · 30s · 历史人物对决</sub>
      </p>
      <p>三参考图分工定造型与首帧，12 镜子时码卡攻防，招式复现改结果定胜负。</p>
      <p><a href="gallery/102-yeshanghui-vangogh-vs-tesla-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/yeshanghui/status/2135250206295998464">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/103-haithamalhajji-dead-mans-hand-45s.md">
        <img src="assets/gallery/103-haithamalhajji-dead-mans-hand-45s-cover.jpg" alt="103 西部酒馆枪剑混战：影子先到牌桌" width="100%" />
      </a>
      <p>
        <strong>103 · 西部酒馆枪剑混战，A-roll/B-roll 双生成 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/HaithamAlHajji">Haitham Al-Hajji @HaithamAlHajji</a> · 45s×2 · 参考板</sub>
      </p>
      <p>同一张四宫格参考板跑两次，第二次不重抽、派第二机位补拍，剪辑留选项。</p>
      <p><a href="gallery/103-haithamalhajji-dead-mans-hand-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/HaithamAlHajji/status/2135102745095098412">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/104-tngtng192073-malenia-vs-radahn-45s.md">
        <img src="assets/gallery/104-tngtng192073-malenia-vs-radahn-45s-cover.jpg" alt="104 玛莲妮亚 vs 拉塔恩：艾奥尼亚之战" width="100%" />
      </a>
      <p>
        <strong>104 · 玛莲妮亚 vs 拉塔恩，艾奥尼亚之战第一幕 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/tngtng192073">Wasabi Bear（芥末辣） @tngtng192073</a> · 45s · 纯文生</sub>
      </p>
      <p>无参考图靠角色设定锁造型，义肢锁销松脱埋伏笔，负面提示词按翻车类型分组穷举。</p>
      <p><a href="gallery/104-tngtng192073-malenia-vs-radahn-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/tngtng192073/status/2135242175759913360">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/105-aiamfurufuru-shiba-wrestling-anime-45s.md">
        <img src="assets/gallery/105-aiamfurufuru-shiba-wrestling-anime-45s-cover.jpg" alt="105 柴犬变身摔角手：卧室大战蟑螂武士" width="100%" />
      </a>
      <p>
        <strong>105 · 柴犬变身摔角手，卧室大战蟑螂武士 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/ai_am_furufuru">ふるふるの大冒険 @ai_am_furufuru</a> · 45s · 手绘2D</sub>
      </p>
      <p>场景地图定死房间方位，运镜按情绪分三档，作画帧率 on twos/on ones 写进风格段。</p>
      <p><a href="gallery/105-aiamfurufuru-shiba-wrestling-anime-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ai_am_furufuru/status/2135341067650343118">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/106-mayz1169-dialga-vs-palkia-45s.md">
        <img src="assets/gallery/106-mayz1169-dialga-vs-palkia-45s-cover.jpg" alt="106 帝牙卢卡 vs 帕路奇亚：时空双神对决" width="100%" />
      </a>
      <p>
        <strong>106 · 帝牙卢卡 vs 帕路奇亚，时空双神五幕对决 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Mayz1169">Kiki @Mayz1169</a> · 45s · 首帧锁定</sub>
      </p>
      <p>首帧即碰撞不给对峙，最高优先级声明双方同时攻防，冰青与品红颜色归属锁死阵营。</p>
      <p><a href="gallery/106-mayz1169-dialga-vs-palkia-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Mayz1169/status/2135337223889486062">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/107-boninmadrid-anime-mv-beat-law-14s.md">
        <img src="assets/gallery/107-boninmadrid-anime-mv-beat-law-14s-cover.jpg" alt="107 动漫 MV 副歌卡点：TIMING LAW" width="100%" />
      </a>
      <p>
        <strong>107 · 动漫 MV 副歌卡点，TIMING LAW 逐拍落点 14 秒</strong><br />
        <sub>作者 <a href="https://x.com/BoninMadrid">Bon @BoninMadrid</a> · 14s副歌 · 151 BPM</sub>
      </p>
      <p>卡点写姿势落点不写动作起点，蓄力永远在 HIT 之前，背景当舞伴每镜单独写。</p>
      <p><a href="gallery/107-boninmadrid-anime-mv-beat-law-14s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/BoninMadrid/status/2135356317141229732">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/108-fattybagz-liberated-robot-meadow-27s.md">
        <img src="assets/gallery/108-fattybagz-liberated-robot-meadow-27s-cover.jpg" alt="108 机器人女性走过草原与马群，《LIBERATED》诗意科幻 27 秒" width="100%" />
      </a>
      <p>
        <strong>108 · 机器人女性走过草原与马群，《LIBERATED》诗意科幻 27 秒</strong><br />
        <sub>作者 <a href="https://x.com/fattybagz">fattybagz @fattybagz</a> · 27s · 首尾帧</sub>
      </p>
      <p>8 个命名镜头先定情绪弧线，首帧管开场、尾帧管脸，声音段先禁音乐只留环境层。</p>
      <p><a href="gallery/108-fattybagz-liberated-robot-meadow-27s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/fattybagz/status/2135460459348422811">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/109-kiberalla-grandma-taxi-chase-31s.md">
        <img src="assets/gallery/109-kiberalla-grandma-taxi-chase-31s-cover.jpg" alt="109 奶奶坐出租车夜城飙车，逐秒分镜喜剧 31 秒" width="100%" />
      </a>
      <p>
        <strong>109 · 奶奶坐出租车夜城飙车，逐秒分镜喜剧 31 秒</strong><br />
        <sub>作者 <a href="https://x.com/Kiber_Alla">Kiber Alla @Kiber_Alla</a> · 31s · 逐秒分镜</sub>
      </p>
      <p>银幕方向单独成段锁死轴线，一镜一个动作首尾相接，笑点靠反应镜不靠台词。</p>
      <p><a href="gallery/109-kiberalla-grandma-taxi-chase-31s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Kiber_Alla/status/2135747553815826722">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/110-mgfx29-viking-dragon-ocean-41s.md">
        <img src="assets/gallery/110-mgfx29-viking-dragon-ocean-41s-cover.jpg" alt="110 维京老人海上战海龙，27 镜硬切到巨眼睁开 41 秒" width="100%" />
      </a>
      <p>
        <strong>110 · 维京老人海上战海龙，27 镜硬切到巨眼睁开 41 秒</strong><br />
        <sub>作者 <a href="https://x.com/mgfx29">MUSTAFA @mgfx29</a> · 41s · 首尾帧</sub>
      </p>
      <p>龙头房子大、人永远渺小的体型差铁律，暖金只归主角，结尾先收再翻。</p>
      <p><a href="gallery/110-mgfx29-viking-dragon-ocean-41s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/mgfx29/status/2135748583140048960">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/111-xabzxbt-horse-goat-terrace-30s.md">
        <img src="assets/gallery/111-xabzxbt-horse-goat-terrace-30s-cover.jpg" alt="111 马年与羊年露台外打斗，主角只想吃柑橘 30 秒" width="100%" />
      </a>
      <p>
        <strong>111 · 马年与羊年露台外打斗，主角只想吃柑橘 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/xabzxbt">Andrew R. @xabzxbt</a> · 30s · 参考表</sub>
      </p>
      <p>参考表首帧先声明不是影片，6 面板地图逐格交代，冷暖颜色按阵营锁死。</p>
      <p><a href="gallery/111-xabzxbt-horse-goat-terrace-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/xabzxbt/status/2135755266675093927">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/112-alinreaper05-orbital-station-45s.md">
        <img src="assets/gallery/112-alinreaper05-orbital-station-45s-cover.jpg" alt="112 环绕巨型旋转空间站，极光与太阳耀斑一镜到底 45 秒" width="100%" />
      </a>
      <p>
        <strong>112 · 环绕巨型旋转空间站，极光与太阳耀斑一镜到底 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Alin_Reaper05">Alin @Alin_Reaper05</a> · 45s · 单段提示词</sub>
      </p>
      <p>约 90 词一条轨道运镜撑满 45 秒，小无人机衬尺度，NASA 摄影感定质感。</p>
      <p><a href="gallery/112-alinreaper05-orbital-station-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alin_Reaper05/status/2135819370450546759">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/113-alextctr-charcoal-portrait-45s.md">
        <img src="assets/gallery/113-alextctr-charcoal-portrait-45s-cover.jpg" alt="113 空白素描纸上炭笔肖像逐笔成形，首尾帧 45 秒" width="100%" />
      </a>
      <p>
        <strong>113 · 空白素描纸上炭笔肖像逐笔成形，首尾帧 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Alex_TCTR">Alex | TCTR @Alex_TCTR</a> · 45s · 首尾帧</sub>
      </p>
      <p>首尾帧钉死结果，15 段逐笔顺序照真实作画，三次换工具写成时间表。</p>
      <p><a href="gallery/113-alextctr-charcoal-portrait-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alex_TCTR/status/2135841956060332215">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/114-malikai883-mosquito-monster-50s.md">
        <img src="assets/gallery/114-malikai883-mosquito-monster-50s-cover.jpg" alt="114 蚊子吵醒沉睡怪物的日式动漫喜剧 50 秒" width="100%" />
      </a>
      <p>
        <strong>114 · 蚊子吵醒沉睡怪物的日式动漫喜剧 50 秒</strong><br />
        <sub>作者 <a href="https://x.com/MalikAi883">MalikAi @MalikAi883</a> · 50s · 场景段</sub>
      </p>
      <p>字段齐全的新手模板结构，一只蚊子触发能量爆发，成片跑偏处已注明。</p>
      <p><a href="gallery/114-malikai883-mosquito-monster-50s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/MalikAi883/status/2136002651125121423">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/115-alinreaper05-elderly-farewell-fleet-45s.md">
        <img src="assets/gallery/115-alinreaper05-elderly-farewell-fleet-45s-cover.jpg" alt="115 老妇人在飞船内与地球告别，迁移舰队启程 45 秒" width="100%" />
      </a>
      <p>
        <strong>115 · 老妇人在飞船内与地球告别，迁移舰队启程 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Alin_Reaper05">Alin @Alin_Reaper05</a> · 45s · 单段提示词</sub>
      </p>
      <p>镜头滑过倒影穿窗转场，一张地球照片当情感锚点，亲密与宏大一镜接完。</p>
      <p><a href="gallery/115-alinreaper05-elderly-farewell-fleet-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alin_Reaper05/status/2136036393147384134">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/116-iqrasaifi-frieren-jinwoo-duel-44s.md">
        <img src="assets/gallery/116-iqrasaifi-frieren-jinwoo-duel-44s-cover.jpg" alt="116 芙莉莲 vs 成振宇木厅对决，双色能量规则锁全片 44 秒" width="100%" />
      </a>
      <p>
        <strong>116 · 芙莉莲 vs 成振宇木厅对决，双色能量规则锁全片 44 秒</strong><br />
        <sub>作者 <a href="https://x.com/IqrasaifiAI">Iqra Saifi @IqrasaifiAI</a> · 44s · 双色能量规则</sub>
      </p>
      <p>先立颜色归属规则再写逐镜时间码，冲击帧细到 0.1 秒，收尾对撞左右不串色。</p>
      <p><a href="gallery/116-iqrasaifi-frieren-jinwoo-duel-44s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/IqrasaifiAI/status/2136042974261993975">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/117-alextctr-jobs-vs-gates-anime-fight-120s.md">
        <img src="assets/gallery/117-alextctr-jobs-vs-gates-anime-fight-120s-cover.jpg" alt="117 Jobs vs Gates 两分钟动漫打斗，四段末帧接力" width="100%" />
      </a>
      <p>
        <strong>117 · Jobs vs Gates 两分钟动漫打斗，四段末帧接力</strong><br />
        <sub>作者 <a href="https://x.com/Alex_TCTR">Alex @Alex_TCTR</a> · 120s · 末帧接力</sub>
      </p>
      <p>先写给 LLM 的 brief 定规则，再产出 4 段提示词末帧接力，成本全公开。</p>
      <p><a href="gallery/117-alextctr-jobs-vs-gates-anime-fight-120s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alex_TCTR/status/2135481176106397834">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/118-johnsmith5912-do-not-go-home-30s.md">
        <img src="assets/gallery/118-johnsmith5912-do-not-go-home-30s-cover.jpg" alt="118 雨夜街道恐怖短片，警告牌与另一个自己 30 秒" width="100%" />
      </a>
      <p>
        <strong>118 · 雨夜街道恐怖短片，警告牌与另一个自己 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/JohnSmith5912">John Smith @JohnSmith5912</a> · 30s · 时间戳分场景</sub>
      </p>
      <p>一句警告牵引全片，场景按恐惧阶梯递进，声音单独成段。</p>
      <p><a href="gallery/118-johnsmith5912-do-not-go-home-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/JohnSmith5912/status/2135731146633949597">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/119-abulu8-kangal-lane-at-dusk-45s.md">
        <img src="assets/gallery/119-abulu8-kangal-lane-at-dusk-45s-cover.jpg" alt="119 KANGAL 黄昏小巷，14 镜手持 TV 动漫 45 秒" width="100%" />
      </a>
      <p>
        <strong>119 · KANGAL 黄昏小巷，14 镜手持 TV 动漫 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/abulu8">Syed Abuthahir @abulu8</a> · 45s · 角色锁定</sub>
      </p>
      <p>无参考图先锁角色与对白地图，每镜写清谁不在画内。</p>
      <p><a href="gallery/119-abulu8-kangal-lane-at-dusk-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/abulu8/status/2135766597512151057">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/120-itamkio-last-angel-no-face-49s.md">
        <img src="assets/gallery/120-itamkio-last-angel-no-face-49s-cover.jpg" alt="120 无脸天使斩龙，翅膀一致性规则 49 秒" width="100%" />
      </a>
      <p>
        <strong>120 · 无脸天使斩龙，翅膀一致性规则 49 秒</strong><br />
        <sub>作者 <a href="https://x.com/itamkio">Itamkio @itamkio</a> · 49s · 一致性规则</sub>
      </p>
      <p>最容易丢的翅膀写成最高规则，主片外加替换镜头修局部。</p>
      <p><a href="gallery/120-itamkio-last-angel-no-face-49s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/itamkio/status/2136066877411525011">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/121-masonmosen-snow-globe-model-test-12s.md">
        <img src="assets/gallery/121-masonmosen-snow-globe-model-test-12s-cover.jpg" alt="121 同一提示词双模型对照，雨夜市集摇雪景球 12 秒" width="100%" />
      </a>
      <p>
        <strong>121 · 同一提示词双模型对照，雨夜市集摇雪景球 12 秒</strong><br />
        <sub>作者 <a href="https://x.com/MasonMosen">MasonMosen @MasonMosen</a> · 12s · 模型对照</sub>
      </p>
      <p>提示词没写球里装什么，Kling 自己补了小屋。没写明的细节模型替你决定。</p>
      <p><a href="gallery/121-masonmosen-snow-globe-model-test-12s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/MasonMosen/status/2136280125016789501">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/122-creaitivelabs-noodle-stall-four-model-test-8s.md">
        <img src="assets/gallery/122-creaitivelabs-noodle-stall-four-model-test-8s-cover.jpg" alt="122 同一提示词四模型对照，雨夜面摊三镜 8 秒" width="100%" />
      </a>
      <p>
        <strong>122 · 同一提示词四模型对照，雨夜面摊三镜 8 秒</strong><br />
        <sub>作者 <a href="https://x.com/CreaitiveLabs">ReAiLity Labs @CreaitiveLabs</a> · 8s · 模型对照</sub>
      </p>
      <p>纯文生不给首帧兜底，火、手、招牌、跨镜同脸一镜考一件。</p>
      <p><a href="gallery/122-creaitivelabs-noodle-stall-four-model-test-8s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/CreaitiveLabs/status/2136294045928300551">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/123-yaoxiao38111-newton-vs-mendel-45s.md">
        <img src="assets/gallery/123-yaoxiao38111-newton-vs-mendel-45s-cover.jpg" alt="123 牛顿 vs 孟德尔，科学家大战复刻 45 秒" width="100%" />
      </a>
      <p>
        <strong>123 · 牛顿 vs 孟德尔，科学家大战复刻 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/YaoXiao38111">小梦 @YaoXiao38111</a> · 45s · 文生视频</sub>
      </p>
      <p>引力星轨对藤蔓巨树，每 3 秒换一次局面，广场打成半星空半森林。</p>
      <p><a href="gallery/123-yaoxiao38111-newton-vs-mendel-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/YaoXiao38111/status/2136320940636262622">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/124-zarairahh-courtyard-sakuga-duel-30s.md">
        <img src="assets/gallery/124-zarairahh-courtyard-sakuga-duel-30s-cover.jpg" alt="124 黑白双姝校园庭院 sakuga 对决 30 秒" width="100%" />
      </a>
      <p>
        <strong>124 · 黑白双姝校园庭院 sakuga 对决 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/ZaraIrahh">Zara @ZaraIrahh</a> · 30s · sakuga</sub>
      </p>
      <p>反击者对进攻者先分工，10 段×3 秒打满，允许作画变形换速度感。</p>
      <p><a href="gallery/124-zarairahh-courtyard-sakuga-duel-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ZaraIrahh/status/2136329902324658452">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/125-alinreaper05-eclipse-dyson-swarm-45s.md">
        <img src="assets/gallery/125-alinreaper05-eclipse-dyson-swarm-45s-cover.jpg" alt="125 宇航员与日全食，黑盘拆成戴森群 45 秒" width="100%" />
      </a>
      <p>
        <strong>125 · 宇航员与日全食，黑盘拆成戴森群 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Alin_Reaper05">Alin @Alin_Reaper05</a> · 45s · 单段提示词</sub>
      </p>
      <p>人全程不动，黑盘拆成戴森群漏出金光。609 字符单段跑满 45 秒。</p>
      <p><a href="gallery/125-alinreaper05-eclipse-dyson-swarm-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alin_Reaper05/status/2136350670257037385">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/126-sheep-newyear-four-dimensions-45s.md">
        <img src="assets/gallery/126-sheep-newyear-four-dimensions-cover.jpg" alt="126 2027喜气羊羊：一个都不能少 四次元破壁贺岁" width="100%" />
      </a>
      <p>
        <strong>126 · 2027 喜气羊羊：一个都不能少（四次元破壁）</strong><br />
        <sub>作者 <strong>非叔的AIGC</strong> · 45s · 1080p 单首帧实测</sub>
      </p>
      <p>原创五福萌羊 2D 撕纸进 3D 庙会，中段炸回 2D 粗墨线银魂颜艺抓出没下班的马哥，再跃回 2D 绘本拜年闭环。</p>
      <p><a href="gallery/126-sheep-newyear-four-dimensions-45s.md">查看首帧、成片高光与完整 45 秒提示词 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/127-mayz1169-sumi-e-umbrella-dragon-lantern-36s.md">
        <img src="assets/gallery/127-mayz1169-sumi-e-umbrella-dragon-lantern-36s-cover.jpg" alt="127 水墨红伞少女斩纸龙灯 36 秒" width="100%" />
      </a>
      <p>
        <strong>127 · 水墨红伞少女斩纸龙灯，狐面纸偶屋顶战 36 秒</strong><br />
        <sub>作者 <a href="https://x.com/Mayz1169">Kiki @Mayz1169</a> · 36s · 水墨锁定</sub>
      </p>
      <p>黑白灰只留红伞与霓虹刃口，敌人全是纸，斩碎成纸屑再变烟花。</p>
      <p><a href="gallery/127-mayz1169-sumi-e-umbrella-dragon-lantern-36s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Mayz1169/status/2136417125720039842">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/128-milk75423-santa-vs-jesus-45s.md">
        <img src="assets/gallery/128-milk75423-santa-vs-jesus-45s-cover.jpg" alt="128 圣诞老人 vs 耶稣，浮世绘线条四幕对决 45 秒" width="100%" />
      </a>
      <p>
        <strong>128 · 圣诞老人 vs 耶稣，浮世绘线条四幕对决 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/milk75423">【POUND】 @milk75423</a> · 45s · 招式表先行</sub>
      </p>
      <p>先定两套招式表再排 18 镜，七连击集徽记引爆，大招对撞后平局和解。</p>
      <p><a href="gallery/128-milk75423-santa-vs-jesus-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/milk75423/status/2136420344345117015">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/129-azedai-time-freeze-city-street-45s.md">
        <img src="assets/gallery/129-azedai-time-freeze-city-street-45s-cover.jpg" alt="129 时间冻结城市街道，尖叫定格、响指恢复 45 秒" width="100%" />
      </a>
      <p>
        <strong>129 · 时间冻结城市街道，尖叫定格、响指恢复 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/azed_ai">Amira Zairi @azed_ai</a> · 45s · 旧提示词复用</sub>
      </p>
      <p>尖叫冻住整条街，穿行人群顺手改三处小事，响指恢复后逐个回收。</p>
      <p><a href="gallery/129-azedai-time-freeze-city-street-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/azed_ai/status/2136461269398143288">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/130-aanggaamc-breakpoint-nunchaku-45s.md">
        <img src="assets/gallery/130-aanggaamc-breakpoint-nunchaku-45s-cover.jpg" alt="130 BREAKPOINT II 双节棍一对十二，屋顶停车场 45 秒段" width="100%" />
      </a>
      <p>
        <strong>130 · BREAKPOINT II 双节棍一对十二，屋顶停车场 45 秒段</strong><br />
        <sub>作者 <a href="https://x.com/aanggaamc">aanggaamc @aanggaamc</a> · 45s段/成片137s · 武器接触锁</sub>
      </p>
      <p>参考板三分区锁身份、武器与起始帧，每一击必须真打中，十二人持续围攻不排队。</p>
      <p><a href="gallery/130-aanggaamc-breakpoint-nunchaku-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/aanggaamc/status/2136503548196360395">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/131-naiknelofar788-miniature-skateboard-bedroom-22s.md">
        <img src="assets/gallery/131-naiknelofar788-miniature-skateboard-bedroom-22s-cover.jpg" alt="131 微缩女孩滑板闯儿童房，巨型积木一镜到底 22 秒" width="100%" />
      </a>
      <p>
        <strong>131 · 微缩女孩滑板闯儿童房，巨型积木一镜到底 22 秒</strong><br />
        <sub>作者 <a href="https://x.com/Naiknelofar788">simeon-sanai @Naiknelofar788</a> · 22s · 微缩尺度</sub>
      </p>
      <p>极低机位贴背跟拍，三阶段速度递进，滑进关上的玩具箱消失收尾。</p>
      <p><a href="gallery/131-naiknelofar788-miniature-skateboard-bedroom-22s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Naiknelofar788/status/2136504000866619424">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/132-serjart7trp-jar-lid-romcom-30s.md">
        <img src="assets/gallery/132-serjart7trp-jar-lid-romcom-30s-cover.jpg" alt="132 拧不开的罐盖，无对白浪漫喜剧 30 秒" width="100%" />
      </a>
      <p>
        <strong>132 · 拧不开的罐盖，无对白浪漫喜剧 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/SerJArt7trp">RolfAI @SerJArt7trp</a> · 30s · 道具叙事</sub>
      </p>
      <p>拧罐盖换一个吻的小仪式，出差前他把三罐全提前拧松，闪回翻面。</p>
      <p><a href="gallery/132-serjart7trp-jar-lid-romcom-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/SerJArt7trp/status/2136524707939955051">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/133-huguclubs-rain-city-storyboard-25s.md">
        <img src="assets/gallery/133-huguclubs-rain-city-storyboard-25s-cover.jpg" alt="133 雨城双姝对决，分镜板逐格锚定 25 秒" width="100%" />
      </a>
      <p>
        <strong>133 · 雨城双姝对决，分镜板逐格锚定 25 秒</strong><br />
        <sub>作者 <a href="https://x.com/HuguClubs">JamesL @HuguClubs</a> · 25s · 分镜板锚定</sub>
      </p>
      <p>30格分镜板逐格点名，9个镜头只引用格号，水滴接跳格、收声音。</p>
      <p><a href="gallery/133-huguclubs-rain-city-storyboard-25s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/HuguClubs/status/2136551553419145378">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/134-heyzoyakhan-cctv-grandma-bear-12s.md">
        <img src="assets/gallery/134-heyzoyakhan-cctv-grandma-bear-12s-cover.jpg" alt="134 CCTV 夜路，醉奶奶骑熊 12 秒" width="100%" />
      </a>
      <p>
        <strong>134 · CCTV 夜路，醉奶奶骑熊 12 秒</strong><br />
        <sub>作者 <a href="https://x.com/HeyZoyaKhan">ZOYA ✪ @HeyZoyaKhan</a> · 12s · CCTV伪纪录</sub>
      </p>
      <p>固定夜视机位管住镜头，奶奶把熊当驴骑走，蜂蜜瓶一根线。</p>
      <p><a href="gallery/134-heyzoyakhan-cctv-grandma-bear-12s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/HeyZoyaKhan/status/2136535501859336490">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/135-robazem-kaya-double-dagger-12s.md">
        <img src="assets/gallery/135-robazem-kaya-double-dagger-12s-cover.jpg" alt="135 Kaya 双匕白金斩，合集里的一段 12 秒" width="100%" />
      </a>
      <p>
        <strong>135 · Kaya 双匕白金斩，合集里的一段 12 秒</strong><br />
        <sub>作者 <a href="https://x.com/robazem">Rob ✌︎ @robazem</a> · 12s段/成片53s · sakuga打斗</sub>
      </p>
      <p>设计锁先行，7段招式不断气，白金淡出锁死最后一帧。</p>
      <p><a href="gallery/135-robazem-kaya-double-dagger-12s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/robazem/status/2136553021324788036">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/136-noorulain43-furnace-golem-porcelain-duel-44s.md">
        <img src="assets/gallery/136-noorulain43-furnace-golem-porcelain-duel-44s-cover.jpg" alt="136 熔炉巨像对瓷器自动人偶，沙漠湖面打到轨道 44 秒" width="100%" />
      </a>
      <p>
        <strong>136 · 熔炉巨像对瓷器自动人偶，沙漠湖面打到轨道 44 秒</strong><br />
        <sub>作者 <a href="https://x.com/Noor_ul_ain43">Noor 🌸 @Noor_ul_ain43</a> · 44s · 写实奇幻打斗</sub>
      </p>
      <p>红紫双色锁角色，战场从湖面一路抬到轨道，大招前先静一拍。</p>
      <p><a href="gallery/136-noorulain43-furnace-golem-porcelain-duel-44s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Noor_ul_ain43/status/2136654527092978145">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/137-ailifehack55-volta-bmx-night-30s.md">
        <img src="assets/gallery/137-ailifehack55-volta-bmx-night-30s-cover.jpg" alt="137 架空 BMX 大会 VOLTA 夜赛一本 30 秒" width="100%" />
      </a>
      <p>
        <strong>137 · 架空 BMX 大会「VOLTA」夜赛一本，16 切 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/ai_lifehack55">AIライフハック @ai_lifehack55</a> · 30s · 写实体育转播</sub>
      </p>
      <p>架空品牌名避开真实 logo，首帧先换装锁人，声音按镜写静默与爆发。</p>
      <p><a href="gallery/137-ailifehack55-volta-bmx-night-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ai_lifehack55/status/2136683764432437391">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/138-sakatayasha-snow-portrait-compare-10s.md">
        <img src="assets/gallery/138-sakatayasha-snow-portrait-compare-10s-cover.jpg" alt="138 雪山松树下人像，三模型同题对比 10 秒" width="100%" />
      </a>
      <p>
        <strong>138 · 雪山松树下人像，三模型同题对比 10 秒</strong><br />
        <sub>作者 <a href="https://x.com/sakatayasha">Sakata @sakatayasha</a> · 10s · 写实人像对比</sub>
      </p>
      <p>同一条提示词喂三家，服装执行差异并排可见；手持微晃加轻微失焦去 AI 味。</p>
      <p><a href="gallery/138-sakatayasha-snow-portrait-compare-10s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/sakatayasha/status/2136706909147115767">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/139-aaliyava-last-ember-anime-duel-30s.md">
        <img src="assets/gallery/139-aaliyava-last-ember-anime-duel-30s-cover.jpg" alt="139 THE LAST EMBER，紫金双色动漫对决 30 秒" width="100%" />
      </a>
      <p>
        <strong>139 · THE LAST EMBER，紫金双色动漫对决 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/aaliya_va">Aaliya @aaliya_va</a> · 30s · 动漫对决</sub>
      </p>
      <p>紫金双色锁阵营，七段动作无时间码推进；片名写进提示词，模型自带标题卡。</p>
      <p><a href="gallery/139-aaliyava-last-ember-anime-duel-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/aaliya_va/status/2136773152667558312">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/140-ozuozuai99-hungry-japan-run-45s.md">
        <img src="assets/gallery/140-ozuozuai99-hungry-japan-run-45s-cover.jpg" alt="140 腹ぺこ日本縦断，边跑边吃八种食物 45 秒" width="100%" />
      </a>
      <p>
        <strong>140 · 腹ぺこ日本縦断，边跑边吃八种食物 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/ozuozuai99">オズ @ozuozuai99</a> · 45s · 美食动画</sub>
      </p>
      <p>前景遮挡换场不切镜，一卡一种食物咬一口小一截，184 BPM 音效卡点。</p>
      <p><a href="gallery/140-ozuozuai99-hungry-japan-run-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ozuozuai99/status/2136831277223530562">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/141-yeshanghui-archimedes-vs-hokusai-30s.md">
        <img src="assets/gallery/141-yeshanghui-archimedes-vs-hokusai-30s-cover.jpg" alt="141 阿基米德 vs 葛饰北斋，几何与浪涛的对决 30 秒" width="100%" />
      </a>
      <p>
        <strong>141 · 阿基米德 vs 葛饰北斋，几何与浪涛的对决 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/yeshanghui">HaiMo 星然 @yeshanghui</a> · 30s · 历史人物对决</sub>
      </p>
      <p>墨滴、木板、刻痕接力转场，杠杆撬翻整片大海，最后卷成圆环套住富士山。</p>
      <p><a href="gallery/141-yeshanghui-archimedes-vs-hokusai-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/yeshanghui/status/2136815311966159354">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/142-pabloprompt-ssj4-grandpa-rescue-45s.md">
        <img src="assets/gallery/142-pabloprompt-ssj4-grandpa-rescue-45s-cover.jpg" alt="142 超四悟空救爷爷，4×4 分镜图一镜演完 45 秒" width="100%" />
      </a>
      <p>
        <strong>142 · 超四悟空救爷爷，4×4 分镜图一镜演完 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/pabloprompt">Pablo Prompt @pabloprompt</a> · 45s · 分镜板动画</sub>
      </p>
      <p>16 格分镜板当起始图，网格 0 秒消失，7 段时间码演完救赎反转（龙珠 IP 参考）。</p>
      <p><a href="gallery/142-pabloprompt-ssj4-grandpa-rescue-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/pabloprompt/status/2136826287255691384">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/143-noorulain43-headphones-titan-45s.md">
        <img src="assets/gallery/143-noorulain43-headphones-titan-45s-cover.jpg" alt="143 别碰她耳机，红青双色锁定的科幻一打百 45 秒" width="100%" />
      </a>
      <p>
        <strong>143 · 别碰她耳机，红青双色锁定的科幻一打百 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Noor_ul_ain43">Noor @Noor_ul_ain43</a> · 45s · 写实科幻</sub>
      </p>
      <p>耳机是音乐开关也是情绪开关，碎裂即静默，结尾士兵递上自己的耳机闭环。</p>
      <p><a href="gallery/143-noorulain43-headphones-titan-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Noor_ul_ain43/status/2137010109402546505">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/144-viperstudios4-elf-vs-orc-45s.md">
        <img src="assets/gallery/144-viperstudios4-elf-vs-orc-45s-cover.jpg" alt="144 精灵剑对兽人锤，编号设定表油画 3D 对决 45 秒" width="100%" />
      </a>
      <p>
        <strong>144 · 精灵剑对兽人锤，编号设定表油画 3D 对决 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/viperstudios4">Viper Studios @viperstudios4</a> · 45s · 油画3D奇幻</sub>
      </p>
      <p>5 格设定表逐格指派功能，武器特效按人分工且只活在挥砍瞬间，慢动作给配额。</p>
      <p><a href="gallery/144-viperstudios4-elf-vs-orc-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/viperstudios4/status/2137013117062115726">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/145-metricsmule-desert-race-30s.md">
        <img src="assets/gallery/145-metricsmule-desert-race-30s-cover.jpg" alt="145 拉力摩托对沙地帆船，9 镜硬切沙漠竞速 30 秒" width="100%" />
      </a>
      <p>
        <strong>145 · 拉力摩托对沙地帆船，9 镜硬切沙漠竞速 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/MetricsMule">MetricsMule @MetricsMule</a> · 30s · 写实竞速</sub>
      </p>
      <p>先锁 9 镜 8 次硬切，沙子物理单列一段，慢动作只许一镜。</p>
      <p><a href="gallery/145-metricsmule-desert-race-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/MetricsMule/status/2137019125348057556">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/146-ailifehack55-cupnoodle-3min-30s.md">
        <img src="assets/gallery/146-ailifehack55-cupnoodle-3min-30s-cover.jpg" alt="146 满员球场等泡面，16镜START/MAIN/END无聊大赛 30 秒" width="100%" />
      </a>
      <p>
        <strong>146 · 满员球场等泡面，16 镜 START/MAIN/END 无聊大赛 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/ai_lifehack55">AIライフハック @ai_lifehack55</a> · 30s · 写实喜剧</sub>
      </p>
      <p>每镜钉死起始与结束画面，主体极慢、观众正常速，史诗规格拍等泡面。</p>
      <p><a href="gallery/146-ailifehack55-cupnoodle-3min-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ai_lifehack55/status/2137017853329219763">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/147-diplomeme-rainy-morning-vlog-45s.md">
        <img src="assets/gallery/147-diplomeme-rainy-morning-vlog-45s-cover.jpg" alt="147 雨晨换装 vlog，84度自拍与47度定机位 45 秒" width="100%" />
      </a>
      <p>
        <strong>147 · 雨晨换装 vlog，84°自拍与 47°定机位 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Diplomeme">ᴍᴜʀᴘʜʏ @Diplomeme</a> · 45s · 动漫vlog</sub>
      </p>
      <p>设定图逐块分工，换装单品逐件亮相，同机位只许人走近走远。</p>
      <p><a href="gallery/147-diplomeme-rainy-morning-vlog-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Diplomeme/status/2137047276967379350">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/148-7achina-graffiti-skateboard-20s.md">
        <img src="assets/gallery/148-7achina-graffiti-skateboard-20s-cover.jpg" alt="148 滑板闯进涂鸦世界，实拍与手绘同框 20 秒" width="100%" />
      </a>
      <p>
        <strong>148 · 滑板闯进涂鸦世界，实拍与手绘同框 20 秒</strong><br />
        <sub>作者 <a href="https://x.com/7achina">Black Lightning @7achina</a> · 20s · 混合媒介</sub>
      </p>
      <p>人是实拍、世界是手绘，穿墙换媒介，涂鸦反派靠材质打架。</p>
      <p><a href="gallery/148-7achina-graffiti-skateboard-20s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/7achina/status/2137051821000806415">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/149-aiwitholiviaa-rainy-rooftop-katana-45s.md">
        <img src="assets/gallery/149-aiwitholiviaa-rainy-rooftop-katana-45s-cover.jpg" alt="149 雨夜天台刀战，设定图锚定与15镜角度合同 45 秒" width="100%" />
      </a>
      <p>
        <strong>149 · 雨夜天台刀战，设定图锚定与 15 镜角度合同 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Aiwitholiviaa">Olivia Hayes @Aiwitholiviaa</a> · 45s · 动漫打斗</sub>
      </p>
      <p>服装逐件锚定设定图，对手无脸省一致性，无音乐只用雨夜现场声。</p>
      <p><a href="gallery/149-aiwitholiviaa-rainy-rooftop-katana-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Aiwitholiviaa/status/2137056108422512968">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/150-noorulain43-did-you-eat-phone-war-45s.md">
        <img src="assets/gallery/150-noorulain43-did-you-eat-phone-war-45s-cover.jpg" alt="150 手机震个不停，他跟它开战，最后发现是妈妈来电 45 秒" width="100%" />
      </a>
      <p>
        <strong>150 · 手机震个不停，他跟它开战，最后发现是妈妈来电 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Noor_ul_ain43">Noor 🌸 @Noor_ul_ain43</a> · 45s · 手绘动画</sub>
      </p>
      <p>三幕闹剧转温情，手机拟人化有开关，音乐 36 秒才进场。</p>
      <p><a href="gallery/150-noorulain43-did-you-eat-phone-war-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Noor_ul_ain43/status/2137091523183309203">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/151-primee32-wedding-dress-button-20s.md">
        <img src="assets/gallery/151-primee32-wedding-dress-button-20s-cover.jpg" alt="151 婚纱拉链崩开、丈夫旧西装纽扣崩飞打脸 20 秒" width="100%" />
      </a>
      <p>
        <strong>151 · 婚纱拉链崩开、丈夫旧西装纽扣崩飞打脸 20 秒</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 20s · 真人浪漫喜剧</sub>
      </p>
      <p>全片只许一个夸张点，道具状态锁加 HARD MOMENTS 逐条防翻车。</p>
      <p><a href="gallery/151-primee32-wedding-dress-button-20s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2137147886970323244">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/152-chigua8888ai-blackwhite-ballroom-floating-36s.md">
        <img src="assets/gallery/152-chigua8888ai-blackwhite-ballroom-floating-36s-cover.jpg" alt="152 黑白舞厅一半人贴地扭、一半人悬空飘 36 秒" width="100%" />
      </a>
      <p>
        <strong>152 · 黑白舞厅一半人贴地扭、一半人悬空飘 36 秒</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 36s · 黑白怪诞舞厅</sub>
      </p>
      <p>一段式短提示词，贴地组当高度参照，悬空组才成立。</p>
      <p><a href="gallery/152-chigua8888ai-blackwhite-ballroom-floating-36s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137185382307696920">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/153-chadilahbatai-lantern-cut-compare-30s.md">
        <img src="assets/gallery/153-chadilahbatai-lantern-cut-compare-30s-cover.jpg" alt="153 雨夜屋顶三灯笼一刀斩，三模型同图同词对比 30 秒" width="100%" />
      </a>
      <p>
        <strong>153 · 雨夜屋顶三灯笼一刀斩，三模型同图同词对比 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/chadilahbatai">Chadi | Building Glorify @chadilahbatai</a> · 30s · 模型对比</sub>
      </p>
      <p>390 字符动作链一次生成无重抽，Kling 格的场景漂移也看得见。</p>
      <p><a href="gallery/153-chadilahbatai-lantern-cut-compare-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chadilahbatai/status/2137201935186878788">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/154-creadei-im-fine-part2-42s.md">
        <img src="assets/gallery/154-creadei-im-fine-part2-42s-cover.jpg" alt="154 「我没事」第二集，注意到她剪了头发世界才停下 42 秒" width="100%" />
      </a>
      <p>
        <strong>154 · 「我没事」第二集：注意到她剪了头发，世界才停下 42 秒</strong><br />
        <sub>作者 <a href="https://x.com/crea_dei">Crea Dei @crea_dei</a> · 42s · 动漫喜剧</sub>
      </p>
      <p>先写世界规则再写 17 镜，6 张参考图逐张分工，静音点钉在台词上。</p>
      <p><a href="gallery/154-creadei-im-fine-part2-42s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/crea_dei/status/2137202838120124700">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/155-chigua8888ai-ruby-lens-waltz-5s.md">
        <img src="assets/gallery/155-chigua8888ai-ruby-lens-waltz-5s-cover.jpg" alt="155 红色镜片里藏一场华尔兹，烟花金光扫过镜框 5 秒" width="100%" />
      </a>
      <p>
        <strong>155 · 红色镜片里藏一场华尔兹，烟花金光扫过镜框 5 秒</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 5s · 镜片倒影</sub>
      </p>
      <p>构图百分比钉死，人物只转头几度，最大动作留给镜片里的舞者。</p>
      <p><a href="gallery/155-chigua8888ai-ruby-lens-waltz-5s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137203213594161272">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/156-abulu8-red-brush-lifeline-45s.md">
        <img src="assets/gallery/156-abulu8-red-brush-lifeline-45s-cover.jpg" alt="156 一道朱砂红笔触跑完一生，45 秒一镜到底" width="100%" />
      </a>
      <p>
        <strong>156 · 一道朱砂红笔触跑完一生，45 秒一镜到底不剪辑</strong><br />
        <sub>作者 <a href="https://x.com/abulu8">Syed Abuthahir ∞ @abulu8</a> · 45s · 一镜到底长卷</sub>
      </p>
      <p>全片只有一道笔触当主角，先接触后变形，前方空白身后留画。</p>
      <p><a href="gallery/156-abulu8-red-brush-lifeline-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/abulu8/status/2137209175927361667">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/157-heyabhishek-bell-steal-duel-30s.md">
        <img src="assets/gallery/157-heyabhishek-bell-steal-duel-30s-cover.jpg" alt="157 雪豹双刀对猩猩巨臂，尾巴悄悄偷走金铃 30 秒" width="100%" />
      </a>
      <p>
        <strong>157 · 雪豹双刀对猩猩巨臂，尾巴悄悄偷走金铃 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/HeyAbhishek">Abhishek @HeyAbhishek</a> · 30s · 动漫对决</sub>
      </p>
      <p>打斗底下埋一个偷铃目标，3 秒一拍，围巾遮住解铃的一瞬。</p>
      <p><a href="gallery/157-heyabhishek-bell-steal-duel-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/HeyAbhishek/status/2137211691540807883">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/158-goodmanprotocol-little-messenger-puppy-45s.md">
        <img src="assets/gallery/158-goodmanprotocol-little-messenger-puppy-45s-cover.jpg" alt="158 红蝴蝶结小狗送金卷轴，五幕奇幻冒险 45 秒" width="100%" />
      </a>
      <p>
        <strong>158 · 红蝴蝶结小狗送金卷轴，五幕走完一集奇幻冒险 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Goodmanprotocol">Saul Goodman @Goodmanprotocol</a> · 45s · 3D 奇幻短片</sub>
      </p>
      <p>五幕等分时间码，金卷轴一个道具推进全片，对白只留结尾一句。</p>
      <p><a href="gallery/158-goodmanprotocol-little-messenger-puppy-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Goodmanprotocol/status/2137226444648693984">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/159-alinreaper05-gas-giant-exploration-45s.md">
        <img src="assets/gallery/159-alinreaper05-gas-giant-exploration-45s-cover.jpg" alt="159 科考飞船潜入气态巨行星金色云海 45 秒" width="100%" />
      </a>
      <p>
        <strong>159 · 一小段提示词潜入气态巨行星，金色云海里巨型生物帆遮天 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Alin_Reaper05">Alin @Alin_Reaper05</a> · 45s · 推测生物学</sub>
      </p>
      <p>632 字符一段话跑满 45 秒，一条下降轨迹加尺度对比出奇观。</p>
      <p><a href="gallery/159-alinreaper05-gas-giant-exploration-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alin_Reaper05/status/2137245125575340080">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/160-chigua8888ai-dancer-courtyard-10s.md">
        <img src="assets/gallery/160-chigua8888ai-dancer-courtyard-10s-cover.jpg" alt="160 黑底舞者转身换装，庭院在脚下长出来 10 秒" width="100%" />
      </a>
      <p>
        <strong>160 · 黑底舞者转身换装，庭院在脚下长出来 10 秒</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 10s · 现代舞独舞</sub>
      </p>
      <p>换装和换景分开写，前 5.5 秒黑底换衣，后半段转身带出庭院。</p>
      <p><a href="gallery/160-chigua8888ai-dancer-courtyard-10s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137255184774676738">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/161-primee32-snowball-wife-15s.md">
        <img src="assets/gallery/161-primee32-snowball-wife-15s-cover.jpg" alt="161 雪球打错了地方，妻子在门口全看见了 15 秒" width="100%" />
      </a>
      <p>
        <strong>161 · 雪球打错了地方，妻子在门口全看见了 15 秒</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 15s · 竖屏喜剧短剧</sub>
      </p>
      <p>五镜硬切无对白，雪痕当状态锁，最后一镜不许切、弧线揭示妻子。</p>
      <p><a href="gallery/161-primee32-snowball-wife-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2137273562511880301">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/162-claudecodedev-elf-girl-mv-15s.md">
        <img src="assets/gallery/162-claudecodedev-elf-girl-mv-15s-cover.jpg" alt="162 一张上半身图，9 机位切出 15 秒精灵少女 MV" width="100%" />
      </a>
      <p>
        <strong>162 · 一张上半身图，9 机位切出 15 秒精灵少女 MV</strong><br />
        <sub>作者 <a href="https://x.com/ClaudeCode_dev">@ClaudeCode_dev</a> · 15s · 竖屏打歌 MV</sub>
      </p>
      <p>未见的下半身逐件写死，四机位编号硬切，表情逐拍换。</p>
      <p><a href="gallery/162-claudecodedev-elf-girl-mv-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ClaudeCode_dev/status/2137342949654700199">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/163-chigua8888ai-orange-diver-loop-45s.md">
        <img src="assets/gallery/163-chigua8888ai-orange-diver-loop-45s-cover.jpg" alt="163 橙衣潜水员坠过七个世界，45 秒回到跳板" width="100%" />
      </a>
      <p>
        <strong>163 · 橙衣潜水员坠过七个世界，45 秒回到跳板</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 45s · 一镜下坠循环</sub>
      </p>
      <p>橙色当追踪锚点，上一幕结尾变下一幕开头，头盔倒影接回起点。</p>
      <p><a href="gallery/163-chigua8888ai-orange-diver-loop-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137343762431172803">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/164-alfariz220-gravity-vs-time-reversal-45s.md">
        <img src="assets/gallery/164-alfariz220-gravity-vs-time-reversal-45s-cover.jpg" alt="164 姐姐三次倒流一秒，弟弟的小指还在求救 45 秒" width="100%" />
      </a>
      <p>
        <strong>164 · 姐姐三次倒流一秒，弟弟的小指还在求救 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/alfariz220">Elfariz @alfariz220</a> · 45s · 真人写实动作</sub>
      </p>
      <p>纯文字生成，三枚水晶计数锁，重力规则与小指锚点撑满 45 秒。</p>
      <p><a href="gallery/164-alfariz220-gravity-vs-time-reversal-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/alfariz220/status/2137352495689281896">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/165-noorulain43-last-scale-pangolin-40s.md">
        <img src="assets/gallery/165-noorulain43-last-scale-pangolin-40s-cover.jpg" alt="165 小穿山甲额头那片裂鳞亮了，40 秒打退三个盗猎者" width="100%" />
      </a>
      <p>
        <strong>165 · 小穿山甲额头那片裂鳞亮了，40 秒打退三个盗猎者</strong><br />
        <sub>作者 <a href="https://x.com/Noor_ul_ain43">Noor 🌸 @Noor_ul_ain43</a> · 40s · 2D 动漫动作</sub>
      </p>
      <p>裂鳞当双形态锚点，琥珀金是唯一力量色，音效逐秒对时间码。</p>
      <p><a href="gallery/165-noorulain43-last-scale-pangolin-40s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Noor_ul_ain43/status/2137377848067543534">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/166-aiwitholiviaa-underground-robot-fight-45s.md">
        <img src="assets/gallery/166-aiwitholiviaa-underground-robot-fight-45s-cover.jpg" alt="166 地下车站单挑三米机器人，步枪被打掉就换发射器 45 秒" width="100%" />
      </a>
      <p>
        <strong>166 · 地下车站单挑三米机器人，步枪被打掉就换发射器 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Aiwitholiviaa">Olivia Hayes @Aiwitholiviaa</a> · 45s · 真人写实科幻打斗</sub>
      </p>
      <p>武器状态机写进 CONTINUITY，红色只留三处，15 镜逐镜标焦段角度。</p>
      <p><a href="gallery/166-aiwitholiviaa-underground-robot-fight-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Aiwitholiviaa/status/2137427893630435527">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/167-barneteth-koi-six-worlds-45s.md">
        <img src="assets/gallery/167-barneteth-koi-six-worlds-45s-cover.jpg" alt="167 一双筷子追小鲤鱼穿过六个材料世界，最后装回一幅画 45 秒" width="100%" />
      </a>
      <p>
        <strong>167 · 一双筷子追小鲤鱼穿过六个材料世界，最后装回一幅画 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/barnet_eth">Barnet @barnet_eth</a> · 45s · 非遗材料动画喜剧</sub>
      </p>
      <p>换材料不换骨架，朱砂点当转场锚点，纯文生视频首尾闭环。</p>
      <p><a href="gallery/167-barneteth-koi-six-worlds-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/barnet_eth/status/2137473548570734838">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/168-chigua8888ai-minotaur-comic-gutter-40s.md">
        <img src="assets/gallery/168-chigua8888ai-minotaur-comic-gutter-40s-cover.jpg" alt="168 牛头人一头撞破漫画边框，格子间的留白成了战场 40 秒" width="100%" />
      </a>
      <p>
        <strong>168 · 牛头人一头撞破漫画边框，格子间的留白成了战场 40 秒</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 40s · 黑白墨绘漫画打斗</sub>
      </p>
      <p>设定图当首帧先声明不是正片，留白当街道，18 镜连续性剪辑。</p>
      <p><a href="gallery/168-chigua8888ai-minotaur-comic-gutter-40s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137476378111168762">原帖视频 ↗</a></p>
    </td>
        <td width="50%" align="left" valign="top">
      <a href="gallery/169-itxsarmadd-puppy-guardians-ink-demon-35s.md">
        <img src="assets/gallery/169-itxsarmadd-puppy-guardians-ink-demon-35s-cover.jpg" alt="169 两只小狗变肌肉守护者，半夜打退画里爬出的墨妖 35 秒" width="100%" />
      </a>
      <p>
        <strong>169 · 两只小狗变肌肉守护者，半夜打退画里爬出的墨妖 35 秒</strong><br />
        <sub>作者 <a href="https://x.com/itxsarmadd">Sarmad Tahir @itxsarmadd</a> · 35s · 手绘日漫守护者打斗</sub>
      </p>
      <p>变身只变身体不换脸，别吵醒主人当转折，面具裂纹累积到碎。</p>
      <p><a href="gallery/169-itxsarmadd-puppy-guardians-ink-demon-35s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/itxsarmadd/status/2137497245406937340">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/170-lvalics-rubber-man-harbour-15s.md">
        <img src="assets/gallery/170-lvalics-rubber-man-harbour-15s-cover.jpg" alt="170 真人橡皮人港口变形 15 秒" width="100%" />
      </a>
      <p>
        <strong>170 · 真人橡皮人：港口老头脖子伸成潜望镜 15 秒</strong><br />
        <sub>作者 <a href="https://x.com/lvalics">Valics Lehel @lvalics</a> · 15s · 真人卡通变形</sub>
      </p>
      <p>变形规则块定节拍，皮肤保持写实，只许身体破规矩。</p>
      <p><a href="gallery/170-lvalics-rubber-man-harbour-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/lvalics/status/2137513164879040993">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/171-mayz1169-sea-dragon-oar-41s.md">
        <img src="assets/gallery/171-mayz1169-sea-dragon-oar-41s-cover.jpg" alt="171 木桨少女单挑珊瑚海龙 41 秒" width="100%" />
      </a>
      <p>
        <strong>171 · 木桨少女夕阳盐滩单挑珊瑚海龙 41 秒</strong><br />
        <sub>作者 <a href="https://x.com/Mayz1169">Kiki @Mayz1169</a> · 41s · 手绘日漫巨龙战</sub>
      </p>
      <p>先输三段再反击，青色裂纹代血，剪影帧打高潮。</p>
      <p><a href="gallery/171-mayz1169-sea-dragon-oar-41s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Mayz1169/status/2137520122726318556">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/172-primee32-salt-shaker-blame-28s.md">
        <img src="assets/gallery/172-primee32-salt-shaker-blame-28s-cover.jpg" alt="172 妻子撒盐嫁祸丈夫 28 秒" width="100%" />
      </a>
      <p>
        <strong>172 · 妻子先把盐全倒了，再嫁祸丈夫 28 秒</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 28s · 真人夫妻喜剧</sub>
      </p>
      <p>同一盐罐盖翻车两遍，观众先知情，台词只留 6 句。</p>
      <p><a href="gallery/172-primee32-salt-shaker-blame-28s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2137528995704955120">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/173-berryxia-umbrella-moved-45s.md">
        <img src="assets/gallery/173-berryxia-umbrella-moved-45s-cover.jpg" alt="173 伞往这边挪了 45 秒" width="100%" />
      </a>
      <p>
        <strong>173 · 《伞往这边挪了》流浪幼犬雨夜三挪 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/berryxia">Berryxia.AI @berryxia</a> · 45s · 手绘无对白</sub>
      </p>
      <p>伞挪开、伞挪过来、老狗挪半个身位，一个动作讲完。</p>
      <p><a href="gallery/173-berryxia-umbrella-moved-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/berryxia/status/2137530512835322312">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/174-sdof5257-ranch-goose-76s.md">
        <img src="assets/gallery/174-sdof5257-ranch-goose-76s-cover.jpg" alt="174 农场狼抓羊鹅收尾 76 秒" width="100%" />
      </a>
      <p>
        <strong>174 · 狼抓羊，平底锅扫帚齐上，最后鹅说了算 76 秒</strong><br />
        <sub>作者 <a href="https://x.com/sdof5257">Hesdof @sdof5257</a> · 76s · 3D 农场喜剧</sub>
      </p>
      <p>逐镜字段表写提示词，公开的 5 镜覆盖开场 25 秒。</p>
      <p><a href="gallery/174-sdof5257-ranch-goose-76s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/sdof5257/status/2137533227371991288">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/175-alinreaper05-alien-megacity-shadow-45s.md">
        <img src="assets/gallery/175-alinreaper05-alien-megacity-shadow-45s-cover.jpg" alt="175 外星舰队矩阵压城 45 秒" width="100%" />
      </a>
      <p>
        <strong>175 · 晨光未来城被阴影扫过，外星舰队矩阵压城 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Alin_Reaper05">Alin @Alin_Reaper05</a> · 45s · 科幻第一接触</sub>
      </p>
      <p>700 字符六句话：行人停步、阴影扫街、千台机器同步下降、巨构吞城。</p>
      <p><a href="gallery/175-alinreaper05-alien-megacity-shadow-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Alin_Reaper05/status/2137541427986911260">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/176-johnmy07-neon-rooftop-duel-40s.md">
        <img src="assets/gallery/176-johnmy07-neon-rooftop-duel-40s-cover.jpg" alt="176 红月雨夜霓虹天台紫剑对双刃 40 秒" width="100%" />
      </a>
      <p>
        <strong>176 · 红月雨夜霓虹天台，紫剑对双刃 40 秒</strong><br />
        <sub>作者 <a href="https://x.com/john_my07">Johnn @john_my07</a> · 40s · 2D 动漫对决</sub>
      </p>
      <p>双色对位分人，五段粗时间码，结尾一条 FINAL LOCK 锁死跑偏项。</p>
      <p><a href="gallery/176-johnmy07-neon-rooftop-duel-40s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/john_my07/status/2137556176825180309">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/177-goodmanprotocol-last-game-sunset-45s.md">
        <img src="assets/gallery/177-goodmanprotocol-last-game-sunset-45s-cover.jpg" alt="177 雨后球场落日前最后一局 45 秒" width="100%" />
      </a>
      <p>
        <strong>177 · 雨后球场，落日前最后一局 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Goodmanprotocol">Saul Goodman @Goodmanprotocol</a> · 45s · 吉卜力风 3D 短片</sub>
      </p>
      <p>五幕只讲一个邀请，雨后湿地面反射金色夕阳串起全片。</p>
      <p><a href="gallery/177-goodmanprotocol-last-game-sunset-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Goodmanprotocol/status/2137592709665927646">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/178-kaizenbuild-kiiro-vs-giant-33s.md">
        <img src="assets/gallery/178-kaizenbuild-kiiro-vs-giant-33s-cover.jpg" alt="178 小个子 KIIRO 对巨人 33 秒" width="100%" />
      </a>
      <p>
        <strong>178 · 小个子 KIIRO 全力打不展开双臂的巨人 33 秒</strong><br />
        <sub>作者 <a href="https://x.com/kaizenbuild">Kaizen @kaizenbuild</a> · 33s · 9:16 竖屏打斗</sub>
      </p>
      <p>额头 X 标记当左右罗盘防镜像，每一击跨镜同侧同肢体。</p>
      <p><a href="gallery/178-kaizenbuild-kiiro-vs-giant-33s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/kaizenbuild/status/2137534916518723723">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/179-chigua8888ai-ramen-brawl-30s.md">
        <img src="assets/gallery/179-chigua8888ai-ramen-brawl-30s-cover.jpg" alt="179 拉面店混战一碗面不洒 30 秒" width="100%" />
      </a>
      <p>
        <strong>179 · 拉面店混战里，一碗面不洒 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 30s · 真人动作喜剧</sub>
      </p>
      <p>左手托盘写死不变，厨房到圆窗五站一镜到底。</p>
      <p><a href="gallery/179-chigua8888ai-ramen-brawl-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137622511143784770">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/180-primee32-leopard-dress-30s.md">
        <img src="assets/gallery/180-primee32-leopard-dress-30s-cover.jpg" alt="180 妻子要新裙子丈夫打豹子 30 秒" width="100%" />
      </a>
      <p>
        <strong>180 · 妻子要新裙子，丈夫去打豹子 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 30s · 史前真人喜剧</sub>
      </p>
      <p>甩镜串三场景，笑容 15.3 秒消失，打斗用黑屏省掉。</p>
      <p><a href="gallery/180-primee32-leopard-dress-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2137639450851103001">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/181-youralphamom-upside-down-umbrella-15s.md">
        <img src="assets/gallery/181-youralphamom-upside-down-umbrella-15s-cover.jpg" alt="181 倒伞接雨沙漠喝水 15 秒" width="100%" />
      </a>
      <p>
        <strong>181 · 倒伞接雨，沙漠里喝给他看 15 秒</strong><br />
        <sub>作者 <a href="https://x.com/YourAlphaMom">Alpha Mom @YourAlphaMom</a> · 15s · 真人视觉喜剧</sub>
      </p>
      <p>软管第一帧就在场，闪切沙漠只换环境不换人。</p>
      <p><a href="gallery/181-youralphamom-upside-down-umbrella-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/YourAlphaMom/status/2137654577574920559">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/182-ozuozuai99-summit-bento-45s.md">
        <img src="assets/gallery/182-ozuozuai99-summit-bento-45s-cover.jpg" alt="182 山顶便当樱桃朝日 45 秒" width="100%" />
      </a>
      <p>
        <strong>182 · 夜明けの山頂弁当，樱桃对着朝日吃 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/ozuozuai99">オズ @ozuozuai99</a> · 45s · 手绘美食动画</sub>
      </p>
      <p>声音先行，进食流程一条规则管住五样食物。</p>
      <p><a href="gallery/182-ozuozuai99-summit-bento-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ozuozuai99/status/2137656546909978942">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/183-janmexico-thunder-girl-94s.md">
        <img src="assets/gallery/183-janmexico-thunder-girl-94s-cover.jpg" alt="183 雷电女孩骑神兽冲风暴 94 秒" width="100%" />
      </a>
      <p>
        <strong>183 · LA NIÑA DEL TRUENO，骑彩绘神兽冲进风暴 94 秒</strong><br />
        <sub>作者 <a href="https://x.com/janmexico">Jan @janmexico</a> · 94s · 手绘动画短片</sub>
      </p>
      <p>四格参考表当首帧剪掉开场，11 镜 30 秒风暴大战段提示词。</p>
      <p><a href="gallery/183-janmexico-thunder-girl-94s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/janmexico/status/2137662449310425486">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/184-chigua8888ai-mist-giant-bridge-20s.md">
        <img src="assets/gallery/184-chigua8888ai-mist-giant-bridge-20s-cover.jpg" alt="184 桥头灯灭雾巨人睁眼 20 秒" width="100%" />
      </a>
      <p>
        <strong>184 · 桥头的灯一灭，雾里睁开一双眼睛 20 秒</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 20s · 手绘动画短片</sub>
      </p>
      <p>5 图参考关联，石桥当尺子量雾巨人的体量。</p>
      <p><a href="gallery/184-chigua8888ai-mist-giant-bridge-20s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137692459010543834">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/185-sdof5257-wolf-king-mushroom-wig-48s.md">
        <img src="assets/gallery/185-sdof5257-wolf-king-mushroom-wig-48s-cover.jpg" alt="185 妹妹拔掉狼王蘑菇假发 48 秒" width="100%" />
      </a>
      <p>
        <strong>185 · 妹妹拔掉狼王的蘑菇假发，敲着光头问这蛋怎么还是热的 48 秒</strong><br />
        <sub>作者 <a href="https://x.com/sdof5257">Hesdof @sdof5257</a> · 48s · 森林喜剧动画</sub>
      </p>
      <p>5 镜九字段结构化，0.4 秒静默拍，肿眼左右互换当笑点。</p>
      <p><a href="gallery/185-sdof5257-wolf-king-mushroom-wig-48s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/sdof5257/status/2137730310611816458">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/186-vastxie-watercolor-paint-build-20s.md">
        <img src="assets/gallery/186-vastxie-watercolor-paint-build-20s-cover.jpg" alt="186 水彩颜料从靴子往上画人 20 秒" width="100%" />
      </a>
      <p>
        <strong>186 · 水彩颜料从靴子往上把人画出来，Kling 对 MAGI-2.5 同词对比 20 秒</strong><br />
        <sub>作者 <a href="https://x.com/vastxie">弎水 @vastxie</a> · 20s · 水彩成形动画</sub>
      </p>
      <p>颜料即建造材料，单图身份锁，材质分笔法自下而上生长。</p>
      <p><a href="gallery/186-vastxie-watercolor-paint-build-20s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/vastxie/status/2137730660798550290">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/187-imastudio-ai-ink-wukong-army-35s.md">
        <img src="assets/gallery/187-imastudio-ai-ink-wukong-army-35s-cover.jpg" alt="187 水墨悟空一人打一军 35 秒" width="100%" />
      </a>
      <p>
        <strong>187 · 水墨悟空一人打一军，镜头被动作拽着跑 35 秒</strong><br />
        <sub>作者 <a href="https://x.com/ImaStudio_ai">Ima Studio @ImaStudio_ai</a> · 35s · 水墨格斗动画</sub>
      </p>
      <p>运镜规则先于分镜，水墨当速度线与遮挡转场。</p>
      <p><a href="gallery/187-imastudio-ai-ink-wukong-army-35s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/ImaStudio_ai/status/2137736079667257702">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/188-noor-ul-ain43-opera-chalk-duel-45s.md">
        <img src="assets/gallery/188-noor-ul-ain43-opera-chalk-duel-45s-cover.jpg" alt="188 指挥家对粉笔画家 45 秒" width="100%" />
      </a>
      <p>
        <strong>188 · 指挥家对粉笔画家，歌剧院舞台斗法 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/Noor_ul_ain43">Noor @Noor_ul_ain43</a> · 45s · 手绘舞台动画</sub>
      </p>
      <p>红乐谱对白粉笔，回合制斗法，画门离场收尾。</p>
      <p><a href="gallery/188-noor-ul-ain43-opera-chalk-duel-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Noor_ul_ain43/status/2137738306880446605">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/189-chigua8888ai-kronos-ember-hole-30s.md">
        <img src="assets/gallery/189-chigua8888ai-kronos-ember-hole-30s-cover.jpg" alt="189 巨人腹部圆洞框住日出 30 秒" width="100%" />
      </a>
      <p>
        <strong>189 · 巨人腹部的圆洞，到了日出刚好框住她 30 秒</strong><br />
        <sub>作者 <a href="https://x.com/chigua8888ai">阿肥AIGC @chigua8888ai</a> · 30s · 手绘神话短片</sub>
      </p>
      <p>先写结尾，第 8 镜留洞，第 13 镜日光穿过去。</p>
      <p><a href="gallery/189-chigua8888ai-kronos-ember-hole-30s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/chigua8888ai/status/2137746188556509483">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/190-fishtofu3-storm-train-duel-24s.md">
        <img src="assets/gallery/190-fishtofu3-storm-train-duel-24s-cover.jpg" alt="190 暴雨列车双剑对决 24 秒" width="100%" />
      </a>
      <p>
        <strong>190 · 暴雨蒸汽列车上，橙焰弯刀对青雷长剑 24 秒</strong><br />
        <sub>作者 <a href="https://x.com/fishtofu3">赛博FishTofu @fishtofu3</a> · 24s · 二维手绘动作动画</sub>
      </p>
      <p>逐秒分镜每秒硬切，双色武器锁人，断链收尾。</p>
      <p><a href="gallery/190-fishtofu3-storm-train-duel-24s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/fishtofu3/status/2137750983732269179">原帖视频 ↗</a></p>
    </td>
    <td width="50%" align="left" valign="top">
      <a href="gallery/191-janmexico-night-workshop-clay-90s.md">
        <img src="assets/gallery/191-janmexico-night-workshop-clay-90s-cover.jpg" alt="191 夜里的工作坊黏土短片 90 秒" width="100%" />
      </a>
      <p>
        <strong>191 · 夜里的工作坊，三个破玩具去垃圾车救娃娃 90 秒</strong><br />
        <sub>作者 <a href="https://x.com/janmexico">Jan @janmexico</a> · 90s · 黏土定格短片</sub>
      </p>
      <p>四格设定表首帧，玩具高度机位，一条红线串完救援段。</p>
      <p><a href="gallery/191-janmexico-night-workshop-clay-90s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/janmexico/status/2137753022897770935">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/192-glitterpixely-2d-girl-carnival-fox-45s.md">
        <img src="assets/gallery/192-glitterpixely-2d-girl-carnival-fox-45s-cover.jpg" alt="192 2D 女孩游乐场套圈 45 秒" width="100%" />
      </a>
      <p>
        <strong>192 · 2D 女孩进真实游乐场，套圈赢下毛绒狐狸 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/GlitterPixely">Glitter Gal @GlitterPixely</a> · 45s · 2.5D 双介质分离</sub>
      </p>
      <p>只有女孩是平面手绘，其余全是 35mm 实拍，靠阳光、风和接触面连起来。</p>
      <p><a href="gallery/192-glitterpixely-2d-girl-carnival-fox-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/GlitterPixely/status/2137915970224025950">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/193-primee32-grandma-patches-jeans-15s.md">
        <img src="assets/gallery/193-primee32-grandma-patches-jeans-15s-cover.jpg" alt="193 奶奶补破洞牛仔裤 15 秒" width="100%" />
      </a>
      <p>
        <strong>193 · 奶奶连夜把破洞牛仔裤全补上花布 15 秒</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 15s · 代际误会喜剧</sub>
      </p>
      <p>破洞是时尚，奶奶看成穷：六个洞加领口，全缝上同一块小花布。</p>
      <p><a href="gallery/193-primee32-grandma-patches-jeans-15s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2138354685530534133">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/194-primee32-trash-bag-head-trick-13s.md">
        <img src="assets/gallery/194-primee32-trash-bag-head-trick-13s-cover.jpg" alt="194 垃圾袋套头技巧 13 秒" width="100%" />
      </a>
      <p>
        <strong>194 · 丈夫套不进垃圾袋，妻子把袋套他头上再扣垃圾桶 13 秒</strong><br />
        <sub>作者 <a href="https://x.com/Primee32">Primee32 @Primee32</a> · 13s · 夫妻生活喜剧</sub>
      </p>
      <p>一镜到底的生活真招：袋套头、桶扣上、翻边取下，垃圾袋就套好了。</p>
      <p><a href="gallery/194-primee32-trash-bag-head-trick-13s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/Primee32/status/2138647750925303856">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/195-doctorwasif-time-gravity-collide-45s.md">
        <img src="assets/gallery/195-doctorwasif-time-gravity-collide-45s-cover.jpg" alt="195 时间与重力相撞 45 秒" width="100%" />
      </a>
      <p>
        <strong>195 · 时间与重力相撞：引力少女对时间剑士 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/doctorwasif">WasifAI @doctorwasif</a> · 45s · 双能力动漫对决</sub>
      </p>
      <p>1,173 字符短词撑满 45 秒：靛蓝重力对金色时间，废城黄昏打到对峙定格。</p>
      <p><a href="gallery/195-doctorwasif-time-gravity-collide-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/doctorwasif/status/2138875862972067876">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/196-aiwithsynthia-chicken-soup-cart-newyear-45s.md">
        <img src="assets/gallery/196-aiwithsynthia-chicken-soup-cart-newyear-45s-cover.jpg" alt="196 一碗鸡汤点亮跨年夜 45 秒" width="100%" />
      </a>
      <p>
        <strong>196 · 一碗鸡汤点亮跨年夜：Hana 的雪夜汤车 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/AIwithSynthia">Synthia @AIwithSynthia</a> · 45s · 3D 动画跨年短片</sub>
      </p>
      <p>1,306 字符八段拍点：递给雪精灵一碗热汤，整条雪夜灯笼街被金光点亮。</p>
      <p><a href="gallery/196-aiwithsynthia-chicken-soup-cart-newyear-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/AIwithSynthia/status/2138876130866377085">原帖视频 ↗</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="left" valign="top">
      <a href="gallery/197-aiwithsynthia-snow-town-couple-date-45s.md">
        <img src="assets/gallery/197-aiwithsynthia-snow-town-couple-date-45s-cover.jpg" alt="197 雪镇情侣冬日约会 45 秒" width="100%" />
      </a>
      <p>
        <strong>197 · 雪镇情侣冬日约会：红玫瑰、热可可与山顶烟花 45 秒</strong><br />
        <sub>作者 <a href="https://x.com/AIwithSynthia">Synthia @AIwithSynthia</a> · 45s · 3D 动画浪漫短片</sub>
      </p>
      <p>803 字符五段拍点：雪覆日本小镇里送玫瑰、喝热可可、打雪仗，山顶相拥看烟花。</p>
      <p><a href="gallery/197-aiwithsynthia-snow-town-couple-date-45s.md">查看拆解与提示词 ↗</a> &nbsp;·&nbsp; <a href="https://x.com/AIwithSynthia/status/2139244960402767901">原帖视频 ↗</a></p>
    </td>
  </tr>
</table>




---

## 为什么做这个 Skill

Kling 4.5 Preview 把单次视频生成推到了 **45 秒连续直出**、**约 16,000 tokens 提示词容量**与**原生音画同步**，但目前 Preview 阶段很多入口仅开放**文生视频**与**首尾帧（单首帧）**。拿旧版本堆画质大词、堆否定词、或者 45 秒里硬塞 20 个 1 秒碎镜的写法去跑，极易出现画面漂移、吞帧、音画错位和反向触发 3D 塑料感的问题。

本技能结合 Kling 4.5 Preview 官方发布规范、平台接入文档与一线创作者实测方法论，沉淀出一套完整的提示词架构、去否定词正向转译词表、单首帧防漂移铁律与 480p Draft 到 1080p 的低成本生产工作流。

---

## 核心能力速览

| 维度 | Kling 4.5 Preview 能力边界 | 本 Skill 对应策略 |
| :--- | :--- | :--- |
| **时长与分镜** | 单次连续生成 `3–45` 秒 | 按镜头类型动态配时：建立/大远景过渡镜 `1.0–1.8s` 防静帧，核心动作 `2.0–3.5s`；45 秒高燃动画支持 `16–20` 镜快切 |
| **输入形态** | 文生视频、单首帧、单尾帧、首尾帧桥接 | 针对单首帧拍多角色场景，启用「新角色 3 锚点 + 固定空间坐标系」策略 |
| **提示词结构** | 支持约 16,000 tokens 超长剧本 | 固化官方兼容 4 段式：`首帧绑定 → 全局设定与空间约束 → 时间轴分镜 → 全局声音与开关` |
| **否定词处理** | 正文否定词易反向激活不需要的元素 | 正文零否定词全转正向视觉描写，仅文末保留无字幕/无对白/无水印等全局开关 |
| **原生音频** | 同步生成环境音、音效、BGM 与口型台词 | 关键音效、音乐骤停与台词直接内嵌到对应秒数分镜，拒绝文末分离引用 |
| **成本控制** | 支持 480p Draft 草稿模式与 `draftId` 升频 | 标配先跑 480p 验节奏、轴线与卡点，锁定后再渲染 1080p 成片 |

---

## 端到端创作工作流

为了避免拿 45 秒 1080p 盲抽浪费算力，同时防止首帧与提示词左右手打架或大远景冻成静帧，本技能固化了 4 步闭环生产流程：先对照首帧实图核对左右手持物、肤色、人群密度与第 0 秒构图，再套用 4 段式高信噪比结构出词，接着用 480p Draft 草稿模式低成本验证节奏与卡点（有静帧或糊脸即局部修词重跑），最后回传满意的 `draftId` 一键升频渲染 1080p 成片。

<p align="center">
  <img src="assets/diagrams/workflow-draft-to-1080p.svg" alt="Kling 4.5 Preview 端到端创作工作流" width="100%" />
</p>

---

## 四段式提示词架构与控时红线

Kling 4.5 Preview 支持约 16,000 tokens 的超长脚本，但信息信噪比和单镜控时决定成片上限。整篇提示词按「首帧素材绑定 → 全局设定与空间约束 → 时间轴分镜/动作链 → 全局声音与硬性开关」四段展开，正文彻底清空否定词，并按镜头类型动态分配时长（建立与大远景镜压在 `1.0–1.8s` 防静帧，核心动作给足 `2.0–3.5s` 或按 `1.5s/步` 写短爆句因果链，贴脸子弹时间严控 `1.0–1.5s`）。

<p align="center">
  <img src="assets/diagrams/prompt-architecture.svg" alt="四段式高信噪比提示词架构与控时红线" width="100%" />
</p>

---

## 仓库目录结构

```text
feis-kling45-preview-prompt/
├── SKILL.md                                     # 全局 Agent Skill 主文件（4步出词流 + 5大铁律 + 交付自检）
├── README.md                                    # 项目说明与快速上手指南
├── LICENSE                                      # MIT 许可证
├── assets/
│   ├── diagrams/                                # README 流程与架构纯代码 SVG 矢量图
│   └── gallery/                                 # 优秀作品画廊海报封面与视频真首帧
├── gallery/
│   ├── 01-skyebrows-sakuga-fight.md             # 社区精选：@Skyebrows 45s 剧场版格斗 30 动作链
│   ├── 02-tennis-girl-45s.md                    # 原创实测：45s 二维手绘网球女孩对决（含海报与真首帧）
│   ├── 03-red-vs-gold-sakuga-30s.md             # 原创实测：30s《红与白的终焉战线》1080p 贴身近景格斗
│   ├── 04-yellow-vs-white-sakuga-30s.md         # 原创实测：30s《最果ての騒乱ラプソディ》24 步瞬移格斗
│   ├── 05-elf-knight-forest-30s.md              # 社区精选：@imhealmachine 30s 精灵骑士与活体森林奇幻动作
│   ├── 06-ukiyoe-ronin-fox-45s.md               # 社区精选：古一 45s 竖屏浮世绘剑戟《水月破金面》
│   ├── 07-akuai33-table-tennis-45s.md           # 社区精选：JIN 45s 手绘乒乓球对决 20 分镜单首帧
│   ├── 08-techhalla-paper-avalanche-45s.md      # 社区精选：TechHalla 45s 剪纸定格雪崩逃生 13 分镜单首帧
│   ├── 09-goodmanprotocol-cobalt-armor-45s.md   # 社区精选：Saul Goodman 45s 钴蓝机甲着装双参考图
│   ├── 10-techhalla-summer89-43s.md             # 社区精选：TechHalla 43s 蒸汽波夏日磁带叙事单参考图
│   ├── 11-mdmadeit-skyrunner-20s.md            # 社区精选：MD 20s 屋顶钩索跑酷首尾帧桥接
│   ├── 12-yun-monster-rumble-45s.md             # 社区精选：Yun 45s 手绘怪兽大乱斗 72 张分镜表
│   ├── 13-craftcapitallab-winter-picturebook-45s.md # 社区精选：ててつろう 45s 冬日绘本三コマ打ち
│   ├── 14-blackfalconsw-tatsunoko-scifi-45s.md   # 社区精选：blackfalconsw 45s 龙之子风科幻
│   ├── 15-heyrobinai-neon-ronin-45s.md          # 社区精选：heyrobinai 45s 霓虹雨夜浪人对决
│   ├── 16-eattheethos-redcoat-train-45s.md      # 社区精选：eattheethos 45s 红大衣追火车一镜到底
│   ├── 17-maxescu-gothic-duchess-45s.md         # 社区精选：maxescu 45s 哥特蝙蝠公爵夫人 50 镜头
│   ├── 18-glitterpixely-swordswomen-op-45s.md   # 社区精选：GlitterPixely 45s 三剑客动画片头 JSON 提示词
│   ├── 19-glitterpixely-witch-broom-30s.md      # 社区精选：GlitterPixely 30s 女巫学骑扫帚工具链全公开
│   ├── 20-glitterpixely-kitchen-cat-45s.md      # 社区精选：GlitterPixely 45s 厨房猫竖屏 JSON 提示词
│   ├── 21-lansenai-spiral-syndrome-45s.md       # 社区精选：澜森 45s 螺旋综合征六段式中文提示词
│   ├── 22-iamemily2050-shrine-blade-45s.md      # 社区精选：Emily 45s 神社薙刀少女 JSON 提示词
│   ├── 23-ozansihay-ebru-turkiye-30s.md         # 社区精选：Ozan Sihay 30s Ebru 水纹画土耳其旅游片
│   ├── 24-eiycamara-flooded-shrine-45s.md       # 社区精选：eIycamara 水淹神社千拳蓄势
│   ├── 25-openart-out-of-ink-30s.md             # 社区精选：OpenArt 跑出漫画格 OUT OF INK
│   ├── 26-berryxia-final-second-42s.md          # 社区精选：berryxia 手绘篮球终场一秒
│   ├── 27-liyue-ink-wuxia-45s.md                # 社区精选：李岳 水墨武侠参考雾山五行
│   ├── 28-skyebrows-eye-for-hawk-45s.md         # 社区精选：Skyebrows 白与黑对决参考剑风传奇
│   ├── 29-craftiankeskin-boy-alien-45s.md       # 社区精选：Keskin 男孩与外星生物上学
│   ├── 30-zdk-infinity-castle-fight-45s.md      # 社区精选：Diko 无限城 18 镜对决长文章开源
│   ├── 31-mayz1169-greninja-lucario-45s.md      # 社区精选：Kiki 雨夜神社双雄对决参考宝可梦
│   ├── 32-pound75423-doraemon-kaguya-45s.md    # 社区精选：Good FortuneX 哆啦A梦对辉夜中文提示词
│   ├── 33-aichugo-vagabond-ichijoji-30s.md      # 社区精选：Hugo 一乘寺一对七十参考浪客行
│   ├── 34-ponzponz15-nested-worlds-23s.md        # 社区精选：ぽんず 嵌套微缩世界一镜变焦
│   ├── 35-imastudio-ccd-cafe-13s.md              # 社区精选：Ima Studio CCD 咖啡馆日常
│   ├── 36-trendyvers-bronze-bell-45s.md          # 社区精选：Trendy 云端巨钟双武者决斗
│   ├── 37-awesomevisuals-samurai-cat-30s.md      # 社区精选：武士猫对忍者浣熊短提示词样本
│   ├── 38-heyabhishek-piece-of-bread-30s.md      # 社区精选：Abhishek 一块面包首尾帧情感短片
│   ├── 39-itspixieverse-cassia-silverbell-44s.md # 社区精选：PIXEL 银铃骑士双角色对决
│   ├── 40-pixeldojoai-ramen-stand-16s.md         # 社区精选：PixelDojo 雪夜拉面摊单段提示词
│   ├── 41-linaidreams-plastic-chair-dunk-30s.md  # 社区精选：LinAiDreams 塑料椅扣篮翻车 YAML 提示词
│   ├── 42-charltontechie-flooded-torii-duel-45s.md # 社区精选：Charlton 水没鸟居 sakuga 双剑对决长提示词
│   ├── 43-endfolding79421-red-sonja-snake-god-45s.md # 社区精选：FoldingEnd 红发索尼娅对蛇神一镜到底
│   ├── 44-leayaana-glacier-avalanche-29s.md # 社区精选：Leayana 冰川断裂雪崩拟真手机实拍
│   ├── 45-leayaana-orc-cathedral-lollipop-45s.md # 社区精选：Leayana 兽人大教堂夺棒棒糖 JSON 提示词
│   ├── 46-magsimich-anime-fight-guide-45s.md # 社区精选：magsimich 动漫对决三段母提示词指南
│   ├── 47-tsukasa-oni-no-ko-45s.md # 社区精选：つかさ《鬼の子》山峡决战日文提示词
│   ├── 48-abulu8-flooded-server-cathedral-45s.md # 社区精选：abulu8 积木定格服务器大教堂参考黑客帝国
│   ├── 49-itspixieverse-glass-crucible-45s.md # 社区精选：PIXEL 熔金大剑对决首尾帧
│   ├── 50-edizkan-how-clouds-are-made-30s.md # 社区精选：Edizkan 白毛小兽一镜到底造云
│   ├── 51-janmexico-ember-kitchen-45s.md # 社区精选：Jan 写实美食广告火焰厨房14镜
│   ├── 52-tomw852-out-of-my-way-45s.md # 社区精选：TomW 精灵少女重力 sakuga 拆地铁怪
│   ├── 53-sexinfochina-warhammer40k-45s.md # 社区精选：AI大骆驼 战锤40K三幕长镜头单关键帧
│   ├── 54-iamzvai-tokusatsu-evolution-45s.md # 社区精选：iamzv 无武器特摄进化变身30镜5图参考
│   ├── 55-kaizenbuild-kiiro-eme-chase-32s.md # 社区精选：Kaizen Kiiro与EME屋顶追逐救猫JSON提示词
│   ├── 56-mrdascreates-radio-static-sakuga-30s.md # 社区精选：Mr Das 电台静电怪glitch sakuga短提示词
│   ├── 57-anjmaxx-shibuya-swordsmen-36s.md # 社区精选：anj 涩谷十字路口双剑客16镜时间表
│   ├── 58-nicuks-cyborg-geisha-dragons-45s.md # 社区精选：Nico Kohl 赛博艺伎双龙41镜逐秒动作链
│   ├── 59-abulu8-brickstreet-burn-45s.md # 社区精选：abulu8 积木小镇枪战手持DV八段式
│   ├── 60-primee32-kitchen-comeback-20s.md # 社区精选：Primee32 写实真人厨房三连拍反击竖屏短剧
│   ├── 61-andikur-knife-fight-15s.md    # 社区精选：Andikur 2.5D无描边概念画刀战
│   ├── 62-imhealmachine-cut-to-black-45s.md # 社区精选：imhealmachine 水墨女剑客拆楼两版提示词
│   ├── 63-ginacostag-skate-hillside-town-45s.md # 社区精选：Gina Acosta 少女滑板滑下山城一镜到底短提示词
│   ├── 64-primee32-tall-boyfriend-stool-20s.md  # 社区精选：Primee32 高个男友够不着踩凳反转竖屏一镜
│   ├── 65-itspixieverse-dawncrest-storm-knight-45s.md # 社区精选：PIXEL 风暴骑士单首帧游戏CG预告
│   ├── 66-janmexico-neon-supercar-chase-45s.md # 社区精选：Jan 霓虹雨夜双超跑城市追逐
│   ├── 67-milk75423-colonel-vs-clown-45s.md  # 社区精选：POUND 巴黎街头炸鸡爷爷对决汉堡小丑
│   ├── 68-nicuks-clan-head-iron-fan-45s.md  # 社区精选：Nico Kohl 宗族女首领铁扇迎战夜袭者
│   ├── 69-mgfx29-ink-monk-red-threads-45s.md  # 社区精选：MUSTAFA 水墨僧对红线傀儡
│   ├── 70-ponzponz15-taisho-romance-26s.md     # 社区精选：ぽんず 大正浪漫无限推镜一镜到底
│   ├── 71-primee32-roses-vs-daisy-24s.md       # 社区精选：Primee32 50朵玫瑰对1朵雏菊双线对比
│   ├── 72-tngtng192073-eva-unit01-awakening-7s.md  # 社区精选：Wasabi Bear EVA初号机觉醒纯文生
│   ├── 73-heyabhishek-lost-wind-chime-15s.md    # 社区精选：HeyAbhishek 分镜板到成片风铃短片
│   ├── 74-pound75423-tesla-vs-edison-45s.md     # 社区精选：Good FortuneX 特斯拉对爱迪生电流之战一镜到底
│   ├── 75-goodmanprotocol-cabaret-concert-45s.md # 社区精选：Saul Goodman 午夜歌舞厅红羽扇演唱会
│   ├── 76-primee32-caesar-cleopatra-bathroom-25s.md # 社区精选：Primee32 凯撒克利奥帕特拉浴室喜剧短剧
│   ├── 77-leayaana-hotel-elevator-lipstick-10s.md # 社区精选：Leayana 老酒店电梯涂口红JSON提示词
│   ├── 78-edizkan-last-forest-queen-30s.md # 社区精选：Edizkan 最后的森林女王群兽跪拜
│   ├── 79-yeshanghui-mendeleev-vs-darwin-30s.md # 社区精选：HaiMo星然 门捷列夫对达尔文13镜
│   ├── 80-janmexico-neon-rain-night-market-45s.md # 社区精选：Jan 霓虹雨夜市14镜美食蒙太奇
│   ├── 81-iamzvai-deep-sea-empress-vs-solar-sovereign-45s.md # 社区精选：iamzv 深海女帝对赤阳君主30镜双变身
│   ├── 82-sheep-newyear-intangible-45s.md          # 原创实测：非叔的AIGC 非遗小羊过年（皮影窗花与盛世烟花）
│   ├── 83-imastudio-forest-landslide-disaster-45s.md # 社区精选：Ima Studio 原始森林山体滑坡灾难惊悚14段
│   ├── 84-imhealmachine-super-robot-wars-45s.md   # 社区精选：imhealingmachine 机战风必杀技演出16段
│   ├── 85-itspixieverse-empty-air-45s.md          # 社区精选：PIXEL EMPTY AIR花瓣旋涡13段
│   ├── 86-justsharon7-pizza-vs-burger-45s.md       # 社区精选：Sharon Riley 披萨大师对汉堡王9段
│   ├── 87-johnagi168-anime-romance-kiss-30s.md      # 社区精选：John 动漫感情戏上下反向吻13镜
│   ├── 88-tokyovalentine-space-opera-duel-45s.md    # 社区精选：tokyo_Valentine 太空歌剧逐秒硬切
│   ├── 89-janmexico-liquid-titanium-exploded-45s.md # 社区精选：Jan 零重力产品爆炸拆解14镜
│   ├── 90-youralphamom-pizza-pinch-bonk-15s.md      # 社区精选：Alpha Mom 无对白披萨喜剧9镜
│   ├── 91-leayaana-grand-staircase-gown-8s.md       # 社区精选：Leayana 自拍换装大理石楼梯JSON模板
│   ├── 92-bydancorral-tech-billionaire-anime-battle-107s.md # 社区精选：Dan Corral 科技大佬接力对战三段拼接
│   ├── 93-n1n3vasthr33h-watercolor-hand-dance-15s.md # 社区精选：d!l3+ttant3 水彩少女手势舞锁脸
│   ├── 94-skyebrows-half-speed-fight-15s.md # 社区精选：Skyebrows 半速慢动作打斗0.5x时钟
│   ├── 95-janmexico-1984-coast-chase-45s.md # 社区精选：Jan 1984黄昏海岸三车追逐15镜
│   ├── 96-saniaspeaks-home-renovation-anime-45s.md # 社区精选：Sania 情侣装修六段动漫
│   ├── 97-mrdascreates-coffee-cup-miniature-30s.md # 社区精选：Mr Das 咖啡杯微缩世界一镜
│   ├── 98-techhalla-red-wedding-anime-40s.md # 社区精选：TechHalla 红色婚礼六段构图锁
│   ├── 99-john3hdx-guangxi-sugarcane-kungfu-45s.md # 社区精选：John3hdx 广西甘蔗地功夫喜剧逐秒分镜
│   ├── 100-alexallinai-crows-zero-corridor-45s.md # 社区精选：Alex Zhang 热血高校走廊一镜到底
│   ├── 101-aiwitholiviaa-norway-travel-film-30s.md # 社区精选：Olivia Hayes 挪威旅行片九场景硬切
│   ├── 102-yeshanghui-vangogh-vs-tesla-30s.md # 社区精选：HaiMo 星然 梵高vs特斯拉12镜对决
│   ├── 103-haithamalhajji-dead-mans-hand-45s.md # 社区精选：Haitham 西部酒馆A/B-roll双生成
│   ├── 104-tngtng192073-malenia-vs-radahn-45s.md # 社区精选：Wasabi Bear 玛莲妮亚vs拉塔恩纯文生对决
│   ├── 105-aiamfurufuru-shiba-wrestling-anime-45s.md # 社区精选：Furufuru 柴犬摔角手手绘2D喜剧
│   ├── 106-mayz1169-dialga-vs-palkia-45s.md # 社区精选：Kiki 帝牙卢卡vs帕路奇亚双人同时攻防
│   ├── 107-boninmadrid-anime-mv-beat-law-14s.md # 社区精选：Bon 动漫MV副歌TIMING LAW卡点
│   ├── 108-fattybagz-liberated-robot-meadow-27s.md # 社区精选：fattybagz 机器人女性草原首尾帧诗意科幻
│   ├── 109-kiberalla-grandma-taxi-chase-31s.md # 社区精选：Kiber Alla 奶奶出租车逐秒分镜飙车喜剧
│   ├── 110-mgfx29-viking-dragon-ocean-41s.md # 社区精选：MUSTAFA 维京老人战海龙体型差铁律
│   ├── 111-xabzxbt-horse-goat-terrace-30s.md # 社区精选：Andrew R. 马年羊年参考表露台打斗
│   ├── 112-alinreaper05-orbital-station-45s.md # 社区精选：Alin 空间站轨道运镜单段提示词
│   ├── 113-alextctr-charcoal-portrait-45s.md # 社区精选：Alex 炭笔肖像逐笔成形首尾帧
│   ├── 114-malikai883-mosquito-monster-50s.md # 社区精选：MalikAi 蚊子吵醒怪物动漫喜剧
│   ├── 115-alinreaper05-elderly-farewell-fleet-45s.md # 社区精选：Alin 老妇人告别地球穿窗转场
│   ├── 116-iqrasaifi-frieren-jinwoo-duel-44s.md # 社区精选：Iqra Saifi 芙莉莲 vs 成振宇双色能量规则
│   ├── 117-alextctr-jobs-vs-gates-anime-fight-120s.md # 社区精选：Alex Jobs vs Gates 四段末帧接力
│   ├── 118-johnsmith5912-do-not-go-home-30s.md # 社区精选：John Smith 雨夜恐怖警告牌
│   ├── 119-abulu8-kangal-lane-at-dusk-45s.md # 社区精选：abulu8 黄昏小巷手持动漫
│   ├── 120-itamkio-last-angel-no-face-49s.md # 社区精选：Itamkio 无脸天使翅膀规则
│   ├── 121-masonmosen-snow-globe-model-test-12s.md # 社区精选：MasonMosen 雪景球双模型对照
│   ├── 122-creaitivelabs-noodle-stall-four-model-test-8s.md # 社区精选：ReAiLity Labs 面摊四模型对照
│   ├── 123-yaoxiao38111-newton-vs-mendel-45s.md # 社区精选：小梦 牛顿vs孟德尔科学家大战
│   ├── 124-zarairahh-courtyard-sakuga-duel-30s.md # 社区精选：Zara 黑白双姝庭院sakuga对决
│   ├── 125-alinreaper05-eclipse-dyson-swarm-45s.md # 社区精选：Alin 宇航员日全食戴森群
│   ├── 126-sheep-newyear-four-dimensions-45s.md    # 原创实测：非叔的AIGC 四次元破壁贺岁《一个都不能少》
│   ├── 127-mayz1169-sumi-e-umbrella-dragon-lantern-36s.md # 社区精选：Kiki 水墨红伞斩纸龙灯
│   ├── 128-milk75423-santa-vs-jesus-45s.md # 社区精选：POUND 圣诞老人vs耶稣浮世绘对决
│   ├── 129-azedai-time-freeze-city-street-45s.md # 社区精选：Amira Zairi 时间冻结城市街道
│   ├── 130-aanggaamc-breakpoint-nunchaku-45s.md # 社区精选：aanggaamc 双节棍一对十二
│   ├── 131-naiknelofar788-miniature-skateboard-bedroom-22s.md # 社区精选：simeon-sanai 微缩滑板儿童房
│   ├── 132-serjart7trp-jar-lid-romcom-30s.md # 社区精选：RolfAI 拧不开的罐盖
│   ├── 133-huguclubs-rain-city-storyboard-25s.md # 社区精选：JamesL 雨城分镜板锚定
│   ├── 134-heyzoyakhan-cctv-grandma-bear-12s.md # 社区精选：ZOYA CCTV奶奶骑熊
│   ├── 135-robazem-kaya-double-dagger-12s.md # 社区精选：Rob Kaya双匕白金斩
│   ├── 136-noorulain43-furnace-golem-porcelain-duel-44s.md # 社区精选：Noor 熔炉巨像对瓷器自动人偶
│   ├── 137-ailifehack55-volta-bmx-night-30s.md # 社区精选：AIライフハック 架空BMX大会VOLTA
│   ├── 138-sakatayasha-snow-portrait-compare-10s.md # 社区精选：Sakata 雪山人像三模型对比
│   ├── 139-aaliyava-last-ember-anime-duel-30s.md # 社区精选：Aaliya THE LAST EMBER紫金对决
│   ├── 140-ozuozuai99-hungry-japan-run-45s.md # 社区精选：オズ 腹ぺこ日本縦断美食跑
│   ├── 141-yeshanghui-archimedes-vs-hokusai-30s.md # 社区精选：HaiMo星然 阿基米德vs北斋几何浪涛
│   ├── 142-pabloprompt-ssj4-grandpa-rescue-45s.md # 社区精选：PabloPrompt 超四悟空救爷爷4x4分镜
│   ├── 143-noorulain43-headphones-titan-45s.md # 社区精选：Noor 别碰她耳机红青一打百
│   ├── 144-viperstudios4-elf-vs-orc-45s.md # 社区精选：Viper 精灵剑对兽人锤油画3D
│   ├── 145-metricsmule-desert-race-30s.md # 社区精选：MetricsMule 沙漠竞速9镜硬切
│   ├── 146-ailifehack55-cupnoodle-3min-30s.md # 社区精选：AIライフハック 满员球场等泡面16镜
│   ├── 147-diplomeme-rainy-morning-vlog-45s.md # 社区精选：Murphy 雨晨换装vlog双机位
│   ├── 148-7achina-graffiti-skateboard-20s.md # 社区精选：Black Lightning 滑板涂鸦世界
│   ├── 149-aiwitholiviaa-rainy-rooftop-katana-45s.md # 社区精选：Olivia Hayes 雨夜天台刀战
│   ├── 150-noorulain43-did-you-eat-phone-war-45s.md # 社区精选：Noor 手机开战妈妈来电
│   ├── 151-primee32-wedding-dress-button-20s.md # 社区精选：Primee32 婚纱拉链与纽扣崩飞
│   ├── 152-chigua8888ai-blackwhite-ballroom-floating-36s.md # 社区精选：阿肥AIGC 黑白舞厅悬空舞者
│   ├── 153-chadilahbatai-lantern-cut-compare-30s.md # 社区精选：Chadi 三模型同图同词灯笼一刀斩
│   ├── 154-creadei-im-fine-part2-42s.md # 社区精选：Crea Dei 我没事第二集剪发救世界
│   ├── 155-chigua8888ai-ruby-lens-waltz-5s.md # 社区精选：阿肥AIGC 红色镜片华尔兹
│   ├── 156-abulu8-red-brush-lifeline-45s.md # 社区精选：Syed Abuthahir 朱砂红笔触一镜到底长卷
│   ├── 157-heyabhishek-bell-steal-duel-30s.md # 社区精选：Abhishek 雪豹偷铃对决
│   ├── 158-goodmanprotocol-little-messenger-puppy-45s.md # 社区精选：Saul Goodman 小狗信使五幕奇幻
│   ├── 159-alinreaper05-gas-giant-exploration-45s.md # 社区精选：Alin 气态巨行星科考潜入
   ├── 160-chigua8888ai-dancer-courtyard-10s.md # 社区精选：阿肥AIGC 黑底舞者转身庭院
   ├── 161-primee32-snowball-wife-15s.md # 社区精选：Primee32 雪球打错地方妻子目睹
   ├── 162-claudecodedev-elf-girl-mv-15s.md # 社区精选：ClaudeCode_dev 精灵少女9机位MV
   ├── 163-chigua8888ai-orange-diver-loop-45s.md # 社区精选：阿肥AIGC 橙衣潜水员七世界下坠循环
   ├── 164-alfariz220-gravity-vs-time-reversal-45s.md # 社区精选：Elfariz 重力对时间倒流姐弟
   ├── 165-noorulain43-last-scale-pangolin-40s.md # 社区精选：Noor 小穿山甲守护者打退盗猎者
   ├── 166-aiwitholiviaa-underground-robot-fight-45s.md # 社区精选：Olivia 地下车站单挑机器人
   ├── 167-barneteth-koi-six-worlds-45s.md # 社区精选：Barnet 筷子追鲤鱼穿六个材料世界
   ├── 168-chigua8888ai-minotaur-comic-gutter-40s.md # 社区精选：阿肥AIGC 牛头人漫画留白战场
   ├── 169-itxsarmadd-puppy-guardians-ink-demon-35s.md # 社区精选：Sarmad Tahir 小狗守护者打墨妖
   ├── 170-lvalics-rubber-man-harbour-15s.md # 社区精选：Valics Lehel 真人橡皮人港口变形
   ├── 171-mayz1169-sea-dragon-oar-41s.md # 社区精选：Kiki 木桨少女单挑珊瑚海龙
   ├── 172-primee32-salt-shaker-blame-28s.md # 社区精选：Primee32 妻子撒盐嫁祸丈夫
   ├── 173-berryxia-umbrella-moved-45s.md # 社区精选：Berryxia.AI 伞往这边挪了
   ├── 174-sdof5257-ranch-goose-76s.md # 社区精选：Hesdof 农场狼抓羊鹅收尾
   ├── 175-alinreaper05-alien-megacity-shadow-45s.md # 社区精选：Alin 外星舰队矩阵压城
   ├── 176-johnmy07-neon-rooftop-duel-40s.md # 社区精选：Johnn 红月霓虹天台双人对决
   ├── 177-goodmanprotocol-last-game-sunset-45s.md # 社区精选：Saul Goodman 雨后球场落日前最后一局
   ├── 178-kaizenbuild-kiiro-vs-giant-33s.md # 社区精选：Kaizen KIIRO 对不展开双臂的巨人
   ├── 179-chigua8888ai-ramen-brawl-30s.md # 社区精选：阿肥AIGC 拉面店混战一碗面不洒
   ├── 180-primee32-leopard-dress-30s.md # 社区精选：Primee32 妻子要新裙子丈夫打豹子
   ├── 181-youralphamom-upside-down-umbrella-15s.md # 社区精选：Alpha Mom 倒伞接雨沙漠喝水
   ├── 182-ozuozuai99-summit-bento-45s.md # 社区精选：オズ 山顶便当樱桃朝日
   ├── 183-janmexico-thunder-girl-94s.md # 社区精选：Jan 雷电女孩骑神兽冲风暴
   ├── 184-chigua8888ai-mist-giant-bridge-20s.md # 社区精选：阿肥AIGC 桥头灯灭雾巨人睁眼
   ├── 185-sdof5257-wolf-king-mushroom-wig-48s.md # 社区精选：Hesdof 妹妹拔掉狼王蘑菇假发
   ├── 186-vastxie-watercolor-paint-build-20s.md # 社区精选：弎水 水彩颜料从靴子往上画人
   ├── 187-imastudio-ai-ink-wukong-army-35s.md # 社区精选：Ima Studio 水墨悟空一人打一军
   ├── 188-noor-ul-ain43-opera-chalk-duel-45s.md # 社区精选：Noor 指挥家对粉笔画家歌剧院斗法
   ├── 189-chigua8888ai-kronos-ember-hole-30s.md # 社区精选：阿肥AIGC 巨人腹部圆洞框住日出
   ├── 190-fishtofu3-storm-train-duel-24s.md # 社区精选：赛博FishTofu 暴雨列车橙焰弯刀对青雷长剑
   ├── 191-janmexico-night-workshop-clay-90s.md # 社区精选：Jan 夜里的工作坊黏土玩具救援
   ├── 192-glitterpixely-2d-girl-carnival-fox-45s.md # 社区精选：GlitterPixely 2D女孩进真实游乐场套圈
   ├── 193-primee32-grandma-patches-jeans-15s.md # 社区精选：Primee32 奶奶补破洞牛仔裤
   ├── 194-primee32-trash-bag-head-trick-13s.md # 社区精选：Primee32 垃圾袋套头技巧
   ├── 195-doctorwasif-time-gravity-collide-45s.md # 社区精选：WasifAI 时间与重力相撞
   ├── 196-aiwithsynthia-chicken-soup-cart-newyear-45s.md # 社区精选：Synthia 一碗鸡汤点亮跨年夜
   └── 197-aiwithsynthia-snow-town-couple-date-45s.md # 社区精选：Synthia 雪镇情侣冬日约会
├── references/
│   ├── model-architecture-and-guide.md          # 模型深度理解、4段式架构、15项检查清单与排错手册
│   ├── camera-motion-audio-vocab.md             # 去否定词正向替代对照表、运镜、物理惯性与音频词典
│   └── sources-and-references.md                # 官方文档、API平台与社区方法论完整资料出处
└── examples/
    ├── 01-tennis-duel-45s-firstframe.md         # 45 秒二维手绘网球对决（单首帧优化重构版 + 首帧 MJ/Niji 词）
    ├── 02-narrative-drama-30s.md                # 30 秒雨夜便利店电影级叙事短片（微表情与中文口型同步）
    └── 03-product-commercial-15s.md             # 15 秒手动咖啡机纪录片质感产品片（物理机械细节）
```

---

## 安装为全局 Skill

将本仓库克隆或复制到你的 AI Agent 全局 Skills 目录即可自动生效：

```bash
# Antigravity / Gemini 全局 Skills 目录示例
git clone https://github.com/liangfeiiiii/feis-kling45-preview-prompt.git ~/.gemini/config/skills/feis-kling45-preview-prompt
```

安装完成后，在任意对话中直接触发：
- 「帮我用 Kling 4.5 preview 写一段 45 秒的单首帧分镜提示词……」
- 「按 feis-kling45-preview-prompt 帮我优化这段可灵 4.5 提示词，去掉否定词并把音效嵌进时间轴」

---

## 资料来源与参考出处

本技能明确区分官方技术规格与社区实战经验，完整溯源清单见 [references/sources-and-references.md](references/sources-and-references.md)：

1. **[Kling 4.5 Preview 官方发布公告](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access)**（`kling.ai`）：45 秒单次直出、约 16,000 tokens 理解、480p Draft Mode 与 1080p 渲染、原生多语种音频与口型同步。
2. **[Runware · Kling 4.5 Preview 提示词指南](https://runware.ai/docs/models/klingai-video-4-5-preview/guides/prompting)** & **[模型总览](https://runware.ai/docs/models/klingai-video-4-5-preview/guides)**：3–45 秒时长、首尾帧输入、`draftId` 升频流程与时间戳分镜写法。
3. **[fal.ai · Kling v4.5 Preview 图生视频文档](https://fal.ai/models/kling/v4.5-preview/image-to-video)**：API 参数规格、提示词上限与原生音频开关。
4. **日文/中文创作者社区实测规范与 480p 真机测试**：正向视觉替代、参考图职责绑定、15 项质检维度以及按镜头类型控时防静帧规则。

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源，允许自由使用、修改和分发（包括商业用途），前提是保留原始版权声明与许可声明。完整条款请参阅 [LICENSE](LICENSE) 文件。

Copyright © 2026 FEIS DESIGN
