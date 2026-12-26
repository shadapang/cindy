# Agent2API 统一模型网关最终部署报告（ORDER-20261226-01-FINAL）

> 执行日期：2026-12-26 ｜ 执行角色：本任务唯一执行者（L2）｜ 机器：Redmi（Windows 11 Home China）
> 配套机器可读终态：同目录 `agent2api-final-deployment-state.json`
> 原始证据目录：同目录 `agent2api-evidence/`（stage0-state / pool-tests / dual-entry-tests / model-chat-tests / special-protocol-tests / image-tests / error-handling-tests / failover-tests / agnes-tests / session-cache-evidence / upstream-metadata-20261226 / final-verification，共 12 个 JSON）
> 所有密钥全程脱敏；本报告不含任何密钥明文。

---

## 1. 任务完成情况

**结论：已完成 ORDER-20261226-01-FINAL 全部阶段（0~6）与四项交付物**，并按 L1 2026-12-26 中途下达的命名口径变更执行收口（主力池对外统一名 `deepseek-v4.1-flash`，保留 `ds-4.1` 兼容入口，同一三成员 1214 池；OpenDesign 旧 `deepseek-v4.1-flash` 彻底移除）。

| 交付物 | 落点 | 状态 |
|---|---|---|
| 最终部署报告 + 终态 JSON | `…\workspace\documents\agent2api-final-deployment-20261226.md`、`agent2api-final-deployment-state.json` | ✅ |
| 官方来源与参数档案 | `E:\LLM-Vault\method-Agent2API-统一网关与官方来源登记.md` | ✅ |
| 机器可读登记表（无密钥） | `E:\LLM-Vault\method-Agent2API-provider-registry.json` | ✅ |
| 原统一配置指南引用 | `E:\LLM-Vault\method-技术-渠道与模型统一配置指南.md` 文首新增 1 条引用（保持 LF；改前备份 `.bak-20261226-pre-agent2api`） | ✅ |
| 阶段 1 备份 | `D:\backup\agent2api-20261226-pre-order-final` | ✅ |
| 证据集 | `…\workspace\documents\agent2api-evidence\`（12 个 JSON，含 `session-cache-evidence.json`） | ✅ |

**关键数字**：6 个独立 Provider / 6 个独立账号；15 个模型登记（含 2 个隐藏/禁用项：TokenRhythm DS 1214 原始 ID disabled + OpenCode 上游真名）；`/v1/models` 16 项（含 3 个路由组入口名：`ds-4.1`、`deepseek-v4.1-flash`、`ds-4.1-1214`）；2 个路由组（成员完全相同）；1 把 Gateway Key（main-pool）；监听 `127.0.0.1:3065`。

---

## 2. 最终版本与程序路径

| 项 | 实读值 |
|---|---|
| Agent2API 版本 | **v3.7.5**（kv `installedUpdateVersion="3.7.5"`；安装包 sha256 证据 `agent2api-evidence/agent2api-v3.7.5-windows-amd64.zip.sha256`） |
| 程序目录 / exe | `D:\apps\Agent2API` / `D:\apps\Agent2API\agent2api-server.exe`（46,248,448 字节） |
| 数据目录 | `D:\data\Agent2API`（`agent2api.db`+WAL、`logs\server.log`、`admin-credentials.txt`、`gateway-key.txt`、`account.key`、`debug\`） |
| Windows 服务 | 名称 `Agent2API`（显示名「Agent2API 网关」），`STATE=RUNNING`，`START_TYPE=AUTO_START`，`LocalSystem`，`binPath="D:\apps\Agent2API\agent2api-server.exe" --service` |
| 监听 | **`127.0.0.1:3065 LISTENING`**（阶段 0 实读为 `0.0.0.0:3065`；阶段 5 通过服务环境 `AGENT2API_HOST=127.0.0.1` 收口并重启验证，回滚改回 `0.0.0.0` 即可） |
| API / 健康 | `http://127.0.0.1:3065/v1` ｜ `/health` 200 `{"status":"ok"}` |
| 管理面板 | `http://127.0.0.1:3065/`（admin + ALTCHA；凭据仅存受限文件） |
| Gateway Key | 1 把 `main-pool`（id `k1a2b0da9ecb0`，masked `sk-a2a...6043`，`allowedModels=[]` 不限制） |
| 超时 | headers 300s / body 300s / connect 30s / streamIdle 300s（未改） |
| 熔断/路由 | breaker 开（5 失败 / 60s / 成功 2 次恢复）；`routingFailoverBackoff=true`、`routingSink=true`；错误策略 `configured=false`（官方默认：429→`switch_account`；408/500/502/503/504→`retry_then_switch`；超时/断连→502 `upstream_submission_unconfirmed` 硬停） |

---

## 3. Provider 和账号列表（6 个独立 Provider / 6 个独立账号）

