# 腾讯 ADP「AI Visual Co-Pilot」1.2.0 发布说明

## 交付资产

- Skill 源目录：`adp-skills/visual-copilot`
- 上传包：`adp-skills/visual-copilot-1.2.0.zip`
- 上传包 SHA-256：`0054418CF06F0C3B02CF94D3E8BB32F59F3B45BD9C1974D1D1045699BC3C5007`
- 本地工作台：`ai-visual-copilot`

ZIP 根目录直接包含 `SKILL.md`，运行规则、工具契约、联调用例与无密钥 OpenAPI 字段基线位于 `references/`。包内没有图片、二进制、密钥、本地路径配置或嵌套 ZIP。

## 1.2.0 的关键修正

1. Token Plan 的 `wan2.7-image` 已按官方多模态端点真实跑通；旧 `/apps/anthropic` 配置会在后端归一到 `/api/v1/services/aigc/multimodal-generation/generation`。
2. 新增 `wan2.7` 云端交互式框选编辑引擎，传入私有底图 Base64、绝对像素 `bbox_list`，实际执行结果通过 `execution.engine` 披露。
3. 新增 `/api/v1/adp/*` JSON Tool 适配层、隐藏请求头认证、绝对公网图片 URL 转换，以及 `references/adp-plugin-openapi.yaml` 注册基线。
4. 结果下载只允许运维配置的精确 HTTPS 主机；支持企业代理把可信 OSS 映射到 `198.18.0.0/15`，不会关闭其他域名的 SSRF 私网拦截。
5. 融合羽化改为 Mask 内部距离场，Mask 外 alpha 恒为 0；新增像素级回归测试。
6. 明确云端编辑的素材授权边界：宿主当前图按产品既有授权处理，任意第三方 URL、本地文件或授权不明素材需先确认处理权。

## 1.1.0 的关键修正（保留）

1. 不再把 Skill 自身描述为 AnyText、LaMa、FLUX 或版本存储引擎。
2. 增加真实工具能力矩阵：只有工具支持原图 + Mask/ROI 时才执行局部修改。
3. 明确文生图工具不能冒充局部 Inpainting，普通生图不能冒充无乱码文字引擎。
4. 增加 Visual Co-Pilot Tool 契约、错误分类、回退披露、分支版本规则和十项最小联调用例。
5. 使用渐进披露结构：入口文件只保留决策规则，运行时、接口和测试细节按需读取。

## 推荐 ADP 架构

```text
用户 / Visual Co-Pilot Canvas
        ↓ 当前图、父版本、ROI/Mask、指令
ADP Claw Agent + visual-copilot Skill
        ↓ 结构化 Tool 调用
ADP 自定义 Plugin/Tool（认证配置在平台）
        ↓ 公网 HTTPS
Visual Co-Pilot API + 模型/ComfyUI + 版本库/对象存储
        ↓ 新版本、图片 URL、实际引擎、警告
ADP Agent / Canvas 展示与 Diff Slider
```

Skill 不能访问开发电脑的 `localhost`。本地服务必须先部署到公网 HTTPS；密钥放在服务端密钥管理或 ADP Tool 认证中，不放进 Skill、Agent 提示词或最终用户输入。

## 控制台配置

1. 新建或打开 Claw 模式应用。
2. 在资源中心上传 `visual-copilot-1.2.0.zip`：
   - 标识：`visual-copilot`
   - 版本：`1.2.0`
   - 说明：`增加 Wan 2.7 真实框选编辑、ADP JSON Tool 适配器、精确 CDN 白名单与严格 Mask 边界。`
3. 将 Skill 添加到目标 Agent。
4. 显式绑定具备相应能力的 Tool：
   - 首版生图至少需要文生图工具；
   - 精确改字、消除和局部替换需要输入图像 + Mask/ROI 的编辑工具；
   - 对接本项目时注册 `references/adp-plugin-openapi.yaml` 中的 `visual_generate`、`visual_edit`、`visual_history`、`visual_engines` 四个业务 Tool。
5. 认证信息在 Plugin/Tool 配置中维护，不作为 Agent 可见参数。
   - 后端配置 `ADP_TOOL_TOKEN` 与 HTTPS `PUBLIC_BASE_URL`；
   - 使用画笔 Mask 时，把 ADP 文件服务的精确主机配置到 `ADP_MASK_ALLOWED_HOSTS`；
   - ADP Plugin 将 Token 隐藏注入 `X-Visual-Copilot-Token`；
   - 先把 OpenAPI `servers[0].url` 替换为实际公网域名。
6. 保存、调试并重新发布；未重新发布的修改不会进入正式环境。

## 建议主 Agent 指令

```text
你是 AI Visual Co-Pilot，负责根据当前图像、空间选区和自然语言批注完成可验证的多轮视觉修改。

涉及圈选、画笔 Mask、图钉、改字、物体消除、局部替换、全局重构、版本回退或前后对比时，使用 visual-copilot Skill。

只调用当前 Agent 实际绑定且 Schema 能满足请求的工具。没有原图 + Mask/ROI 编辑能力时，不得把文生图结果说成局部修改；没有确定性文字能力时，不得承诺文字无乱码。工具未返回真实图片时不得声称完成，不得虚构版本、引擎或链接。

不调用 localhost，不把 API Key 写入对话。新编辑必须继承真实 parent_version_id；回退后从旧节点创建分支。向用户展示工具返回的实际引擎、fallback 和 warnings。
```

## 发布前最小测试

按 Skill 内 `references/smoke-tests.md` 执行。必须至少通过：

- 只有文生图工具时拒绝冒充局部消除；
- 矩形与画笔 Mask 分别返回 `mask_source=bbox/brush`；
- 显式选择未配置的 ComfyUI 返回不可用，而不是假装成功；
- `auto` 落到本地预览时显示 `is_fallback=true` 和警告；
- 从 v1 回退后编辑产生以 v1 为父节点的新分支；
- 停用 Tool 后不虚构图片或版本。
- `wan2.7 available=true` 时，用已授权测试图验证 `engine=wan2.7` 且父版本正确；
- 对结果做像素差分，确认原始 Mask 外像素不变；
- 确认 Tool 返回的图片与 Diff URL 均为绝对 HTTPS URL。

## 当前生产化边界

本地后端已具备 Mask 解码、Unicode 路径读写、显式回退、可插拔 Inpainting 和单机 JSON 版本持久化，但上线 ADP 前仍需补齐：

- 公网 HTTPS 与服务端认证；
- 数据库/对象存储和多租户隔离；
- 多进程并发与幂等；
- 长耗时模型任务队列和状态查询；
- 访问日志、限流、费用控制和内容安全策略；
- 轮换已经出现在历史材料中的旧 API Key。

## 官方参考

- [Skills 文件规范](https://cloud.tencent.com/document/product/1759/134602)
- [新建 Skills](https://cloud.tencent.com/document/product/1759/129562)
- [智能体应用及其四种模式](https://cloud.tencent.com/document/product/1759/122549)
- [Claw 模式 API 概览](https://cloud.tencent.com/document/product/1759/133868)
