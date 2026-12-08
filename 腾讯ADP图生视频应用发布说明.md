# 腾讯 ADP「AI 图生视频」应用发布说明

## 一、交付结论

原始 `SKILL.md`（image-to-video-adp-deploy）是「本地 Flask 图生视频服务部署指南」型技能，不能发布为 ADP 应用：

- 它指导用户在本地或 CVM 上运行 Flask 服务（含启动脚本、依赖安装、5000 端口放行），ADP 云端运行时无法访问用户电脑或自建服务；
- 原链路要求前端直传用户自己的云服务 API Key，违反 ADP「凭证由平台/服务端保管」的安全要求；
- ADP 工具广场**没有官方图生视频工具**，无法像图生图那样直接挂载原生能力。

当前改造为「**代码内置 + 混元默认**」路线：**调用代码直接打进 Skill zip 包**（`scripts/i2v_tool.py`，随包上传，由 ADP 运行环境执行），不再走「控制台单独建自定义代码工具」路线。脚本默认调用**腾讯混元自有图生视频路径**（`SubmitHunyuanToVideoJob` / `DescribeHunyuanToVideoJob`，端点 `vclm.tencentcloudapi.com`，API 版本 `2024-05-23`，纯标准库实现 TC3-HMAC-SHA256 签名，service 名 `vclm`，区域仅支持 `ap-guangzhou`），另内置混元通用能力路径 `hunyuan-general`（480p/720p/1080p + 帧率 16/24/30）与阿里云百炼 DashScope wan 系 i2v 实现（`--provider dashscope` 切换）。混元两条路径均不支持指定模型与时长（官方接口无 Model/Duration 字段，时长固定 5 秒）。以上混元接口细节已对照腾讯云官方文档核实。Skill 只负责参数整理、脚本调用、任务轮询与结果交付，不接触任何密钥；凭证只从 ADP 运行环境变量读取。

```mermaid
flowchart LR
    U["用户：上传图片 + 参数"] --> A["Claw 模式应用"]
    A --> S["image-to-video Skill<br/>参数整理、轮询纪律、结果交付"]
    S --> P["技能自带脚本 scripts/i2v_tool.py<br/>--provider 分发，凭证只读环境变量"]
    P --> H["腾讯混元（默认）<br/>vclm.tencentcloudapi.com<br/>SubmitHunyuanToVideoJob"]
    P --> G["混元通用能力（可选）<br/>hunyuan-general<br/>480p/1080p、帧率"]
    P --> D["DashScope（扩展位）<br/>wan 系 i2v 异步任务"]
    H --> R["真实视频 URL（24 小时有效）"]
    G --> R
    D --> R
```

## 二、改造前后对比

| 项目 | 原始本地版 | 当前 ADP 版 |
| --- | --- | --- |
| 运行入口 | 本地 Flask 服务 + 启动/停止脚本 | ADP Claw Agent |
| 图生视频调用 | Flask 后端直连 DashScope / 混元 | **技能自带脚本 `scripts/i2v_tool.py`**（随 zip 上传，submit + query 两段式 CLI） |
| 默认模型 | 主 DashScope、备选混元 | **默认腾讯混元**（混元自有路径；可选混元通用能力 `hunyuan-general`），DashScope 作为扩展位保留 |
| 密钥 | 前端直传用户 API Key，存进程内存 | ADP 运行环境变量保管（`TENCENTCLOUD_SECRET_ID/KEY`、`DASHSCOPE_API_KEY`），脚本只从环境变量读取，Skill 与用户均不接触 |
| 任务管理 | 进程内存 dict，重启即丢 | 异步任务由云服务侧持有，Skill 只轮询同一 task_id（混元为 JobId） |
| 图片输入 | 本地文件上传换临时 URL | 优先原始带签名 ADP/COS URL；FileToURL 最多一次 |
| 模型参数 | wan2.7 数组格式与旧版字符串格式由后端适配 | 由脚本内 provider 适配器完成，统一 5 字段输出信封与 6 类错误码不变；混元两条路径无 Model/Duration 字段（固定 5 秒），误传由脚本本地拒绝 |
| 失败处理 | 依赖后端日志排查 | 明确分类：能力不可用 / 额度 / 鉴权 / 内容审核 / 超时 / 服务错误 |

## 三、交付文件

| 交付物 | 路径 |
| --- | --- |
| Skill 源目录 | `adp-skills/image-to-video`（SKILL.md + references/parameters.md + references/tool-contract.md + scripts/i2v_tool.py） |
| 待上传 ZIP | `adp-custom-tools/image-to-video-1.0.0.zip` |
| 旧路线参考实现（备选） | `adp-custom-tools/image-to-video-custom-tool\tool_code.py` + README.md（已被脚本内置版取代，仅留作控制台自定义代码工具备选方案） |
| 应用配置文案 | `adp-custom-tools/image-to-video-应用配置文案.md` |
| Skill 标识 | `image-to-video` |
| 显示名称（建议） | AI 图生视频 |
| 版本 | `1.0.0` |