| # | Provider（id） | 账号（id） | 凭证变量名（值只在 vault） | 实际 Base URL | 协议 |
|---|---|---|---|---|---|
| 1 | OpenCode Go 2（`custom-d94bfd780dac`） | `custom-acct-3ab7d2c31d70` | `OPENCODE_GO_API_KEY_2` | `https://opencode.ai/zen/go/v1` | chat_completions（`presetKey=opencode-go`，自动补 `x-opencode-session`） |
| 2 | OpenCode Go 1（`custom-52c7e053773d`） | `custom-acct-e2f2a181d21b` | `OPENCODE_GO_API_KEY` | `https://opencode.ai/zen/go/v1` | 同上 |
| 3 | OpenDesign Go（`custom-cf612dfc9550`） | `custom-acct-c5d40c45dd4a` | `OPENDESIGN_API_KEY` | `https://amr-link.open-design.ai/v1` | chat_completions |
| 4 | TokenRhythm（`custom-20b49112bd27`，本次新建） | `custom-acct-e29822ce7a5c` | `TOKEN_RHYTHM_2707_API_KEY`（禁用 `_8759`/`_YINYI`） | `https://tokenrhythm.studio/v1` | chat_completions + 模型级覆盖：`NeoHorse-Jev-4B`=systemone、`bge-m3`=embeddings、`qwen-image-2.0`/`wan2.7-image`=images |
| 5 | Agnes AI International（`custom-ec228a8a73b0`，本次新建） | `custom-acct-dae064796909` | `AGNES_INTL_TP_API_KEY` | `https://apihub.agnes-ai.cn/v1`（国际版备线；官方 `.com` 见 §8/§13） | chat_completions |
| 6 | Xiaomi MiMo Token Plan（`custom-d5453231157d`，本次新建） | `custom-acct-70c7f325b4a2` | `XIAOMI_API_KEY` | `https://token-plan-cn.xiaomimimo.com/v1` | chat_completions |

每个账号凭证独立保存在 `accounts` 表 `data` 字段（`enc1:` 加密，由 `account.key` 解密）；`hasApiKey=true`，全部 `enabled=true`。阶段 0 原为 3 Provider / 3 账号；新增 3 个 Provider 均先建后测。

---

## 4. 模型列表（网关登记与对外名）

| Provider | 上游模型 ID | 网关对外名 / 别名 | 协议 | 登记状态 | 实测状态 |
|---|---|---|---|---|---|
| OpenCode Go 2 / Go 1 | `deepseek-v4.1-flash`（官方元数据 name=**DeepSeek V4.1 Flash 1214**，canonical_id `deepseek/deepseek-v4.1-flash-1214`） | `deepseek-v4.1-flash`（路由组精确别名，同 `ds-4.1` 池） | Chat | enabled ×2 | PASS |
| OpenDesign Go | `deepseek-v4.1-flash-1214` | `deepseek-v4.1-flash-1214`（直连）；同时为 `ds-4.1` / `deepseek-v4.1-flash` 池成员 | Chat | enabled | PASS |
| OpenDesign Go | `deepseek-v4.1-flash-eco` | `deepseek-v4.1-flash-eco` | Chat | enabled | PASS |
| OpenDesign Go | `kimi-k3.2-flash` | `kimi-k3.2-flash` | Chat | enabled | PASS |
| OpenDesign Go | `kimi-k3.2-flash-eco` | `kimi-k3.2-flash-eco` | Chat | enabled | PASS |
| OpenDesign Go | ~~`deepseek-v4.1-flash`~~ | — | — | **已彻底移除，无映射** | 不得重建 |
| TokenRhythm | `neohorse-1.6-flash` | `neohorse-1.6-flash` | Chat | enabled | PASS |
| TokenRhythm | `deepseek-v4.1-flash-1214` | **`tr-ds-4.1-1214`**（mapping alias；原始 ID 登记但 `enabled=false`） | Chat | alias enabled | PASS |
| TokenRhythm | `NeoHorse-Jev-4B` | `NeoHorse-Jev-4B`（大小写保留） | Decision（systemone） | enabled | PASS |
| TokenRhythm | `bge-m3` | `bge-m3` | Embedding | enabled | PASS |
| TokenRhythm | `qwen-image-2.0` | `qwen-image-2.0` | Image | enabled | PASS |
| TokenRhythm | `wan2.7-image` | `wan2.7-image` | Image | enabled | PASS |
| Agnes AI International | `agnes-3.0-flash` | `agnes-3.0-flash` | Chat | enabled | PASS |
| Xiaomi MiMo Token Plan | `mimo-v2.6-flash` | `mimo-v2.6-flash` | Chat | enabled | PASS |
| Xiaomi MiMo Token Plan | `mimo-v2.6-pro` | `mimo-v2.6-pro` | Chat | enabled | PASS |

