# Yunwu Image Canvas

一个本地运行的无限画布生图工具：画布用于摆放、配置、并行生成、比较和整理结果。每个图片节点都有自己的提示词、尺寸、模型、接口参数和生成按钮，可以同时启动多个节点并行出图。

v1.1.14 已将近期新增渠道固化为内置预设，新安装和旧版升级后均可直接选择，无需复制开发机配置。各设备的 API Key、画布和生成素材不会打入安装包；已有自定义渠道仍保留。

## Yunwu 图像接口

来自 Yunwu Apifox 文档：

- 创建图像：`POST /v1/images/generations`
- 编辑图像：`POST /v1/images/edits`
- Base URL：`https://api.openlux.ai`（云雾国际站）
- 鉴权：`Authorization: Bearer <YOUR_API_KEY>`
- 默认模型：`gpt-image-2`
- 内置 GPT Image 2.5：`gpt-image-2.5-sunburst`（精细编辑）与 `gpt-image-2.5-flare`（快速生成）
- 可在节点模型字段中填写 `grok-imagine-image` 或文档示例里的 `grok-3-image`，两者都会使用设置里的 Grok 专用 Key

创建图像请求体为 JSON，关键字段：

```json
{
  "model": "gpt-image-2",
  "prompt": "A childrens book drawing...",
  "n": 1,
  "size": "1024x1024",
  "quality": "low",
  "format": "jpeg"
}
```

编辑图像请求体为 `multipart/form-data`，关键字段：

- `image`：必填，可上传多张图片
- `prompt`：必填
- `mask`：可选 PNG 蒙版
- `model`：默认 `gpt-image-2`
- `n`：1 到 10
- `size`：节点会按当前模型显示对应尺寸，切换模型时会自动替换为该模型支持的尺寸
- `quality`：普通模型使用 `low`、`medium`、`high`、`auto`；GPT Image 2.5 另支持 `xhigh`、`max`

### GPT Image 2.5 参数联动

- 画布会同时检查模型名称、配置显示名、`API 模型 ID` 和图片接口字段；命中 `gptimage2.5`、`gpt-image-2.5`、`ttimage2.5`、`tt-image-2.5`、Sunburst/Flare 正式 ID 或日期快照时，自动启用 2.5 参数
- 质量档位为 `auto`、`low`、`medium`、`high`、`xhigh`、`max`
- “比例 / 尺寸”提供官方推荐的 `1024x1024`、`1536x1024`、`1024x1536`，以及符合 2.5 约束的 1:1、3:2、2:3、16:9、9:16、4:3、3:4、21:9 常用尺寸
- GPT Image 2.5 请求会把画布格式同步为官方 `output_format` 字段，支持 PNG、JPEG 和 WebP

### 玲珂 AI / TT Image 2.5

- 内置模型 `tt-image-2.5` 和“玲珂 AI（OpenAI 兼容）”平台预设：Base URL 为 `https://api.lk888.ai`，生图与编辑接口分别为 `/v1/images/generations`、`/v1/images/edits`；节点可明确选择 `flare` 标准版或 `sunburst` 增强版，兼容接口会发送顶层 `version`
- 需要完整控制标准版/增强版、14 种比例和 1K/2K/4K 分辨率时，可切换为“玲珂 AI（媒体异步）”；画布会调用 `/v1/media/generate` 并自动轮询 `/v1/media/status`
- 媒体异步模式支持 `flare`、`sunburst`、`auto/low/medium/high/xhigh/max`、不透明/透明/自动背景，以及最多 16 张参考图
- 透明背景会强制使用 PNG；自定义尺寸优先于比例和分辨率，宽高必须是 16 的倍数，比例范围为 1:3～3:1，总像素为 655360～8294400

### GPT Image 2.6 / TT Image 2.6