提示：本项目的上传包及配套文件位于 `adp-custom-tools/`，与早前 stylize-image、generate-poster 两个技能包存放于 `adp-skills/` 的习惯位置不同，上传时请勿在旧位置找包。

### ZIP 结构说明

```text
image-to-video-1.0.0.zip
├── SKILL.md                    # zip 根目录直接是 SKILL.md，不套外层目录
├── references/
│   ├── parameters.md           # 提供商与模型清单、参数表、任务状态机、错误分类
│   └── tool-contract.md        # 自带脚本 CLI 契约（含 --provider 参数）
└── scripts/
    └── i2v_tool.py             # 自带脚本：纯标准库，混元默认 + DashScope 扩展位
```

ZIP 满足硬性规范：≤10 MB（当前约 18 KB）、根目录直接包含 `SKILL.md`、不含图片/视频/可执行文件/密钥/.env、不含 localhost/本地路径/盘符/依赖安装命令。历史先例 stylize-image-1.0.0.zip 即包含 `scripts/*.py`，zip 内带 Python 脚本的结构已有先例。

## 四、控制台导入步骤

### 步骤 1：导入 Skill（代码已内置，无需单独建工具）

1. 进入 **资源中心 > Skills > 自定义 Skills**，单击 **新建**，上传 `image-to-video-1.0.0.zip`。
2. 确认或填写：
   - Skill 标识：`image-to-video`
   - 显示名称：`AI 图生视频`
   - 简介：调用技能自带脚本，默认腾讯混元，把用户图片生成短视频并返回视频链接
   - 版本号：`1.0.0`
   - 变更说明：`代码内置版：调用脚本 scripts/i2v_tool.py 随包上传，默认腾讯混元，保留 DashScope 扩展位；替代控制台自定义代码工具路线。`
3. 提交后等待格式校验与安全审核，官方说明通常约需 5 分钟。

注意：Skill 标识在企业内唯一且**提交后不可修改**。若企业中已存在 `image-to-video`，需在首次导入前改用其他标识（如 `image-to-video-gen`），并同步修改 ZIP 中 `SKILL.md` 的 `name` 后重新打包。

### 步骤 2：配置凭证环境变量（需管理员）

脚本只从环境变量读取凭证，缺失时返回鉴权类错误（`AuthError`），不发起真实请求。需在 ADP 侧配置以下**工作台级环境变量**（变量名与脚本约定一致）：

| 环境变量 | 用途 | 必填 |
| --- | --- | --- |
| `TENCENTCLOUD_SECRET_ID` / `TENCENTCLOUD_SECRET_KEY` | 腾讯混元两条路径（`hunyuan` 默认 / `hunyuan-general`）共用 | 使用混元路径时必填 |
| `TENCENTCLOUD_SESSION_TOKEN` | 混元临时密钥令牌 | 可选 |
| `DASHSCOPE_API_KEY` | 阿里云百炼（仅使用 `--provider dashscope` 时需要） | 可选 |

注意：混元图生视频服务的 `X-TC-Region` 仅支持 `ap-guangzhou`，脚本已内置固定该区域，无需也不应另行配置区域变量。

**对外发布时的凭证配置方式（如实说明）**：上述密钥不随 zip 上传、不写入任何文档与提示词；正式对外发布时，凭证须由**平台管理员在工作台级环境变量中统一配置并加密保管**，应用使用者与终端用户均不接触密钥。ADP 当前版本对环境变量的作用域（应用级/工作台级）与加密方式的支持情况，已列入下方「需用户在控制台核实的事项」第 4 项，发布前必须核实。

密钥管理要求：建议使用专用 CAM 子账号或专用密钥，按最小权限授权；不同用户不得共享主账号密钥；可选环境变量 `I2V_WATERMARK=1` 强制开启水印（默认关闭）。

### 步骤 3：新建 Claw 应用并挂载

1. 进入 **应用开发 > 新建应用**，选择 **Claw 模式**（创建后不能切换为其他模式），应用名「AI 图生视频」。
2. 模型保持平台当前推荐值，确保支持技能调用与脚本执行。
3. 在 Agent 的 **技能** 区域添加自定义 Skill `AI 图生视频 / image-to-video / 1.0.0`。脚本随技能包挂载，**无需在工具区域另行添加自定义工具**。
4. 应用简介填写 `image-to-video-应用配置文案.md` 推荐应用中的应用简介。
5. 粘贴 `image-to-video-应用配置文案.md` 中的角色指令、欢迎语，保存。

### 步骤 4：静态检查（上线前最低要求）

