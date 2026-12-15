# 资料来源与参考出处（Sources & References）

本技能的所有模型参数、提示词结构规范与实战策略，均基于 **Kling 4.5 Preview 官方发布信息、官方接入平台 API 文档** 以及 **一线创作者社区实测方法论** 交叉验证整理，明确区分官方规范与社区进阶经验，不做无依据臆测。

---

## 一、官方发布与平台接入文档（核心技术事实直达链接）

1. **Kling AI 官方发布公告（Kling 4.5 Preview 上线博客）**
   - 直达链接：[https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access)
   - 官网入口：[https://kling.ai/](https://kling.ai/)
   - 核实内容：Kling 4.5 Preview 全球订阅上线、单次最高 45 秒连续视频生成、最高约 16,000 tokens 复杂提示词理解、480p Draft Mode 草稿模式与 1080p 渲染工作流、原生多语种音频与口型同步、API Precision Mode、MCP 与 CLI 生态支持。
2. **Runware 官方合作文档 · Kling 4.5 Preview 提示词指南（Prompting Guide）**
   - 提示词指南直达：[https://runware.ai/docs/models/klingai-video-4-5-preview/guides/prompting](https://runware.ai/docs/models/klingai-video-4-5-preview/guides/prompting)
   - 模型总览指南：[https://runware.ai/docs/models/klingai-video-4-5-preview/guides](https://runware.ai/docs/models/klingai-video-4-5-preview/guides)
   - 核实内容：3–45 秒时长区间、文生视频与图生视频（单首帧 / 单尾帧 / 首尾帧桥接）输入形态、`draftId` 从 480p 草稿无损升频至 1080p 的生产流程、时间戳分镜写法（`0–3 s: ... 3–7 s: ...`）与内嵌原生音频示例。
3. **fal.ai 官方模型与参数文档（Kling v4.5 Preview Image-to-Video）**
   - 直达链接：[https://fal.ai/models/kling/v4.5-preview/image-to-video](https://fal.ai/models/kling/v4.5-preview/image-to-video)
   - 核实内容：图生视频接口字段、提示词字符上限规格、480p Draft 与 1080p 参数及原生音频开关说明。

---

## 二、官方与日文/中文生态提示词结构规范

4. **Kling 4.5 Preview 官方推荐提示词框架（含日文/中文社区整理版）**
   - 核心结构：`【素材の役割 / 素材绑定】→【全体設定 / 全局设定】→【シーンごとの展開 / 时间轴分镜（0–Xs）】→【音声 / 原生音频】`。
   - 核心写作准则：
     - 用具体正向画面描述替代否定词，仅保留 `无字幕 / 无BGM` 等极少数全局排除开关；
     - 上传参考素材时必须明确标注职责（锁定外貌、画风或镜头），不留白让模型猜测；
     - 对白放入引号 `「」` 中，并可指定声线、语速与约 0.5 秒的停顿留白；
     - 视频编辑任务明确写“编辑”而非“参考”，并声明其余部分保持不变。

---

## 三、一线创作者社区实测方法论（进阶优化经验）

5. **15 项长视频分镜检查清单（日本 Kling 4.5 重度创作者实测总结）**
   - 覆盖场景出场、参考职责、空间位置关系、首帧衔接、镜头数与秒数、焦段与运镜、动作时间割、物理重量惯性、光线、声音、角色演技、画风与色彩占比、易崩坏部位约束（如四肢与道具数量）等 15 个维度。
   - 说明：该清单属于社区高阶实战 checklist 而非官方强制模板，本技能已将其精华提炼并融入 `references/model-architecture-and-guide.md` 与 `SKILL.md` 的交付自检流程中。

6. **45 秒二维手绘网球对决实战案例（单首帧重构基准）**
   - 基于社区热门 45 秒 20 分镜网球动画长提示词（及配套 Midjourney v8.2 / Niji 8 首帧提示词）进行深度拆解与 Kling 4.5 Preview 适配重构，验证了去否定词、镜头合并（20 镜 → 14 镜）、单首帧新角色极简锚点与时间轴内嵌音效 6 大优化策略。完整前后对比见 `examples/01-tennis-duel-45s-firstframe.md`。