**命名口径（L1 变更已执行）**：对外 `deepseek-v4.1-flash` = 1214 三账号主力池别名；OpenCode 上游 API id 就是 `deepseek-v4.1-flash`（官方元数据即 1214），OpenDesign 上是 `deepseek-v4.1-flash-1214`；OpenCode 不再挂 1214 mapping（已清除）；旧 OpenDesign `deepseek-v4.1-flash` 已彻底移除。TokenRhythm DS 1214 仍独立 `tr-ds-4.1-1214` 不进主力池；Eco 两模型独立不混池。

---

## 5. 路由组成员与实际策略

| 路由组 | 对外名 | 成员（Provider → 上游真名） | 策略 |
|---|---|---|---|
| `ds-4.1`（id/model=`ds-4.1`）+ matcher `exact: deepseek-v4.1-flash` | `ds-4.1`（主名）与 `deepseek-v4.1-flash`（精确别名，同一组同一池） | ① `ds41-opencode-go-2`：OpenCode Go 2 → `deepseek-v4.1-flash`<br>② `ds41-opencode-go-1`：OpenCode Go 1 → `deepseek-v4.1-flash`<br>③ `ds41-opendesign-go`：OpenDesign Go → `deepseek-v4.1-flash-1214` | `strategy=rotate`、`sticky=session`、`priority=sticky` |
| `ds-4.1-1214`（可选显式入口） | `ds-4.1-1214` | 同上三成员（相同 provider/account/model） | 同上 |

- 每个成员只绑自己的账号（`accounts=[各自 acct id]`），组内不跨账号混用；不混入其他模型家族。
- **轮询实测**（`pool-tests.json`）：6 条不同首句请求 → OpenCode Go 2 ×2 / OpenCode Go 1 ×2 / OpenDesign Go ×2，全部 200 content=`OK`；OpenCode 行 `upstream_model=deepseek-v4.1-flash`，OpenDesign 行 `upstream_model=deepseek-v4.1-flash-1214`。
- **双入口实测**（`dual-entry-tests.json`）：`deepseek-v4.1-flash` 与 `ds-4.1` 各发 3 条不同会话 → 均覆盖三账号（各 1 次）且全 200；同首条消息二次请求均 `stickyHit=true` 命中同一账号。响应 `model` 字段均回显 `ds-4.1`（Agent2API 路由组行为）。
- **OpenCode `x-opencode-session`**：上游强制要求（缺头/空头 → 400 `MissingSessionID`，两账号新旧端点均实测）；网关对其 `baseUrl` 逐字匹配 `https://opencode.ai/zen/go/v1` 时自动补该头（v3.7.5 源码 `emulation::apply_go_headers`，会话 id 由首条 user 消息 SHA-256 派生 `ses_<12hex><14base62>`，低 12 位 0xFFE；同会话稳定、不同会话独立）；经网关真实请求全部 200。**补测上游缓存实证（`session-cache-evidence.json`，2026-12-26）**：约 2991 prompt tokens 的同一首句长对话连续请求两次——OpenCode Go 1：r1 `cached_tokens=0` → r2 `cached_tokens=2816`，同账号、`stickyHit=true`、`sessionId` 相同；OpenCode Go 2：同样 0→2816；OpenDesign Go：0→2944；换不同首句 → 新 `sessionId`、命中另一账号、缓存从 0 起。证明稳定会话头确实送达上游并产生会话亲和缓存，不同会话独立。`debugMode` 抓包本次未落 `debug_traffic`（0 条），头部原值未存档，见 §13。
- **单成员成功实证**：OpenCode Go 2 200（2.95s，`OK`）、OpenCode Go 1 200（1.36s，`OK`）、OpenDesign Go 200（1.61s，`OK`，上游 `deepseek-v4.1-flash-1214`）；OpenCode 直连两账号各自 200。
- **Tool Calling / SSE / 显式入口**：`tools=[get_weather]` → 200 `finish_reason=tool_calls`，`tool_calls=[{function:{name:"get_weather",arguments:"{\"city\": \"北京\"}"}}]`；SSE 200 27 个 data 事件 + `[DONE]`，拼接内容 `123456`（命中 OpenDesign Go）；`ds-4.1-1214` 200（OpenCode Go 2，响应 `model=ds-4.1-1214`）。
- **429 立即换号**（临时桩实测，`failover-tests.json`）：临时组 `stub-429-test`（429 桩 + OpenCode Go 1）→ HTTP 200 由 OpenCode Go 1 返回；`attempts=2`，链 `[("TEST-Stub-429",429,errorPolicy.action="switch_account"), ("OpenCode Go 1",200)]`（429 不重试该账号，立即换号）；测后临时组/Provider 已删除。
- **未确认提交硬停**（临时桩实测）：临时组 `stub-reset-test`（收到请求即断连的桩 + OpenCode Go 1）→ HTTP 502 `{"error":{"code":"upstream_submission_unconfirmed","message":"…connection closed before message completed"}}`；`attempts=1`，仅命中 `TEST-Stub-Reset`，**未换号**到健康 OpenCode Go 1；测后清理。
- **熔断/冷却**未改默认；Agnes 因 .com 超时进入过账号冷却，切换 `.cn` 后经面板 `POST /api/accounts/{id}/rate-limits/clear` 清除限流标记（cleared=1），随后 200。