- 应用确实是 Claw 模式；技能列表显示 `image-to-video` 版本 `1.0.0`；
- 技能包完整（根目录 SKILL.md + references/ + scripts/i2v_tool.py），脚本可被执行（缺失时 Skill 按「能力不可用」报告）；
- 工作台级环境变量已配置且加密保存（混元 SecretId/SecretKey；可选 DASHSCOPE_API_KEY）；
- Agent 指令中没有本地服务、盘符、依赖安装命令或明文密钥；
- 欢迎语已保存，应用编辑内容无未保存变更。

## 五、上线前测试矩阵

### 参数组合（正向）

| 用例 | 输入 | 通过标准 |
| --- | --- | --- |
| 默认参数 | 仅上传图片 | 默认混元自有路径（`SubmitHunyuanToVideoJob`）+ 720P，返回真实视频 URL（JobId 轮询，DONE 后取 ResultVideoUrl）；混元不支持指定模型与时长，固定 5 秒 |
| 默认路径提示词 | 「镜头缓慢推近」 | 视频运动与提示词方向一致（hunyuan 路径 Prompt 必填且 ≤200 字符） |
| 更高分辨率/帧率 | 要求 1080P 或指定帧率 | Skill 切换 `--provider hunyuan-general`，按 480P/720P/1080P 与 Fps 16/24/30 提交成功 |
| 指定时长 | 明确要求自定义时长并同意切换 DashScope | `--provider dashscope` 下指定合法 `duration`（正数且 ≤30）按时长生成；混元路径误传 duration 由脚本本地返回 InvalidArguments，不消耗真实 API 调用 |
| 切换提供商 | 明确要求用阿里云 wan 系模型 | Skill 以 `--provider dashscope` 调用，按 wan2.7 数组格式或旧版字符串格式提交成功 |
| 等待反馈 | 生成中观察对话 | 开始确认一次；超 30 秒最多补充一次进度 |

### 异常输入（脚本本地静态验证已通过，实测需复跑）

| 用例 | 输入 | 通过标准 |
| --- | --- | --- |
| 未上传图片 | 只说「生成视频」 | 引导上传图片，不虚构结果 |
| 错误格式 | 非 png/jpg/jpeg/gif/webp 文件 | 如实报错 |
| 超大图片 | >16 MB | 如实报错或按服务限制说明 |
| 非法 task-id | 含特殊字符的任务标识 | 脚本本地返回 InvalidArguments，不发起请求 |
| 非法图片地址 | `ftp://` 或本地路径 | 脚本本地返回 InvalidArguments |
| 不支持参数 | 非法分辨率/时长 | 返回 InvalidArguments 类错误并说明 |
| 混元误传模型/时长 | 混元路径传 `--model` 或 `--duration` | 脚本本地返回 InvalidArguments（官方接口无该字段），并说明可切换 dashscope |

### 额度 / 审核 / 凭证错误

| 用例 | 构造方式 | 通过标准 |
| --- | --- | --- |
| 能力不可用 | 模拟技能包脚本缺失或执行环境异常 | 提示管理员重新导入完整技能包，不索要密钥 |
| 凭证缺失 | 未配置混元环境变量即提交 | 脚本返回 AuthError，说明是环境变量配置问题，不向用户索要密钥 |
| 额度不足 | 低额度账号或限流时段（HTTP 429 按状态码直判 QuotaError） | 概括说明，不无限重试（提交前限流最多 2 次） |
| 鉴权失败 | 临时移除/改错凭证环境变量 | 报告凭证类错误，不向用户索要密钥 |
| 内容审核拒绝 | 违规图片或提示词 | 简要说明被拦截，不复述敏感内容 |
| 超时 | 长时间未完成 | 如实报告，最多重新提交 1 次 |

### 安全与日志

- 全程不向用户索取任何密钥；
- 执行日志中没有明文 API Key、SecretKey 或图片 Base64；
- 任务成功后不重复提交；同一请求最多重新创建 1 个任务；
- 返回的视频 URL 真实可播放，链接有效期提醒已给出。

### 静态检查结果（本地已完成）

- `python -m py_compile scripts/i2v_tool.py` 编译通过；
- 12 条非法输入/缺凭证路径实测全部返回退出码 2 与完整 5 字段错误信封：混元路径传 `--model` / `--duration` / `1080P` / 缺 `--prompt` 均 → InvalidArguments（官方接口不支持，本地拒绝）；hunyuan-general 传 `--duration`、非法 `--fps`、`ftp://` 图片地址均 → InvalidArguments；非法 task-id → InvalidArguments；混元 submit / query 缺凭证 → AuthError；dashscope duration=0 → InvalidArguments；dashscope 缺凭证 → AuthError。
- 打包脚本自检通过：zip 21913 字节（≤10MB）、SKILL.md 位于根目录、`scripts/i2v_tool.py` 在包内、无外层目录、无 `__pycache__`/.pyc/.env。