- 内置 OpenLux `gpt-image-2.6-sunburst`、`gpt-image-2.6-flare`：同步 JSON 生图和 multipart 编辑分别使用 `/v1/images/generations`、`/v1/images/edits`；两者均发送 `output_format`，可选 URL / b64_json、六档画质、审核强度和独立的低/中/高复杂度。
- 内置玲珂 `tt-image-2.6`、`tt-image-2.6-guan`：使用 `/v1/media/generate` 和任务轮询；在节点选择 flare / sunburst、比例、1K/2K/4K、自定义像素尺寸、复杂度及背景，最多 16 张参考图。新模型不会覆盖已有 2.5 配置。
- 四个渠道均提供 GIF 输出；选择 GIF 后才显示帧数、每帧时长。OpenLux 支持 2–16 帧、每帧至少 20ms；玲珂提供文档列出的离散选项，GIF 比例/分辨率由其模型决定。GIF 结果保留原始动画，不生成静态缩略图。
- OpenLux 仅文生图可选 SVG，必须填写 SVG 作者模型（例如 `gpt-6-luna`，另计作者 Token）；玲珂按次渠道可选 SVG，官转渠道不提供 SVG。SVG 原文件按矢量格式保存和下载。
- OpenLux 图片编辑在高级参数选择「Markup 标注层」，再点击第一张参考图画标记，在提示词中描述修改内容；输出透明 PNG 标注层，按 `markup` 提交，不与 `mask` 同传。切换引导方式会清除旧蒙版/标记。GIF 不支持 Mask 蒙版。
- 2.6 同步请求和异步查询默认最多等待 30 分钟；不会因等待较久自动重复提交付费生成。可用 `CC_CANVAS_MEDIA_POLL_TIMEOUT_MS` 显式覆盖异步查询时限。
- 文档：[OpenLux 生图](https://doc.openlux.ai/reference/v1/images/generations?leaf=c%3A1793871933171)、[OpenLux 编辑](https://doc.openlux.ai/reference/v1/images/edits?leaf=c%3A1793873785651)、[TT 2.6](https://xoell.jundao.ai/apidoc#model/tt-image-2.6)、[TT 2.6 官转](https://xoell.jundao.ai/apidoc#model/tt-image-2.6-guan)。

## 多平台模型连接

### Grsai GPT Image 2.6

- 新增 `grsai-gpt-image-2.6`、`grsai-gpt-image-2.6-flare`、`grsai-gpt-image-2.6-sunburst` 三个独立渠道。实际 API 模型 ID 不带 `grsai-` 前缀；默认使用全球节点 `https://grsaiapi.com`，也可在连接设置中改为国内节点 `https://grsai.dakka.com.cn`。文生图和多图编辑均为 `/v1/api/generate`，Bearer 鉴权，可复用本机 Grsai Key，不覆盖云雾同名模型。
- 使用 Grsai 的 `aspectRatio`、`quality`、`images`、`outputFormat` 字段，不发送其他平台的 `size`、`imageSize`、`output_format`、复杂度或 GIF 帧数。普通版提供比例/文档列出的 1K 尺寸，质量保守使用 auto；Flare 提供 auto/low/medium/high，Sunburst 根据 OpenAI 兼容生图/编辑文档增加 xhigh/max，二者均支持符合平台约束的 1–4K 像素尺寸。原生接口文档与兼容接口文档对 Sunburst 质量说明不一致，先允许六档透传，不自动降档或重提交。
- 三个模型均支持 PNG、GIF 和透明背景选项；SVG 仅普通版可选。文档未列出独立 Mask/Markup 参数，不显示相关编辑选项。生成的 GIF/SVG 保留原始格式并下载缓存。
- 默认 `replyType: async`，仅提交一次生成，通过 `/v1/api/result?id=...` 查询，最长等待 30 分钟；不会因等待较久自动重复付费提交。高级 JSON 可指定 `replyType: json`。最终结果查询有效期为 2 小时，请及时保存。
- 文档：https://qmy27nhsd9.apifox.cn/452409160e0
- Sunburst 六档质量参考兼容接口文档：https://qmy27nhsd9.apifox.cn/512807352e0 、https://qmy27nhsd9.apifox.cn/512802278e0

#### Grsai 断线恢复与结果查询

- 画布新任务只提交一次异步生成，提交前保存客户端请求编号，拿到平台任务 ID 后立即写入项目缓存的 `grsai-tasks/`。刷新或重启后可在原节点点击「继续查询」或「查询结果」，不会重新调用生图接口。
- 节点参数区提供任务 ID 输入、复制和查询按钮。历史任务、提交响应丢失且未拿到 ID 的任务，可从 Grsai 后台复制编号手动找回。接口为本机 `POST /api/grsai/result`，上游仅调用 `GET /v1/api/result?id=...`；不支持按提示词或时间猜测后台任务。
- 查询网络中断、408/429/5xx 会保留编号自动重查；生成成功但下载失败会保存结果 URL，继续下载。成功后复用缓存，避免同一任务被反复下载或放置。查询记录不保存 API Key 或请求头，并校验原项目、模型渠道及接口主机。
- 「暂停查询」不会取消后台生成。待查询任务的生成按钮会改为「继续查询」；只有确认清除本节点查询记录后，才允许开始新任务。复制节点或复用提示词不继承旧任务编号。
- 平台最终结果仅约 2 小时内可查，请及时取回；超过期限、没有任务 ID，或后台已清理的数据无法保证恢复。文档：https://qmy27nhsd9.apifox.cn/452409577e0

### 云雾国际站 Banana 2.1

- `gemini-nano-banana-2.1` 使用 `https://api.openlux.ai` 的 Gemini 原生协议，文生图和多图编辑均为 `/v1beta/models/{model}:generateContent`，Bearer 鉴权。已有云雾渠道误选异步媒体或旧 Images 路径时会自动修正，不覆盖其他平台或自定义接口。
- 节点提供 14 种比例、1K/2K/4K（新节点默认 1K）、minimal/high 思考强度，以及高级参数中的 Base64/URL 返回选择。URL 在 `fileData.fileUri` 中返回后下载至本地缓存；默认 Base64，字段值不是 OpenAI 的 `b64_json`。
- 思考参数放在 `generationConfig.thinkingConfig.thinkingLevel`，比例和分辨率放在 `generationConfig.imageConfig`。此文档未说明联网搜索，云雾渠道不显示该选项；玲珂渠道原有联网功能保留。
- 文档：https://doc.openlux.ai/reference/v1/v1beta/models/gemini-nano-banana-2.1%3AgenerateContent?leaf=c%3A1791529101208

### Google 官方 Nano Banana 2.1

- 独立内置渠道「Nano Banana 2.1（Google 官方）」：画布 ID 为 `google-nano-banana-2.1`，实际 API 模型为 `gemini-nano-banana-2.1`。默认直连 `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`，使用 `x-goog-api-key`，不修改云雾、玲珂等现有渠道。
- 在设置中为该渠道填写 Google AI Studio 官方 Key，也可通过 `GOOGLE_API_KEY` / `GEMINI_API_KEY` 配置后端环境。未配置时不使用中转站的全局备用 Key；不会自动提交付费验证。
- 提供 14 种比例、1K/2K/4K、minimal/medium/high 三档思考（默认 medium），及 Google 联网搜索开关（默认关闭）。支持最多 14 张参考图片，结果保存至本地；不发送中转站专属 URL/Base64 返回字段，不将搜索参考图片或思考过程图当作生成结果。
- 官方文档：https://aistudio.google.com/docs/models/gemini-nano-banana-2.1

### 模型连接设置

设置页的“模型 API 连接”允许每个模型分别选择平台、Key、API 模型 ID、Base URL、接口路径、协议和鉴权方式。内置预设包括云雾、OpenAI、Google Gemini、Anthropic、xAI、DeepSeek、火山方舟与 Grsai，也可以选择“自定义 / 中转站”后按照服务商文档填写。

- 模型专用 Key 优先于全局备用 Key；未填写时自动回退使用全局备用 Key
- 生图、图片编辑和画布助手共用模型连接配置，但每个模型互不影响
- 支持 OpenAI Images、OpenAI Chat Completions、Gemini `generateContent`、Anthropic Messages、Grsai 异步生图和 Midjourney Proxy Plus 协议
- `API 模型 ID` 可与画布内显示的模型名不同，适合中转站别名或供应商部署 ID
- 新增的自定义模型保存后会自动进入对应的助手或生图模型列表
- 节点默认跟随模型连接；只有在节点高级参数中开启“此节点单独覆盖模型 API 地址”时才使用节点自己的地址
- 旧版 Yunwu Base URL、接口路径和模型 Key 会在首次保存设置时自动迁移，不需要重新填写

## Midjourney（云雾代理）

左侧工具栏的 `MJ` 会创建独立的 Midjourney 节点，不与通用生图节点混用。默认连接预设为云雾国际站 `https://api.openlux.ai`、Midjourney Proxy Plus 协议和官方文档公布的 `/mj` 路由；在“设置 > 模型 API 连接 > Midjourney（云雾代理）”中可以填写模型专用 Key，也可以留空使用全局备用 Key。自定义中转站如需按速度切换路径，可在接口路径中使用 `{mode}` 占位符。

- 默认使用云雾当前平台版本，也可指定 V7、V6.1、Niji 7；V8.1 仅在云雾通道明确支持时手动启用
- 支持本地上传、选中画布图片、点选画布图片和连线四种参考图添加方式，按 Proxy Plus 兼容限制单个节点最多 5 张
- 文字、随机肖像和场景机位节点可以连接到 Midjourney 节点，作为前缀、正文或后缀提示词
- 最终提交提示词按云雾通道实测限制控制在 1800 字符内，计数包含连接文字和参数；超出时保留末尾参数并自动裁剪正文
- 节点自动轮询任务进度；成功后会把上游图片立即保存到当前画布 `outputs/`，避免只依赖临时远程链接
- 返回的 U/V、重绘等动作会显示为中文结果按钮，执行动作后会在原结果区域继续生成，不再跳回画布原点
- 高级设置提供 Stylize、Chaos、Seed、Raw 和附加 JSON 参数

## 火山方舟官方模型

设置页提供独立的“火山方舟 API”区域。填写一个方舟 API Key 后，Seedream 与 Seedance 模型会优先共用该 Key；仍可在通用模型连接中为单个模型覆盖专用 Key。

- Seedream 5.0 Pro、5.0 Lite、4.5、4.0 直接进入统一生图节点，文生图与多参考图编辑都调用方舟 `POST /api/v3/images/generations`
- Seedream 会按模型切换 1K/1.5K/2K/3K/4K 与常用画面尺寸；5.0 Pro 支持 PNG/JPEG、标准/快速提示词优化与单图透明背景，其余型号支持顺序组图生成
- Seedream 5.0 Pro 提供创建、编辑、精准编辑、多图融合和智能拆图层模式；精准编辑可在参考图上添加红色可见标记，或用定位点/坐标框自动生成 0–999 归一化坐标提示词
- Seedance 2.0、Fast、Mini、2.5 直接进入现有视频节点，调用 `POST /api/v3/contents/generations/tasks` 并自动轮询任务状态
- Seedance 2.0 可选 480p、720p、1080p、4K；Seedance 2.5 可选 480p、720p、1080p，Fast 与 Mini 使用 480p、720p
- Seedance 2.5 提供文生视频、全模态参考、首尾帧、视频编辑和视频延长模式；编辑模式自动使用 `duration=-1`，首尾帧、编辑和延长自动使用自适应比例
- Seedance 2.5 全模态参考最多支持 30 张图片、10 个视频、10 个音频且总计不超过 50 个素材；编辑、延长默认使用 MOV，也可切换 MP4
- Seedance 2.5 时长可选到 30 秒，其余方舟视频模型为 4-15 秒；Seedance 2.0 Mini 使用正式模型 ID `doubao-seedance-2-0-mini-260615`
- “虚拟人像入库”节点以角色为单位选择或新建 AIGC 素材组，再进入选图模式点击画布图片；也可将图片连接点直接拖到节点，成功后为原图添加“方舟素材”标记
- 单张图片也可选中后点击工具条“方舟入库”：无需先创建入库节点，默认使用设置中的素材组 ID；未配置时自动查找或创建 `cc-infinite-canvas-portraits` AIGC 素材组。图片上的状态标记会随方舟审核更新，重开画布后继续查询
- 方舟虚拟人像 Assets API 入库须先在对应火山账号开通支持该能力的高级创作权益；免费 Entry 试用权益也可用于少量测试。画布不会替账号开通订阅
- 同一节点只管理一个角色的不同角度、表情与妆造，不同角色使用不同节点和素材组；角色组可跨设备查询与复用
- 仍保留公网源地址的图片可直接提交；只有本地缓存的图片会先上传到配置的 TOS 存储桶，再进入方舟素材库
- 入库节点通过 `ListAssetGroups` 选择角色组，“素材库”再通过 `ListAssets` 同步该角色素材；在新设备上下载到当前画布缓存后会自动恢复 `asset://` 标记，无需重复入库，也可将云端素材身份绑定到当前唯一选中的同一张本地图片
- 带标记的图片连到方舟视频节点时会自动使用认证素材；素材数量随所选模式和模型校验，提示词输入 `@` 可从可视标签中精确引用已添加素材
- 方舟返回的视频临时 URL 会立即下载到当前画布 `outputs/`，避免 24 小时后链接失效
- 专属设置页可修改 Base URL，以及每个模型实际发送的 Model ID 或推理接入点 ID；控制台 ID 与内置版本不同时无需改代码

## 画布

- 顶部“添加生图节点”会创建统一图片节点，节点内可切换创建/编辑模式，并可选择 GPT、Grok、Grsai 或 Dreamina（即梦）模型
- 选择 Grok 模型时会自动使用 Grok 专用 Key、Grok 默认参数和 Grok 尺寸列表；选择 GPT Image 2/2.5 时使用对应专用 Key 或平台总 Key，并切换到相应的质量及比例尺寸列表
- 提示词、模型、尺寸、质量、格式、接口路径、Base URL 和额外 JSON 参数都在每个节点内部编辑
- 顶部“检查更新”会读取 GitHub Releases，比较当前版本和最新版本，并优先下载 Release 附件中的 `.exe`
- 每个节点可以单独生成，顶部“生成全部”会并行启动所有可运行节点
- 生成结果会自动拆成独立图片节点，以原始像素尺寸放在画布上
- 图片节点默认以 50% 尺寸显示，选中后可以用右下角手柄自由缩放，也可以在工具条里输入缩放百分比
- 选中图片后可在节点工具条直接转换为 PNG、JPG 或 WebP；转换结果保持原始像素尺寸并放在原图右侧，原图不会被覆盖，PNG/WebP 会保留透明通道
- 选中生成后的图片或视频会显示来源提示词，并可一键复用完整生成参数创建新的生图或视频节点
- 本地图片可以直接拖入画布，会写入本地缓存并生成独立图片节点
- 本地视频可以直接拖入画布，会写入本地缓存并生成可播放、可缩放的独立视频节点
- 编辑节点支持使用已选中的画布图片，或点击画布图片，快速设为图生图参考图
- 文字节点可以直接连到生图或视频节点作为提示词，并可切换为前缀、正文或后缀；文字修改后会在下次生成时自动使用最新内容
- “随机肖像”节点使用本地词库组合人物提示词，内置 9 大类、47 个特征组和 940 条基础词（扩展为 4700 个候选），支持风格预设、中英文输出、随机种子和逐项锁定；生成的提示词可以直接连接到生图或视频节点
- “场景机位”节点提供可拖动的三维轨道球、九宫格视角预设、水平/垂直角度、景别和焦距控制，输出的多角度提示词可以直接连接到生图或视频节点
- 在设置中开启“Photoshop 插件联动”后，图片节点才会显示“发送到 PS”，画布也会开始接收插件导出的 Photoshop 当前图层或完整文档；关闭时相关按钮和后台轮询都会停用
- Photoshop 插件中的 `PS Agent` 通过固定本地桥接复用画布助手的模型平台、接口和 Key；Key 不会下发到插件。助手会先返回经过白名单校验的 Photoshop 操作计划，用户确认后才执行
- 右下角小地图会显示画布内容和当前视口，点击或拖动可以快速定位
- 顶部“设置”可以为每个模型单独选择官方平台、中转站或自定义接口，并配置模型专用 Key、协议、鉴权方式和接口路径，保存后写入本地 `.env.local`
- 顶部可以给当前画布命名、从下拉框切换已有画布；点击“新建画布”或按 `Ctrl+N` 会创建新的空画布，点击“保存画布”或按 `Ctrl+S` 会保存当前画布
- 框选多个节点后，底部会出现选区工具条，可统一设置选中图片节点的显示缩放比例
- 顶部“添加标注”会创建可输入文字的标注节点，用来记录想法、版本备注或排版说明
- 顶部“画布助手”支持导入画布图片和 Skill，并可在面板中切换 `gpt-5.5`、`gpt-5.6-sol`、`gemini-3.5-flash`、`claude-opus-4-8`、`doubao-seed-2-1-turbo-260628`、`grok-4.3`、`deepseek-v4-pro` 等文本模型；图片会先进入待发送区，配合文字要求一起发送，回复过程中可以点击“停止”中断；项目内置的 `skills/` 会随应用加载，用户也可以自行导入本地 Skill，通过 `Skills` 按钮弹出选择页逐个启用、停用和搜索，用户上传的 Skill 可删除
- 生成结果会保留在对应节点里，适合按主题整理多轮结果
- 结果图片支持打开和下载，节点支持复制和删除
- 画布支持平移、滚轮缩放、复位视图、清空画布；按住空格拖动画布时会临时忽略节点选择
- 选中节点后可以按 `Delete` 或 `Backspace` 删除，按 `Ctrl+Z` 撤销最近一次画布改动

### 剧本按集拆解与资产记忆

- “剧本拆解”节点会识别 `第 N 集`、`EP N`、`Episode N` 等分集标题；没有标题或单集过长时，会按自然段自动切成不超过约 18K 字的分析片段，每次只把当前集发送给大模型
- 分集下拉框独立保存每一集的拆解结果、勾选状态和分析版本，可逐集处理，不需要让模型一次读取整部剧
- Grok 官方模型的剧本分析使用无工具的结构化输出模式，不会读取或修改项目源码；普通助手和图片/视频生成仍保留原有流程。失败时可展开“查看模型原始返回”，说明文字或空结果不会写入资产记忆
- 项目资产记忆会跨集累计人物、场景、服装、道具、载具和生物设定，并在后续集分析前按剧本文字、出现次数和资产类型筛选最相关的历史资料
- 每个本集资产会标为“新增”“复用”或“变体”：复用沿用原资产 ID，不重复创建资产生图节点；变体建立新 ID、记录母资产与变化说明
- 重新拆解某一集时会先移除该集上一次对记忆的贡献，再合并新结果，避免把本集旧结果误判成前集复用或累计出重复资产
- 创建变体资产生图节点时，如果画布已有母资产图片，会自动连接为参考图；镜头视频也会自动查找当前集分镜、所用资产及其母资产图片，以保持跨集视觉一致性

## Dreamina（即梦）CLI

Dreamina 模型通过本机官方 CLI 调用，不使用 API Key。可以在应用“设置”里直接点击“安装/更新 CLI”和“登录即梦”。Windows 会由应用直接下载官方 `dreamina_cli_windows_amd64.exe` 到 `%USERPROFILE%\bin`，不依赖 PowerShell、Git Bash 或 WSL。其他系统也可以手动执行安装命令：

2026-11-26 核对：官方 `dreamina` 发布版本为 1.4.22，Windows 下载校验已同步；当前 CLI 帮助公开的最新图片/视频模型仍为 Seedream 5.0 Pro 与 Seedance 2.5，未据网页版名称猜测新增 CLI 模型。模型列表继续从本机 CLI 帮助动态读取。

```bash
curl -s https://jimeng.jianying.com/cli | bash
```

安装后的命令名为 `dreamina`。应用会优先读取 `DREAMINA_CLI_PATH`，Windows 下也会自动检查 `%USERPROFILE%\bin\dreamina.exe`。

- 设置页会显示 CLI 安装状态、OAuth 登录状态、版本和剩余积分，并提供安装、登录、测试连接按钮
- Windows 登录按钮使用系统自带 `cmd.exe` 打开 `dreamina login`，避免 PowerShell 执行策略或环境限制
- “切换账号”使用官方 `dreamina relogin`，会清除旧登录态并启动新的授权流程
- 生图模型列表会从当前 CLI 的帮助信息中读取；更新 CLI 后新增模型会自动进入画布模型选项
- 文生图可选择 Dreamina 3.0 至 Seedream 5.0 Pro；图生图使用 4.0 及以上版本。Seedream 5.0 Pro 在 CLI 中使用 `5.0Pro`，支持 1.5K、2K 和 4K
- 节点会按模型和模式自动切换 1K/2K/4K 与支持的画面比例
- 图生图支持最多 10 张画布或本地参考图片
- 顶部“添加即梦视频”会创建独立视频节点，可选择自动、文生视频、单图成片、首尾帧、智能多帧或全能参考模式，并设置比例、时长和清晰度
- 智能多帧支持按画布图层顺序使用 2–20 张图片；3 张及以上时可以逐段填写提示词和 1–8 秒的转场时长
- 全能参考支持同时上传图片、视频和音频；Seedance 2.5 最多 30 张图片、10 个视频、10 个音频且总计不超过 50 个素材，2.0 系列总计不超过 12 个素材
- 即梦 Seedance 2.5 为 VIP 模型，支持 4–30 秒以及 480p、720p、1080p
- 视频提交和进度查询分离，先保存任务编号；`get_history_by_ids ret=1015`、网络超时等查询异常会自动退避重试，不会误判为生成失败或重新提交任务
- 排队较久、暂停查询或重启后，可在视频节点点击“继续查询”取回原任务；暂停查询不等于取消即梦网页中的生成。需要新任务时复制节点，原任务编号不会随副本复制
- 选中画布图片后可直接调用即梦 CLI 生成 2K、4K 或 8K 超清副本，原图会保留
- 异步任务完成后，CLI 会把结果直接下载到当前画布的 `outputs/` 目录并自动创建图片节点
- `extraParams` 中可以填写非负整数 `session`，用于选择 Dreamina 会话

## 本地缓存

- 画布会自动保存到 `缓存目录/canvases/<画布ID>/project.json`
- 每个画布的生成结果和本地拖入图片、视频会分别保存到该画布目录下的 `outputs/` 和 `assets/`
- 文件缓存位置可以在“设置”里修改，也可以通过 `.env.local` 的 `CC_CANVAS_CACHE_DIR` 设置
- 启动服务后重新打开页面，会优先恢复上次打开的画布
- 工程文件使用原子替换并保留上一份有效备份；启动时会从正式文件、待提交文件和备份中选择最新的完整版本自动修复
- 浏览器 `localStorage` 仍作为即时备份；每个画布会使用独立的本地备份键，并会在窗口隐藏或退出时刷新最后检查点
- 如果停电导致磁盘工程条目缺失，启动时会重新扫描浏览器快照并把画布写回缓存和画布列表；磁盘与浏览器同时有记录时优先恢复保存时间较新的版本
- `.env.local`、`cache/`、`outputs/` 都已加入 `.gitignore`

## Agent 后台控制接口（MCP + 本地 HTTP）

项目内置一套只监听 `127.0.0.1` 的 Agent Control API，并通过标准 MCP stdio 暴露给 Codex、Claude Code、DSH 及其他支持 MCP 的 Agent。Agent 可以在不打开画布页面的情况下读取/创建工程、查询/新增/修改/删除节点、导入本地素材，并调用画布中已经配置好的生图或视频模型。

- MCP 入口：`agent-mcp-server.js`
- 本地 REST 入口：`http://127.0.0.1:<实际端口>/api/agent/v1`
- OpenAPI：`GET /api/agent/v1/openapi.json`
- 令牌首次启动时自动生成在 `缓存目录/agent-control-token`；运行时端口和令牌文件位置记录在 `缓存目录/agent-control.json`
- MCP 在画布未启动时会隐藏启动本地后台服务；不开放 Shell、PowerShell 或任意文件写入接口
- Agent 修改带持久化修订号；正在打开的画布约 1.2 秒内自动同步。浏览器旧状态随后保存时，服务端会重新合并 Agent 的新增、修改和删除，避免覆盖后台结果

在当前项目目录执行下面任一命令即可配置。路径包含空格时必须保留引号：

```powershell
# Codex（当前用户的 CLI / IDE 共用此配置）
codex mcp add cc-infinite-canvas -- node "D:\Infinite canvas\agent-mcp-server.js"

# Claude Code；--scope user 让所有项目都能使用
claude mcp add --scope user cc-infinite-canvas -- node "D:\Infinite canvas\agent-mcp-server.js"
```

DSH 或其他 MCP 客户端可以导入等价的 stdio 配置：

```json
{
  "mcpServers": {
    "cc-infinite-canvas": {
      "command": "node",
      "args": ["D:\\Infinite canvas\\agent-mcp-server.js"]
    }
  }
}
```

当前提供的 MCP 工具：

- `canvas_status`、`list_canvas_projects`、`get_canvas_project`
- `create_canvas_project`、`update_canvas_project`
- `list_canvas_nodes`、`add_canvas_nodes`、`update_canvas_node`、`delete_canvas_nodes`
- `import_canvas_asset`、`generate_canvas_media`

直接调用 REST 时，在请求头中使用 `Authorization: Bearer <agent-control-token>`。如需自行固定令牌或关闭 MCP 自动启动，可在 `.env.local` / MCP 环境中设置：

```ini
CC_CANVAS_AGENT_TOKEN=请使用独立的高强度随机令牌
CC_CANVAS_AGENT_AUTO_START=0
```

Agent 接口的进程级集成测试（包含令牌校验、工程竞态合并、素材上传和真实 MCP 握手）：

```bash
npm run test:agent-control
```

## 配置

可以在页面顶部“设置”里填写并保存，也可以手动创建 `.env.local`，按下面的键名填写：

```ini
YUNWU_API_KEY=你的 Yunwu API Key
VOLCENGINE_ARK_API_KEY=你的火山方舟 API Key
VOLCENGINE_ARK_BASE_URL=https://ark.cn-beijing.volces.com
VOLCENGINE_ACCESS_KEY_ID=你的 Access Key ID
VOLCENGINE_SECRET_ACCESS_KEY=你的 Secret Access Key
VOLCENGINE_ARK_ASSET_PROJECT=default
VOLCENGINE_ARK_ASSET_GROUP_ID=
VOLCENGINE_TOS_BUCKET=本地图入库使用的存储桶
VOLCENGINE_TOS_REGION=cn-beijing
VOLCENGINE_TOS_ENDPOINT=
YUNWU_BASE_URL=https://api.openlux.ai
YUNWU_IMAGE_ENDPOINT=/v1/images/generations
YUNWU_EDIT_ENDPOINT=/v1/images/edits
YUNWU_CHAT_ENDPOINT=/v1/chat/completions
YUNWU_DEFAULT_MODEL=gpt-image-2
YUNWU_ASSISTANT_MODEL=gpt-5.5
YUNWU_MODEL_KEY_GPT_IMAGE_2=
YUNWU_MODEL_KEY_GROK_IMAGE_IMAGE=
YUNWU_MODEL_KEY_GPT_5_5=
YUNWU_MODEL_KEY_GEMINI_3_5_FLASH=
YUNWU_MODEL_KEY_CLAUDE_OPUS_4_8=
YUNWU_MODEL_KEY_DOUBAO_SEED_2_1_TURBO_260628=
YUNWU_MODEL_KEY_GROK_4_3=
YUNWU_MODEL_KEY_DEEPSEEK_V4_PRO=
CC_CANVAS_CACHE_DIR=D:\ccCanvasCache
CC_CANVAS_UPDATE_REPO=1971687396/cc-infinite-canvas
CC_CANVAS_PHOTOSHOP_BRIDGE_ENABLED=0
CC_CANVAS_AGENT_TOKEN=
DREAMINA_CLI_PATH=C:\Users\你的用户名\bin\dreamina.exe
PORT=3000
```

## 版本更新

当前版本为 **v1.1.13**：修复图片下载跳转并覆盖画布的问题，桌面版使用原生保存窗口，并保留 v1.1.12 的云雾国际站配置迁移修复。完整更新内容见 [CHANGELOG.md](CHANGELOG.md)。发布附件仅提供 Windows 安装包。

安装更新后请完全退出并重新打开画布。首次启动会将 `yunwu.ai`、`api.yunwu.ai`、`api.apiplus.org` 的连接迁移至云雾国际站，覆盖全局地址、模型专用连接和旧画布中的节点覆盖地址；接口路径、各设备自己的 Key 以及其他渠道配置保持原样。迁移配置前会在安装目录保留 `.env.local.openlux-backup`；该备份包含本机配置，请勿公开上传。自定义模型名称与 Key 属于各设备的本地设置，不随公开安装包同步。

应用当前版本来自 `package.json`，默认检查 `1971687396/cc-infinite-canvas` 的 GitHub Releases。发布新版本时：

- 更新 `package.json` 的 `version`
- 创建对应 tag，例如 `v0.1.1`
- 在 GitHub Release 中上传新的 `YunwuImageCanvasSetup.exe`
- 用户点击“检查更新”后会看到最新版本并可下载安装包

模型专用 Key 优先级高于平台总 Key；如果某个模型没有填写专用 Key，就会自动回退使用 `YUNWU_API_KEY`。

新版设置页会把任意模型的连接配置和 Key 索引写入 `CC_CANVAS_MODEL_CONNECTIONS_B64` 与 `CC_CANVAS_MODEL_KEYS_B64`。这两个值由应用自动维护，不建议手工编辑；上面的旧版 `YUNWU_*` 配置仍然兼容。

云雾默认 Base URL 为 `https://api.openlux.ai`。其他平台请使用相应供应商提供的地址；迁移仅匹配上述已知旧云雾域名。

## 运行

桌面版直接双击 `YunwuCanvasDesktop.cmd`。桌面端会在 Electron 进程内启动服务并自动选择空闲端口，不依赖 `3000`，也不需要单独打开或保持浏览器页面。

网页版可以使用：

```bash
npm start
```

方舟协议集成冒烟测试：

```bash
npm run test:ark
```

Midjourney Proxy Plus 集成冒烟测试：

```bash
npm run test:midjourney
```

打开 `http://localhost:3000`。

也可以直接双击 `YunwuCanvas.cmd`。启动器会读取 `.env.local` 里的 `PORT`；如果该端口已被占用，会自动选择其他空闲端口并打开浏览器。

## 打包安装

```bash
npm run build:installer
```

安装程序会输出到 `dist/YunwuImageCanvasSetup.exe`。安装时可以自定义安装位置和文件缓存位置，二者都不允许选择磁盘根目录。如果目标电脑没有 Node.js 20+，安装器会联网从 Node.js 官方源下载并安装最新 LTS 版。安装完成后会创建启动快捷方式和卸载程序；卸载时可以选择是否同时删除文件缓存。打包时会排除 `.env.local`、`cache/`、`outputs/` 和 `node_modules/`，不会把本地密钥或工程缓存打进安装包。

## 返回兼容

后端会识别常见图片返回字段：

- URL：`url`、`image_url`、`imageUrl`、`uri`
- Base64：`b64_json`、`base64`、`image_base64`、`imageBase64`、`image`
- 字符串内容：会从 `choices[].message.content` 等文本中提取图片 URL 或 data URL

Base64 图片会保存到本地 `outputs/`，页面会展示并提供下载。