---

## 6. Chat、Image、Decision、Embedding 各自支持情况

| 能力 | 网关端点 | v3.7.5 支持与接入 | 真实执行证据 | 结论 |
|---|---|---|---|---|
| **Chat** | `POST /v1/chat/completions`（+ `/v1/messages`、`/v1/responses` 内置） | 全部 Chat 模型（主力池 3 成员 + OpenDesign 4 + TokenRhythm 2 + Agnes 1 + MiMo 2） | 主力池轮询/粘性/Tool/SSE 全 PASS；8 个独立 Chat 模型非流式/SSE/Tool/多轮全 200（`model-chat-tests.json`） | **PASS** |
| **Image** | `POST /v1/images/generations`、`POST /v1/images/edits` | TokenRhythm `qwen-image-2.0`、`wan2.7-image` 模型级 `protocol="images"`（自定义 Provider 图片转发分支）；`/v1/models` 标 `kind=image`、`supports_image_generation/editing=true`；Chat 路径调用 → 400 `image_generation_required` | 各一次真实生图 200：`qwen-image-2.0` 7.47s，`data[0].b64_json` 长 1,690,284（PNG 头 `iVBORw0KGgo…`）；`wan2.7-image` 15.62s，长 2,225,276（PNG 头）；顶层 keys=`created,data,output_format`；`/v1/images/edits` 缺参考图 → 400「图片编辑需要 1 到 16 张参考图」（路由存在） | **PASS（生图）**；编辑未付费验收（见 §13） |
| **Embedding** | `POST /v1/embeddings` | TokenRhythm `bge-m3` 模型级 `protocol="embeddings"`，独立转发分支（非 chat 伪装）；`/v1/models` 标 `kind=embedding`；Chat 路径调用 → 400 `embedding_endpoint_required` | 单条 200：`data` n=1、`embedding` 1024 维、元素类型 `float`、`usage.prompt_tokens=6`；批量 2 条 200：2×1024 维、`prompt_tokens=10`；`DB client_protocol=upstream_protocol="embeddings"` | **PASS** |
| **Decision** | `POST /v1/systemone`（网关）；`/v1/decisions` 存在但上游 `/v1/decisions` 404 | TokenRhythm `NeoHorse-Jev-4B` 模型级 `protocol="systemone"`（官方兼容接口路径 `{base}/systemone`）；`/v1/models` 标 `kind=decision`；Chat 路径调用 → 400 `decision_endpoint_required` | 网关 `/v1/systemone` 200 返回 `{answers:{action:{choice:"stop",probabilities:{stop:0.99694,go:0.00306}}, stop:{noul:0.9895584583282471}}, extensions:{…decision_seconds:0.08298…}, model:"NeoHorse-Jev-4B", usage}`；DB `client_protocol=upstream_protocol="systemone"`、`upstream_model="NeoHorse-Jev-4B"`；官方 `POST /v1/decision` 直连 200（`answers.stop.noul=0.9895584583282471`） | **PASS（结构化 Decision JSON）** |

---

## 7. 特殊协议适配情况

1. **未改核心、未构建自定义版本、未跳过官方能力**：v3.7.5 自带模型级协议（`chat_completions / responses / anthropic / gemini / images / images_edits / embeddings / rerank / decisions / systemone / tts / gemini_tts`），本次全部通过现有「自定义 Provider + 模型级 protocol + 映射」实现，生产二进制零改动。
2. **JEV Decision**：官方接口 `POST /v1/decision`（单数）与兼容 `POST /v1/systemone` 实测均 200；`POST /v1/decisions`（复数）404。v3.7.5 `decisions` 协议上游路径固定 `{baseUrl}/decisions`，对 TokenRhythm 不可用；改设 `systemone` 协议（上游 `{baseUrl}/systemone`，即官方兼容接口），网关暴露 `POST /v1/systemone` 返回结构化 `answers`，**没有把 Decision 包装成 Chat Completion**；官方 `/v1/decision` 保留原生直连能力（已验证，Key 直打）。未发现必须上自定义构建的点；若未来强制网关暴露单数 `/v1/decision`，最小安全适配方案为官方 Provider 插件接入或源码补丁（Provider 级上游路径可配），需另行评审与独立测试环境验证，不覆盖生产二进制。
3. **bge-m3 Embedding**：v3.7.5 原生 `/v1/embeddings` 转发（非 chat 路径），返回真实向量数组（1024 维 float），批量输入可用；未在 `/v1/models` 注册后就宣称完成——已真打端点。
4. **图片模型**：v3.7.5 原生 `/v1/images/generations`、`/v1/images/edits`（multipart/JSON 编辑）转发；TokenRhythm 上游返回 `b64_json`（PNG），网关按上游返回透传；Chat 路径被专属错误码拦截，不会把图片模型指向普通聊天接口。未把阿里云 PAYG 或百炼 Token Plan 引入。