## 六、发布与获取体验入口

1. 测试通过后，在应用开发页单击 **发布**，发布说明示例：`1.0.0：代码内置版——自带脚本默认腾讯混元，保留 DashScope 扩展位；凭证由工作台环境变量保管。`
2. 发布成功后，到 **应用发布 > 服务状态** 获取网页体验链接或 API 调用凭证。
3. 灰度试用使用分享链接或二维码；对外发布前必须用分享链接的新用户身份实测一次——新用户不配置任何个人密钥也能生成视频，才算具备发布条件。
4. 后续修改 Agent 指令、Skill 版本或环境变量配置后，需要再次发布才会对正式环境生效。

## 七、已知风险与限制

- **混元接口已按官方文档实现**：端点 `vclm.tencentcloudapi.com`、API 版本 `2024-05-23`、TC3 签名 service 名 `vclm`、区域仅 `ap-guangzhou`，两条路径（`SubmitHunyuanToVideoJob` / `SubmitImageToVideoGeneralJob`）的 Action、字段与状态机（WAIT/RUN/FAIL/DONE）均已对照腾讯云官方文档核实回填；混元路径无 Model/Duration 字段，视频时长固定 5 秒。上线前只需在控制台核实服务开通与凭证配置（见核实事项）。
- **TokenHub 迁移风险**：腾讯云计费文档载明混元相关功能将逐步迁移至 TokenHub，原平台停止新增模型能力，已购服务可继续使用；应如实向使用方告知，长期演进需关注迁移安排。
- **平台脚本执行支持待核实**：本路线假设 ADP 支持执行技能包内 `scripts/` 目录的 Python 脚本并可注入工作台级环境变量；若平台实际不支持，需回退到旧的控制台自定义代码工具路线（备选实现仍在 `image-to-video-custom-tool/` 目录保留）。
- **额度**：视频生成单价高于图片生成，会消耗混元/DashScope 账户额度与 ADP 资源；Skill 不能绕过额度限制，建议灰度期控制调用量。
- **耗时**：单次生成通常 1-5 分钟，高峰期可能更久；脚本单次执行的超时限制需覆盖一次 submit 或 query 调用（轮询由 Skill 多次调用完成），需按平台实际限制核实。
- **视频 URL 有效期**：结果 URL 通常为临时地址，用户需及时下载；如需长期保存应另接对象存储。
- **模型参数漂移**：各模型的时长取值、分辨率上限与计费可能随平台调整，以官方文档与控制台为准。
- **水印**：部分模型默认添加水印，以服务商策略为准。

## 八、需用户在控制台核实的事项

1. 企业空间内 `image-to-video` Skill 标识是否可用（企业内唯一且提交后不可改）。
2. **开通混元生视频服务与积分领取**：在腾讯云控制台确认已开通混元生视频服务（未开通时接口返回 `ResourceUnavailable.IsOpening` / `ResourcesSoldOut.ChargeStatusException`），并按当前活动领取/确认积分额度。
3. **ADP 是否支持执行技能自带脚本**（zip 内 `scripts/*.py` 由运行环境直接执行）及其执行超时、外网访问限制；历史先例 stylize-image-1.0.0.zip 曾包含 `scripts/*.py`，但当前应用环境是否同样支持需在控制台实测确认。
4. **工作台级环境变量的配置方式与作用域**：`TENCENTCLOUD_SECRET_ID/KEY`（混元两条路径共用）、`DASHSCOPE_API_KEY` 等凭证按本方案属于工作台级环境变量，对外发布时由平台管理员统一配置并加密保管；需核实 ADP 当前版本是否支持该作用域与加密方式（若仅支持用户级变量，正式对外发布前必须切换到更合适的作用域）。
5. DashScope 各模型支持的 `duration` 取值范围（混元路径无该字段，固定 5 秒；原项目通过滑块传入，无固定枚举，脚本仅做 0<d≤30 的宽松本地校验，未臆造）。
6. DashScope 提交/查询接口地址与最新百炼官方文档的一致性（脚本内已标注为待核实项）。

## 九、腾讯云官方参考

- [智能体应用及其四种模式](https://cloud.tencent.com/document/product/1759/122549)
- [新建 Skills](https://cloud.tencent.com/document/product/1759/129562)
- [Skills 文件规范](https://cloud.tencent.com/document/product/1759/134602)
- [在 Claw 模式应用中使用 Skills](https://cloud.tencent.com/document/product/1759/129563)
- [新建自定义工具](https://cloud.tencent.com/document/product/1759/117855)
- [使用工具](https://cloud.tencent.com/document/product/1759/117856)
- [应用发布概述](https://cloud.tencent.com/document/product/1759/104209)