---

## 8. 每个模型真实测试结果（PASS / PARTIAL / BLOCKED / NOT_STARTED）

> 证据均来自当轮真实请求 + DB `requests` 行（含上游实际模型名/账号名/协议/状态）。没有用「模型列表存在/Provider 创建成功」代替验收。

| # | Provider | 模型（网关对外名） | 状态 | 真实请求 / 响应证据（摘要） |
|---|---|---|---|---|
| 1 | OpenCode Go 2 | `deepseek-v4.1-flash`（池成员） | **PASS** | 直连 200（两账号、两端点，带 session）；网关池请求 `#0/#3` 200 content=`OK`，DB `account=OpenCode Go 2`、`upstream_model=deepseek-v4.1-flash`；`deepseek-v4.1-flash` 入口与 `ds-4.1` 入口均命中 |
| 2 | OpenCode Go 1 | `deepseek-v4.1-flash`（池成员） | **PASS** | 直连 200；网关池 `#1/#4` 200 content=`OK`，`account=OpenCode Go 1`、`upstream_model=deepseek-v4.1-flash`；sticky 二次命中该账号 `stickyHit=true` |
| 3 | OpenDesign Go | `deepseek-v4.1-flash-1214`（池成员） | **PASS** | 直连 200（5.33s，`model=deepseek-v4.1-flash-1214`）；网关池 `#2/#5` 200 `account=OpenDesign Go`、`upstream_model=deepseek-v4.1-flash-1214`；SSE 200（`[DONE]`、`123456`）；Tool Calling 200 |
| 4 | OpenDesign Go | `deepseek-v4.1-flash-eco` | **PASS** | 非流式 200 content=`OK`（1.84s）；SSE 200 `done=True` content=`12345`；Tool 200 `finish=tool_calls` `get_weather{"city":"北京"}`；多轮 200 content=`小明` |
| 5 | OpenDesign Go | `kimi-k3.2-flash` | **PASS** | 非流式 200 `OK`；SSE 200 `1\n2\n3\n4\n5`；Tool 200 `tool_calls`；多轮 200 `小明` |
| 6 | OpenDesign Go | `kimi-k3.2-flash-eco` | **PASS** | 非流式 200 `OK`；SSE 200；Tool 200；多轮 200 `小明` |
| 7 | TokenRhythm | `neohorse-1.6-flash` | **PASS** | 非流式 200 `\n\nOK`（rlen=28，reasoning_tokens=15）；SSE 200 `\n\n12345`；Tool 200 `tool_calls`；多轮 200 `\n\n小明` |
| 8 | TokenRhythm | `deepseek-v4.1-flash-1214`（别名 `tr-ds-4.1-1214`） | **PASS** | 非流式 200 `OK`（rlen=23）；SSE 200 `12345`；Tool 200；多轮 200 `小明`；DB `model=tr-ds-4.1-1214` → `upstream_model=deepseek-v4.1-flash-1214`、`account=TokenRhythm` |
| 9 | TokenRhythm | `NeoHorse-Jev-4B` | **PASS** | 网关 `/v1/systemone` 200：`answers.action.choice="stop"(p=0.99694)`、`answers.stop.noul=0.989558…`；Chat 路径 400 `decision_endpoint_required`；官方 `/v1/decision` 直连 200；`/v1/decisions` 404 |
| 10 | TokenRhythm | `bge-m3` | **PASS** | `/v1/embeddings` 单条 200 → 1024 维 float；批量 200 → 2×1024；`usage prompt_tokens 6 / 10`；Chat 路径 400 `embedding_endpoint_required` |
| 11 | TokenRhythm | `qwen-image-2.0` | **PASS**（生图） | `/v1/images/generations` 1 次 200（7.47s）→ `data[0].b64_json` PNG（1,690,284 字符，头 `iVBORw0KGgo`）；Chat 路径 400 `image_generation_required`；编辑仅路由验证（缺图 400） |
| 12 | TokenRhythm | `wan2.7-image` | **PASS**（生图） | `/v1/images/generations` 1 次 200（15.62s）→ `b64_json` PNG（2,225,276 字符）；Chat 路径 400；编辑仅路由验证 |
| 13 | Agnes AI International | `agnes-3.0-flash` | **PASS** | 经 `.cn` 备线：非流式 200 `OK`（0.55s）；SSE 200 `1\n2\n3\n4\n5`；Tool 200 `tool_calls` get_weather；多轮 200 `小明`。`.com` 二次复测：python 直连 POST chat 3/3 200，但 Agent2API 网关（系统代理与账号直连两种出口）访问 `.com` POST 均 30s 连接超时→502，故正式流量按执行令用 `.cn` 国际版备线 |
| 14 | Xiaomi MiMo Token Plan | `mimo-v2.6-flash` | **PASS** | 非流式 200 `OK`（rlen=62，reasoning_tokens=18）；SSE 200；Tool 200 `tool_calls`；多轮 200 `小明。` |
| 15 | Xiaomi MiMo Token Plan | `mimo-v2.6-pro` | **PASS** | 非流式 200 `OK`（rlen=58，reasoning_tokens=17）；SSE 200；Tool 200；多轮 200 `小明` |

**其他验收**（`error-handling-tests.json` / `failover-tests.json` / `final-verification.json`）：
- 无效 Gateway Key：无 Key 401 `model_api_key_required`；错 Key 401 `invalid_api_key`；有效 Key 404/503 对不可用模型明确报错（不存在模型 → 503 `没有可用账号，无账号可转发`）。
- `allowedModels` 实测：临时 Key `allowedModels=["ds-4.1"]` → `/v1/models` 仅 `["ds-4.1"]`；请求 `mimo-v2.6-flash` → 404 `model_not_found`「已被这把网关 Key 的模型名单限制」；`ds-4.1` → 200；临时 Key 已删（`delete.http=200`）。**结论：allowedModels 在 v3.7.5 配 `modelListMode=allow` 时生效**（更新此前「不生效」记录）。
- 特殊协议不进 Chat：Decision/Embedding/Image 模型打 `/v1/chat/completions` 分别 400 `decision_endpoint_required` / `embedding_endpoint_required` / `image_generation_required`。
- 429 / 未确认提交：见 §5。
- 重启后冒烟（回环 127.0.0.1）：`ds-4.1`、`deepseek-v4.1-flash`、`tr-ds-4.1-1214`、`agnes-3.0-flash`、`mimo-v2.6-flash`、`mimo-v2.6-pro` 全 200；`/v1/systemone` 200；`/v1/embeddings` 200。
- AI工作台：配置实读 `dsh-failover baseURL: http://127.0.0.1:3065/v1`、`agent-default-model: dsh-failover/ds-4.1`（未改动）；`ds-4.1` 实测 200。New API 3000（0.0.0.0:3000 PID 44728）、3901（127.0.0.1:3901 PID 50312）仍 LISTENING；WorkBuddy 未切；Cindy(pi) models.json 仍指 new-api/3000（未改）。

---

## 9. `/v1/models` 实际输出（2026-12-26 重启后，main-pool Key，HTTP 200）

```
deepseek-v4.1-flash          chat       routing_group=true   (ds-4.1 组别名)
deepseek-v4.1-flash-1214     chat
deepseek-v4.1-flash-eco      chat
kimi-k3.2-flash              chat
kimi-k3.2-flash-eco          chat
neohorse-1.6-flash           chat
NeoHorse-Jev-4B              decision
bge-m3                       embedding
qwen-image-2.0               image      supports_image_generation=true supports_image_editing=true
wan2.7-image                 image      supports_image_generation=true supports_image_editing=true
tr-ds-4.1-1214               chat
agnes-3.0-flash              chat
mimo-v2.6-flash              chat
mimo-v2.6-pro                chat
ds-4.1                       chat       routing_group=true
ds-4.1-1214                  chat       routing_group=true
```
共 16 项。完整字段见 `agent2api-final-deployment-state.json` 的 `v1_models_output.detail` 与 `upstream-metadata-20261226.json`。

---

## 10. 官方来源与参数档案位置

- 官方来源与参数档案：`E:\LLM-Vault\method-Agent2API-统一网关与官方来源登记.md`
- 机器可读登记表（无密钥）：`E:\LLM-Vault\method-Agent2API-provider-registry.json`
- 原统一配置指南引用：`E:\LLM-Vault\method-技术-渠道与模型统一配置指南.md` 文首（备份 `.bak-20261226-pre-agent2api`；保持 LF）
- 档案内容覆盖：OpenCode Go（官网/网关文档/Go 文档/端点/会话要求/模型元数据/额度与实测用量）、OpenDesign Go（官方 URL/Go 套餐权益/4 模型上游元数据/实际剩余不可查询/保留 1214 不再接旧 flash）、TokenRhythm 六模型逐一（路径/能力/参数/计费/公告日期/请求响应格式）、Agnes（官方 `.com` 与 `.cn` 备线区分、参数/配额）、MiMo（Token Plan 专用 Base URL、两模型上下文/输出/RPM/TPM/档位/Credits 规则）。未查到项均标「未知/待验证/不可查询」，公开额度与账户实际余量分列。

---

## 11. 备份路径

- **`D:\backup\agent2api-20261226-pre-order-final`**（阶段 1，停服务冷备）
  - `data\`：`D:\data\Agent2API` 全量（DB+WAL+日志+凭据文件等 8 文件）；`apps\`：`D:\apps\Agent2API` 全量（304 文件）
  - `v1-models-before.json`：变更前 `/v1/models` 输出（5 项）
  - `service-qc.txt`、`service-env-redacted.txt`（脱敏）、`service-env-full.txt`（完整，受限目录内）
  - `SHA256SUMS.txt`：316 个文件 SHA-256
  - 完整性：备份 `agent2api.db` `PRAGMA integrity_check=ok`（accounts=3、logs、requests 一致）；恢复服务后 `/health=200`、`/v1/models` 同前
  - 权限：`icacls` 仅 `SYSTEM`、`Administrators`、`xiaoyidemm` 完全控制
- 阶段 0 只读快照：`documents/agent2api-evidence/stage0-state.json`（面板全量状态，密钥已脱敏）

---

## 12. 回滚方法

1. **单 Provider/模型故障**：只禁用对应账号或模型（`POST /api/custom-providers/update {id, enabled:false}` 或 `POST /api/custom-providers/models` 把该模型 `enabled:false`）；不影响其他 Provider；主力 DS 路由组保持；记录故障日志。
2. **整配置损坏**：`Stop-Service Agent2API` → 保存故障现场 → 把 `D:\backup\agent2api-20261226-pre-order-final\data\*` 复制回 `D:\data\Agent2API`（必要时 `apps\*` 回 `D:\apps\Agent2API`）→ `Start-Service Agent2API` → 验证 `/health` 与 `/v1/models`（恢复后应回到阶段 0 的 3 Provider/5 模型/`0.0.0.0` 监听）。备份目录 `SHA256SUMS.txt` 可逐文件校验。
3. **回滚监听收口**：把服务环境 `HKLM\SYSTEM\CurrentControlSet\Services\Agent2API\Environment` 的 `AGENT2API_HOST` 改回 `0.0.0.0` 并 `Restart-Service Agent2API`（原值见备份 `service-env-full.txt`）。
4. **回滚自建 Provider/模型/组**：`POST /api/custom-providers/remove {id}` 移除新增 Provider（级联账号）；`PUT /api/routing/groups {id, group:null, revision}` 删除 `ds-4.1-1214` 或恢复 `ds-4.1` 旧成员；OpenDesign 可经 `POST /api/custom-providers/models` 整表恢复。
5. **回滚边界**：只能针对 Agent2API，**不得涉及 New API（`D:\newAPI\new-api.exe`、`one-api.db`）与 3901 旧代理**。
6. 临时变更已全部清理：`debugMode=false`、临时 Key 已删、临时桩 Provider/组（TEST-Stub-429 / TEST-Stub-Reset）与路由组（stub-429-test / stub-reset-test）已删、本地桩进程已停、`debug/last-request.*` 已清理。

---

## 13. 未完成事项及原因

| 项 | 状态 | 原因 / 说明 | 解锁条件 |
|---|---|---|---|
| 图片编辑付费验收 | 未做（按令限额） | 每模型最多 1 次计费验收已用于文生图；编辑仅验证网关路由存在（缺参考图 400）与官方能力登记 `imageEditing=true` | 如需补测：任选一模型发一次带参考图 `/v1/images/edits`（约 ¥0.20/张） |
| OpenDesign / TokenRhythm / MiMo / Agnes 实际账号剩余额度 | 未知/不可查询 | 无公开查额 API 或需登录控制台；本次未登录、不推算（公开额度与实际余量分列在登记表） | 登录各控制台用量/账单页人工核 |
| Agnes 官方 `.com` 连通性 | 网关出口不通（直连 Python 可用） | `.com` 直连 python POST chat 3/3 200；但 Agent2API 网关走系统代理（127.0.0.1:7890）与账号级直连两种出口访问 `.com` POST 均 30s 连接超时→502（疑 IPv6/SNI 阻断或 Rust 出口差异）；已按令用 `.cn` 国际版备线（同 Key，TLS 正常，未 curl -k，账号出口恢复默认） | 网关出口能访问 `.com` 后：重测经网关 POST `.com` 200 再改回 baseUrl |
| OpenCode `x-opencode-session` 上游头原值抓包 | 间接验证 | `debugMode` 开启后 `debug_traffic` 表仍 0 条（未采集到自定义提供商报文）；证据为上游缺头 400 + 网关带请求 200 + 源码派生规则（SHA-256 首条 user 消息）+ 会话粘性实测 | 若能取得抓包/自定义 provider 调试采集可补原值存档 |
| 开机重启后自启 | 已配置未实机重启 | 服务 `START_TYPE=AUTO_START` 且本次重启服务成功；未物理重启电脑 | 下次重启电脑后核 `/health` 与 `netstat 127.0.0.1:3065` |
| OpenCode 新官方端点 `/inference/go/openai/v1` 切换 | 未切换（有意保留） | v3.7.5 源码仅对 `/zen/go/v1` 逐字匹配自动补 `x-opencode-session`；现用官方称「兼容别名」的 `/zen/go/v1` 实测 200，新端点补头后亦 200 | 升级 Agent2API 支持新端点后切换并回归 |
| 网关 `/v1/models` 元数据漂移 | 已登记未改源 | 网关目录按 `models.dev` 通用识别显示（如 OpenDesign 1214 显示 384000 vs 上游 32000；bge-m3 价格 0.02 vs 上游显示 0）；不影响转发，上游实际执行 | 如需客户端精确元数据，可在 Agent2API 模型能力覆盖或自定义构建中修正（未擅自改核心） |

---

## 14. 后续维护注意事项

1. **五处同步**：新增/修改/停用模型必须同步更新 ① Agent2API 配置 ② `provider-registry.json` ③ 登记 MD ④ 变更日志 ⑤ 验收结果（带日期与原因）。
2. **OpenDesign 红线**：不得重建旧 `deepseek-v4.1-flash` 或映射；只接 4 个真名模型；1214 是池成员，其余 3 个独立不建跨家族池。
3. **TokenRhythm 红线**：只用 `TOKEN_RHYTHM_2707_API_KEY`；DS 1214 保持 `tr-ds-4.1-1214` 独立，不进主力池；Eco 两模型独立不混池；图片/向量/决策模型绝不进 Chat 路由池。
4. **双入口一致性**：`ds-4.1` 组 + matcher `deepseek-v4.1-flash` 为同一池；修改成员/策略时两者自动同步，不要再给 `deepseek-v4.1-flash` 另建一个路由组（会因对外 ID 冲突被拒，且会破坏「同一池」语义）。`ds-4.1-1214` 为可选同成员组，删留均可。
5. **allowedModels 可用**：v3.7.5 配合 `modelListMode=allow` 生效；若需给客户端做权限隔离可新建受限 Gateway Key（`allowedModels`/`allowedProviders`/`allowedRoutingGroups`/`allowedAccounts`），main-pool 保持不限制以免断 AI工作台。
6. **OpenCode 端点/会话**：保持 `baseUrl=https://opencode.ai/zen/go/v1` 与 `presetKey=opencode-go` 才能自动补 `x-opencode-session`；不要改为新 `/inference` 路径除非升级验证。
7. **Agnes**：`.cn` 是国际版备线（同 Key）；不要误接国内版 `api.agnes-ai.cn`；`.com` 恢复后可切回。
8. **密钥与安全**：密钥只读 `E:\LLM-Vault\api-keys.env` / 受限文件；日志与报告已扫描无明文；`debugMode` 保持关闭；保持回环监听，不开放公网；不装 Docker。
9. **用量与计费**：单张图片响应不含 usage，以后台用量/账单核对；TokenRhythm/Agnes/MiMo 实际余量需登录控制台；OpenCode 实际用量可查 `/v1/usage`（rolling/weekly/monthly）。
10. **文档与 Git**：本次工作区文档与 LLM-Vault 文档改动**仅本地提交，未推送**，由 L1 统一处理；LLM-Vault 改前备份 `method-技术-渠道与模型统一配置指南.md.bak-20261226-pre-agent2api`。
11. **复现/排障锚点**：测试脚本与证据在 `…\workspace\tmp\a2a_*.py`、`s*.py` 与 `documents\agent2api-evidence\`；请求日志在 `D:\data\Agent2API\logs\server.log` 与 DB `requests`/`logs` 表。

---

## 附：与执行令的偏差与实测纠偏（摘要，详见登记 MD §5）

1. OpenCode Go 1214 名称：上游拒绝 `deepseek-v4.1-flash-1214`，只有 `deepseek-v4.1-flash`（官方元数据 name=DeepSeek V4.1 Flash 1214 / canonical_id=deepseek/deepseek-v4.1-flash-1214）；按 L1 新口径对外统一 `deepseek-v4.1-flash`、保留 `ds-4.1`，池三成员分别用各自上游真名。
2. OpenCode 官方新端点 `/inference/go/openai/v1` 未切换（v3.7.5 自动会话头只认 `/zen/go/v1`）。
3. 同一路由组以 matcher 精确别名同时提供 `ds-4.1` 与 `deepseek-v4.1-flash`；响应 `model` 回显组主名 `ds-4.1`。
4. TokenRhythm Decision 经官方兼容 `/v1/systemone` 接入网关（官方 `/v1/decision` 直连可用；`/v1/decisions` 404）。
5. Agnes 使用 `.cn` 国际版备线（`.com` python 直连 3/3 200，但 Agent2API 网关两种出口访问 `.com` POST 均 30s 超时→502）。
6. 图片模型实际返回 `b64_json`（PNG）而非 URL；编辑未做付费验收。
7. OpenDesign `deepseek-v4.1-flash-1214` 上游 `max_completion_tokens=32000`（网关目录显示 384000 系 models.dev 元数据，以登记表为准）。
8. `allowedModels` 复测已生效（更新迁移期「不生效」结论）。
