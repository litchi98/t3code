# 飞书 Bridge M-3 PR-B「toolPolicy 贯穿」kickoff(契约全链 + Claude adapter 双注入 + bot 两 pin)

> 🅿️ **状态:暂缓(2026-07-03 用户拍板)**。理由:5 个真实 provider 中**只有 Claude** 有 per-tool allowlist/denylist(§3.5 provider 矩阵),投入产出比不划算(要动契约全链 + SQL 迁移 + adapter 双注入,却只覆盖 1/5 provider,且是配置层非安全边界)。**本 kickoff 完整保留**(含 SQL 持久层 §2.2.1 + live-change 纠正 §3 D-live + provider 矩阵 §3.5,均已核实),将来若要做 Claude-only toolPolicy 可直接捡起,无需重新调研。

> 本文**自包含**,承接 `docs/integrations/feishu-bridge-m3-per-chat-consume-kickoff.md` §3.3,把 toolPolicy 那块细化到落地粒度。file:line 快照 **2026-07-03,main = `caf32408`(M-3 PR-A 已合入:命令白名单 + workspace 授权 + owner 豁免,#24)**。全部锚点已由 2 路 Explore 对当前 main **逐条重核**(bot 侧因 PR-A 下移 +50~+117 行;契约/server/adapter 全链零漂移但含 3 处路径修正),动手前仍用 Explore 复核。
>
> ⚠️ **命名去歧义**:代码注释里 `M3a`/`M3b`(无连字符)= 老「群聊+话题路由」里程碑,**已交付**;`M-2`/`M-3`(带连字符)= per-chat config 消费。本文 = M-3 **PR-B**(第二个 PR,承 PR-A)。

---

## 0. 硬前置(先核对,否则停)
- `git log --oneline -3` 应见 `caf32408 …M-3 PR-A…(#24)` / `a18ad4e5 …PR2c…(#23)` / `41dce388 …PR2b…(#22)`。
- 从**更新后的 main(`caf32408`)** 新开分支(建议 `feat/feishu-m3-pr-b-toolpolicy`);**提交/推送只在用户明确要求时,开 PR 前确认**。
- 范围红线继续有效(**原始 kickoff `feishu-bridge-per-chat-config-kickoff.md` §3.2「明确不做」line 39-40** + 主 kickoff `feishu-bridge-m2-m3-desktop-kickoff.md` §7 红线;⚠ desktop kickoff 的 §3.2 是「PR2b 三态判定」不是红线,勿误引):**文件系统路径 sandbox(需求 3)整体搁置**,PR-B 只做「配置层工具管控」,**不得偷做 realpath 拦截 / Bash 内命令拦截 / 文件 sandbox**。
- **本 PR 跨包**(contracts / server / feishu-bot),非纯 bot-side——与 PR-A 不同。每包 typecheck + `pnpm exec vp check <改动子目录>` + `pnpm exec vp test run <改动子目录>` 必过(权威命令见 `AGENTS.md`;失败先 `vp fmt`)。

## 1. 先读
- memory `MEMORY.md` → 尤其:
  - `feishu-bridge-m3-pr-a-impl-facts`(**PR-A 已交付**:命令白名单 + workspace 授权 + owner 豁免 overlay `bridge/authz.ts` + config resolver 穿进 `CommandDeps.authz={owner,config}` + p2p owner-only;PR-B 复用同款 config Ref 与「bare chatId 取值」惯例);
  - `feishu-bridge-m2-pr2a-impl-facts`(**契约通道**:`FeishuChatConfig` + `applyServerSettingsPatch` 整体替换 + `bridge/authz.ts` 起点)、`feishu-bridge-m2-pr2b-impl-facts`(`bridge/chatConfig.ts` 字段级 fallback + payload.o 承重件 + 去白名单);
  - `feishu-bridge-m4-impl-facts`(callbackAuth 四项 verify / payload.o 承重件 —— PR-B 不碰审批但需知红线);
  - `feishu-bridge-e2e-pairing-token`(pairing token 现签 + **浏览器走 server 3773** + server-managed bot 免手起 + 未合入 web 先 rebuild dist);
  - `feishu-bridge-server-managed-bot-impl-facts` + `feishu-bridge-headless-prod-bundle-impl-facts`(bot 自动 spawn / 入口解析,e2e runbook 依据);
  - `feishu-bridge-kickoff-review-rule` + `review-fanout-prefer-workflow`(本文末必审自传播规则来源 + 审查用 Workflow 而非 Explore 扇出的用户偏好)。
- 上级 `feishu-bridge-m3-per-chat-consume-kickoff.md` §3.3(toolPolicy 蓝图,本文细化它)/§5(红线)/§7(待确认)。
- `AGENTS.md`(权威 check/test/typecheck 命令)。

## 2. 已交付地基(动手前必须吸收的语义 + 可复用 seam)

### 2.1 per-chat 配置读取(PR2a/2b + PR-A 已铺,PR-B 直接复用)
- **契约** `FeishuChatConfig`(`packages/contracts/src/settings.ts` 内):`toolPolicy?: {mode: "allowlist"|"denylist", tools: string[]}` **当前已 surface 但无人消费**——PR-B 就是来消费它。`Schema.optional`(absent 语义:未配置=不限)。
- **纯函数** `effectiveChatConfig(chatId, configs, defaults): EffectiveChatConfig`(`apps/feishu-bot/src/bridge/chatConfig.ts:38`,键 = **bare chatId** `:43`,字段级 fallback `pick(k)=perChat?.[k] ?? defaults[k]` `:44-45`)。返回结构 `EffectiveChatConfig` **已含 `toolPolicy` 字段**(`chatConfig.ts:31`,`readonly toolPolicy: FeishuChatConfig["toolPolicy"]`;赋值 `:51`)。→ **PR-B 只消费不扩结构。** `workspaces`(`:29`)/`commands`(`:30`)已被 PR-A 消费,`toolPolicy`(`:31`)是最后一个未消费字段。
- **Ref 持有 + watcher(live-change 依据)**:`chatConfigsRef`(`bot.ts:780`)/ `chatDefaultsRef`(`bot.ts:781`)建于 resident scope(跨 re-bind 存活,邻近 `ownerRef` `:776`);watcher `runBindingAndConfigWatcher`(`bridge/residency.ts:220`,`Ref.set` 于 `:257`/`:258`,last-known-good 容错不清空);透传进 `runBoundSession(config, resolved, creds, ownerRef, chatConfigsRef, chatDefaultsRef)`(签名 `bot.ts:115`,param `:120-121`,调用 `:840`)。
- **现有消费点**:审批 gate `bridge/cardAction.ts:441`、M18 恢复守卫 `bridge/recovery.ts:226`、PR-A 新增 3 处(`bridge/workspaceGate.ts:97`/`bot.ts:530`/`bridge/inbound.ts:202`;`workspaceGate.ts:97` 是 workspace 授权块的 `effectiveChatConfig` 调用,注释头在 `:87`)。PR-B 的两 pin 会成为新消费点。
- **手测回路(PR2b 已证)**:直接编辑 `<home>/userdata/settings.json` 的 `feishuChatDefaults.toolPolicy` / `feishuChatConfigs[chatId].toolPolicy`(`fs.watch` 外部编辑 live-refresh),bot 侧即时生效——**PR-B 在 web 编辑器(PR-C)落地前用此路验证**。

### 2.2 runtimeMode 全链 = PR-B 的镜像模板(每跳已核实,PR-B 在旁边加 `toolPolicy?` 兄弟字段)
PR-B 不发明新管道,而是**逐跳复制 `runtimeMode` 已走通的路径**。全链锚点(2026-07-03 / `caf32408` 核实,契约/server 零漂移):

| 跳 | file:line(runtimeMode 锚) | 说明 |
|---|---|---|
| 1a 建线程命令 | `packages/contracts/src/orchestration.ts:500`(`ThreadCreateCommand.runtimeMode`,struct 头 `:493`) | PR-B 加 `toolPolicy?` 兄弟字段 |
| 1b bootstrap 建线程 | `orchestration.ts:557`(`ThreadTurnStartBootstrapCreateThread.runtimeMode`,struct 头 `:553`) | 同上加 `toolPolicy?` |
| 2 decider 产事件 | `apps/server/src/orchestration/decider.ts:238`(`runtimeMode: command.runtimeMode`,在唯一 `thread.created` 产出点 `:232-244`,`case "thread.create"` `:214`) | 加 `toolPolicy: command.toolPolicy` |
| 3 投影 reducer 写线程 state | `apps/server/src/orchestration/**Layers**/ProjectionPipeline.ts:602`(`runtimeMode: event.payload.runtimeMode`,`case "thread.created"` `:596`) | ⚠ **路径在 `Layers/` 子目录**;⚠ **这不是内存态一行,写的是下面 2.2.1 的 SQL 投影行**(`Services/ProjectionPipeline.ts` 是接口 tag,别锚) |
| **3-SQL SQL 持久化 read-model 层** | **见 §2.2.1(整段承重跳,9 跳表原漏)** | ⚠ **runtimeMode 有专用迁移 + 列 + INSERT/SELECT + row schema;toolPolicy 是嵌套对象走 JSON 列(镜像 `model_selection_json` 非 `runtime_mode` TEXT 标量)。漏此层=SQL 读回丢字段→静默 no-op** |
| 4 reactor 读 state(**从 SQL**) | `apps/server/src/orchestration/**Layers**/ProviderCommandReactor.ts:364`(`const desiredRuntimeMode = thread.runtimeMode`;`thread` 来自 `resolveThread` `:314`→`getThreadDetailById` = **纯 SQL 读**,非内存事件态) | ⚠ **同在 `Layers/`**;取值源是 SQL read model,故 3-SQL 不接则此处恒 `undefined` |
| 5a provider 输入契约 | `packages/contracts/src/provider.ts:63`(`ProviderSessionStartInput.runtimeMode`,struct 头 `:53`) | 加 `toolPolicy?` |
| 5b provider session 契约 | `packages/contracts/src/provider.ts:41`(`ProviderSession.runtimeMode`,struct 头 `:34`) | 加 `toolPolicy?`;⚠ **session round-trip 靠 §2.2.1 的 `projection_thread_sessions` 表 + ProjectionPipeline:1003 session-set reducer,不是契约字段独力完成** |
| 6 reactor→startSession | `ProviderCommandReactor.ts:485`(`runtimeMode: desiredRuntimeMode`,`startSession(threadId,{…})` 开于 `:478`) | 加 `toolPolicy: desiredToolPolicy` |
| 7 重启触发(**⚠ 非 live-change 范本,见 §3 D-live**) | `ProviderCommandReactor.ts:517`(`const runtimeModeChanged = thread.runtimeMode !== thread.session?.runtimeMode`)+ gate 使用 `:534`(`if(` … `:535 !runtimeModeChanged &&` …) | ⚠ **此 gate 靠显式 `thread.runtime-mode.set` 命令改写 thread 行才能命中;toolPolicy 无等价 set 命令→建线程后冻结→仅加 `toolPolicyChanged` 布尔恒 false**。live-change 是**额外范围**,见 §3 D-live + §7 |
| 8 turn.start-with-create bootstrap | `apps/server/src/ws.ts:834`(`runtimeMode: bootstrap.createThread.runtimeMode`,组装块 `:825-838`,`type:"thread.create"` `:828`) | 加 `toolPolicy: bootstrap.createThread.toolPolicy` 转发 |
| 9 客户端 op 展开 | `packages/**client-runtime**/src/operations/commands.ts:119`(`...input` 展开,`createThread` 定义 `:114`,`type:"thread.create"` `:120`) | ⚠ **不在 `apps/*/src/**/commands.ts`**;`...input` 透传,新字段自动流过,PR-B 只需扩 `CreateThreadInput` 类型 |

**新字段全部 `Schema.optional`**(provider 前后兼容:其它 driver / 旧 envelope round-trip 不丢)。
> **勿误锚 decider**:`decider.ts` **无** bootstrap 建线程分支(`grep bootstrap` 空,已核实);`thread.created` 只在 `:232-244` 一处产出;`decider.ts:343` 是 `case "thread.runtime-mode.set"`(实时变更 handler,产 `thread.runtime-mode-set` 事件 `:357`,`runtimeMode:command.runtimeMode` 在 `:360`)= **运行期 mutation 上游**(§3 D-live 详解),飞书从不 dispatch 它;建线程 toolPolicy 别锚这里。飞书两 pin(§3 C)不走 bootstrap/ws.ts 路径,直发 `thread.create` 命令 → decider `:238` 同一路径覆盖,无需另插。

### 2.2.1 ⚠ SQL 持久化 read-model 层(9 跳表的 hop 3-SQL,**漏了必静默失效**)
reactor 读的 `thread.runtimeMode`(hop 4)与 `thread.session?.runtimeMode`(hop 7)**不是内存事件态,而是 SQL read model**。runtimeMode 为此有一整套持久化落点,`toolPolicy` 必须逐一镜像,否则:契约字段加了、`thread.created` reducer 也写了,但 **SQL 写入是显式列清单**(多出的 `toolPolicy` 键被 SQL 静默忽略)、**读回 SELECT 无该列**(`Schema.optional` 解成 `undefined`)→ reactor 传 `startSession` 的是 `undefined` → adapter 永收不到 → **真实持久化路径静默 no-op(仅内存 round-trip 单测可能过)**。runtimeMode 的落点(2026-07-03 / `caf32408` 核实):

| 落点 | file:line | toolPolicy 要做 |
|---|---|---|
| 迁移(建列) | `apps/server/src/persistence/Migrations/010_ProjectionThreadsRuntimeMode.ts:7-9`(`ALTER TABLE projection_threads ADD COLUMN runtime_mode TEXT`)+ `006_ProjectionThreadSessionRuntimeModeColumns.ts:10-11`(session 表加列) | **新增迁移** `NNN_ProjectionThreadsToolPolicy.ts`:`projection_threads` + `projection_thread_sessions` 各 `ADD COLUMN tool_policy_json TEXT`(**nullable**,因 optional;**镜像 `model_selection_json` 的嵌套 JSON 列,不是 `runtime_mode` 的 TEXT 标量**) |
| repository INSERT/UPSERT | `apps/server/src/persistence/**Layers**/ProjectionThreads.ts:38`(列清单 `runtime_mode,`)+ VALUES(`${row.runtimeMode}`)+ `:76`(`ON CONFLICT DO UPDATE … runtime_mode = excluded.runtime_mode`) | 加 `tool_policy_json` 列 + VALUES `${row.toolPolicy ? JSON.stringify(row.toolPolicy) : null}`(**照 `model_selection_json` 的 `${JSON.stringify(row.modelSelection)}` 范式**)+ ON CONFLICT DO UPDATE |
| repository SELECT + row schema | `ProjectionThreads.ts:102`/`:130`(`runtime_mode AS "runtimeMode"`)+ `ProjectionThread` request/response Schema | 加 `tool_policy_json AS "toolPolicy"` + row schema 字段 + **JSON 解码**(`Schema.fromJsonString`/parseJson,照 model_selection 范式) |
| snapshot query(reactor 实际读处) | `apps/server/src/orchestration/**Layers**/ProjectionSnapshotQuery.ts`(**8 处** `runtime_mode AS "runtimeMode"`:`:328/:356/:386/:481/:502/:527/:748/:844` + DB 行 schema + `mapSessionRow`) | 逐处加 `tool_policy_json AS "toolPolicy"` + 行 schema + JSON 解码;`getThreadDetailById`(reactor `:314` 调)必须回填 toolPolicy |
| 投影 reducer:线程创建 | `ProjectionPipeline.ts:602`(hop 3,`thread.created`) | 写 toolPolicy 进 upsert row |
| 投影 reducer:session round-trip | `ProjectionPipeline.ts:1003`(`session-set` reducer,`runtimeMode: event.payload.session.runtimeMode`) | 加 `toolPolicy: event.payload.session.toolPolicy`——**hop 5b 的 round-trip 真正靠这里** |

> **落地方法(别只信上表,自己 grep 找齐)**:`grep -rn "runtime_mode\|model_selection_json" apps/server/src`,逐一评估是否需要 toolPolicy 兄弟落点(嵌套对象参照 `model_selection_json` 的 JSON 编解码,而非 `runtime_mode` 的 TEXT 标量)。**单测必须含 SQL round-trip**(建线程→SQL 写→SQL 读回→toolPolicy 完整),不能只测内存 reducer(会漏掉整层)。

## 3. PR-B 范围(toolPolicy 贯穿,单 PR)

**镜像 `runtimeMode` 的 turn-start 管道,把 per-chat `toolPolicy` 贯穿到 Claude adapter,SDK 层真禁用 + canUseTool 防御纵深。配置层非安全边界(§5 红线)。**

### A. 契约→投影→provider→adapter 全链
按 §2.2 表逐跳加 `toolPolicy?` 兄弟字段(hop 1a/1b/2/3/**3-SQL**/4/5a/5b/6/8/9;**hop 7 见 §3 D-live 另论**)。要点:
- 全部 `Schema.optional`;客户端 `...input` 展开(hop 9)自动流过,只需扩 `CreateThreadInput` 类型定义(在 `client-runtime` 侧,**非** `apps/*`)。
- **⚠ hop 3-SQL 是承重跳,不可跳过**:§2.2.1 的迁移 + repository INSERT/SELECT + row schema + snapshot query(8 处)+ session-set reducer(:1003)全部要做,且 toolPolicy 是嵌套对象走 **JSON 列**(镜像 `model_selection_json`)。只加契约字段 + `thread.created` reducer 一行 = SQL 读回丢字段 → 真实路径静默 no-op。单测必须含 SQL round-trip。
- hop 8 `ws.ts:834` 补 `toolPolicy` 转发(桌面/web 的 turn.start-with-create 路径),否则该端建线程丢 toolPolicy;decider 因两路共用 `thread.create` 命令而自动覆盖。
- **PR-B 最小范围 = 建线程时钉死 toolPolicy(create-time pin)**,不含 running-thread live-change(见 §3 D-live)。

### D-live. ⚠ live-change 不成立(纠正上级「复用 runtimeModeChanged 范本」)
上级 §3.3 与本文早稿把「群跑任务中改 settings.json → session 重启」当成给 `:517` gate 加个 `toolPolicyChanged` 布尔就行。**核实否决**(源码 `caf32408`):
- runtimeMode 的 live-change 靠一条**显式 mutation 命令链**:`thread.runtime-mode.set` 命令(`contracts/orchestration.ts:537-538`)→ decider `:343` case 产 `thread.runtime-mode-set` 事件(`:357`)→ ProjectionPipeline `:679` **改写 thread 行的 runtimeMode** → reactor `:517` gate 才命中(`thread.runtimeMode !== thread.session?.runtimeMode`)。
- **toolPolicy 没有等价 set 命令**(全仓仅配置面 `contracts/settings.ts` + `chatConfig.ts` surface,零 server 消费者)。且已存在 thread 的后续消息走 `turn.start`,`bridge/turnRunner.ts:180-186` 注释铁证:**turn.start 携带的 runtimeMode 对已存在 thread 是 INERT**——server 用建线程时钉死的 `targetThread.runtimeMode`,忽略 per-turn 值。飞书从不 dispatch `runtime-mode.set`(web/mobile UI 才发)。
- 结论:toolPolicy 建线程后**冻结在 SQL read model**,编辑 settings.json 只改 bot 内存的 `effectiveChatConfig`、**不改 server 的 `thread.toolPolicy`** → `toolPolicyChanged` 恒 false → 「改配置即重启」在所述机制下**不可达**。这与 runtimeMode 对飞书的行为**一致**(飞书 runtimeMode 也是建线程钉死、per-turn INERT)。
- **落地取舍(PR-B 采「create-time pin」)**:编辑 toolPolicy 影响**此后新建的 thread**(新 `/workspace` 会话 / 新话题),**已存在 thread 保持建线程策略**(记为已知局限,web 编辑器 PR-C 须写明)。running-thread live-change = **额外范围**,需二选一(§7 决策):① 新增 `thread.tool-policy.set` 命令(镜像 runtime-mode.set 全链:命令 + decider case + 事件 + ProjectionPipeline reducer + SQL 列改写)并让飞书 watcher 在 config 变更时 dispatch;② turn.start per-turn 重注入 + reactor re-assert(违背当前 INERT 设计,风险高)。**均不在最小 PR-B**。

### B. Claude adapter 双注入(`apps/server/src/provider/**Layers**/ClaudeAdapter.ts`)
1. **SDK 主执行工具管控(真禁用,当前完全缺失)**:主 queryOptions 构造块 `:3443-3481` **当前无 `allowedTools`/`disallowedTools`/`tools` 任一 key**(已核实,块内 key 全列见 Explore 结论)。PR-B 加:denylist→`disallowedTools: tools`;allowlist→`allowedTools: tools`(或 `tools`,实测 SDK 语义定,记 §7)。**runtime-mode 无关,穿透 full-access 短路**,是真执行层。**`toolPolicy` 缺省(absent)时绝不设 `allowed/disallowedTools` key(no-op)**——桌面/web/CLI 全走这条共享 queryOptions,零配置时行为必须与现状**字节级一致**(§5「不破 headless/CLI/web」)。
2. **canUseTool denylist 防御纵深**:`canUseToolEffect`(`:3250-3403`,wrapper `:3405-3406`)。
   - **⚠ full-access 短路陷阱**:`const runtimeMode = input.runtimeMode ?? "full-access"`(`:3292`)后紧跟 `if(runtimeMode==="full-access") return allow`(`:3293-3298`)——**放它之后的 denylist 检查在 full-access 下死掉**(飞书 p2p 线程正是 pinned `full-access`,见 `runtimeModeForChatType`)。故 canUseTool denylist **必须插在 `:3292` 之前**(`ExitPlanMode` 块 `:3270-3290` 之后、`const runtimeMode=...` 之前)。`AskUserQuestion`(`:3266`)/`ExitPlanMode`(`:3270`)合法地在其前(它们每种模式都要触发)。
   - 真执行靠注入点 1 的 SDK `disallowedTools`(穿透短路);canUseTool 仅防御纵深(SDK 若因某路径未套用 disallowedTools 时的第二道)。
> **限定域(勿误改)**:注入点 1 的「当前完全缺失」仅指 `ClaudeAdapter.ts` **主执行** queryOptions。另有 `ClaudeProvider.ts:568` 的**独立 account-init 探针 query** 已用 `allowedTools:[]`(`probeClaudeCapabilities`,`persistSession:false`、从不 yield prompt),与主执行无关——**别误改、别误认为 toolPolicy 已接线**。

### C. bot 两 pin(真实建 thread,占位卡不算)
两处 `createThread` payload 加 `toolPolicy`,取自 `effectiveChatConfig(message.chatId).toolPolicy`(`chatConfig.ts:51`,**bare chatId**):
- **在线** `ensureThreadForChat`(`bridge/chatThreadMap.ts:238`,payload 构造 `:281`,`runtimeMode` 字段 `:287`)→ 加 `toolPolicy` param(签名 `:242` 旁)+ payload 字段(`:287` 旁);调用点 `bridge/ensureThread.ts:415`(`runtimeMode` 实参 `:427`)传入。
- **离线** buffered create(`bridge/ensureThread.ts:329` `runOfflineCreateFlush` → `dispatchCreate` `:338` → `createThread` `:340`,`runtimeMode` `:348`)→ 加 `toolPolicy`。
- 两处 `runtimeMode` 来自 `runtimeModeForChatType(message.chatType)`(定义 `chatThreadMap.ts:82`,喂两路的调用 `bridge/ensureThread.ts:176`);`toolPolicy` 改从 `effectiveChatConfig` 取,与 `runtimeMode` 并列。
- **占位卡排除**:`bridge/notices.ts:113`(`placeholderThread` envelope)`runtimeMode:"approval-required"`(`:124`)、渲染于 `bridge/turnRunner.ts:228`/`bridge/observeMirror.ts:1046` = **非真建 thread,正确排除**。(⚠ 上级 kickoff 曾误标占位卡在「838-840」,已核实错误:那里是 `startMirror` 的 bind 注释块,占位卡真实锚点是 notices.ts:113/turnRunner.ts:228/observeMirror.ts:1046。)

### D. subagent 继承(**动手前必实测,措辞已纠正**)
queryOptions 未设 `agents` key,subagent 跑 SDK 默认(继承父工具)。
- **⚠ 纠正上级 kickoff §3.3 D 的措辞**:上级称「canUseTool 经 `agentID` 覆盖 subagent 调用(**有保证**)」——**核实发现 `canUseToolEffect` 当前并不读 `callbackOptions.agentID`**(grep `agentID` 在 `ClaudeAdapter.ts` 主执行内为空;SDK 类型 `CanUseTool` 的第三参 options 确有 `agentID?: string`,但适配层未消费它)。故 subagent 经 canUseTool 覆盖是 **SDK 暴露的能力,而非现有已接线的保证**。
- **落地判据(实测)**:Task 起的 subagent **不得**调到被禁工具。两种可能:①SDK `disallowedTools` 自动下传子上下文(文档未明)→ 注入点 1 天然覆盖;②不下传 → 依赖 canUseTool 层,但 canUseTool 当前不分 agent(对所有调用一视同仁地按 denylist 拒)即可覆盖 subagent,**无需读 `agentID`**(denylist 是全局的,不因 agent 而异)。**动手前先跑一个 denylist `Write` + 让 subagent 尝试 Write 的实测**,确认哪条路兜底,结论记 §7。

### E. denylist 挡不住等价操作(必须对用户写明,§5 红线的具体形态)
denylist 某工具 ≠ 阻断等价能力——`Bash` 内 `grep`/`find` 可替代 `Grep`/`Glob`,shell 重定向(`echo > file`)可替代 `Write`。故 denylist `Write` 只让 `Write` 工具不出现在清单,**不阻断 `Bash` 写文件**。web 编辑器 UI(PR-C)与本 PR 描述必须对用户写明「**配置层非安全边界,denylist 不阻断 Bash 等价操作**」,否则 e2e 的「Write 不在可用工具」会给「写已被隔离」的错觉。禁 `Bash` 才是真边界但严重损可用性——属搁置的严格级隔离,不在 M-3。

### 3.5 provider 矩阵(只 Claude 消费,其余无害忽略——已核实)
生产有 **5 个真实 provider**(`apps/server/src/provider/builtInDrivers.ts:51`,非「Claude + mock」):

| Provider | 工具/权限机制 | per-tool allowlist/denylist | toolPolicy 行为 |
|---|---|---|---|
| **Claude** | Claude SDK `canUseTool` + queryOptions(会话路径当前**未用** disallowed/allowedTools,仅 probe `ClaudeProvider.ts:568` 用过) | **SDK 支持**(本 PR 目标) | **消费**(§3 B 双注入) |
| **Codex** | approval policy + sandbox(`CodexSessionRuntime.ts:266` 由 runtimeMode 推导) | 无 | 无害忽略 |
| **Cursor / Grok** | ACP 逐请求 `session/request_permission`(`CursorAdapter.ts:231` / `GrokAdapter.ts:470`) | 无 | 无害忽略 |
| **OpenCode** | 按**类别** ruleset(bash/edit/webfetch…,`opencodeRuntime.ts:216`,只由 runtimeMode 驱动) | 仅粗粒度类别,非按工具名 | 无害忽略 |

- **无跨 provider 共享工具抽象**:`canUseTool`/queryOptions 是 Claude SDK 独有,其余各走原生协议。→ 本 PR 的双注入**只可能**落 Claude。
- **加 `toolPolicy?` 到共享契约安全**:`ProviderSessionStartInput` 是全 provider 共用输入,分发点 `ProviderService.startSession`(`ProviderService.ts:594`)用 `...input` 展开传给每个 adapter;非 Claude 的 4 个 adapter **从不引用 `input.toolPolicy`、也不拒绝未知字段** → 无害忽略、不报错。
- **现成先例**:`ProviderSessionStartInput.approvalPolicy?` / `sandboxMode?`(`provider.ts:57-58`)已是 optional 共享字段且**无任何 adapter 直接读**——「共享 input 上的 optional 字段被全体 adapter 无害忽略」是既成事实,`toolPolicy?` 照搬。(⚠ 注意 `runtimeMode` **不是**此先例——它是**必填**且被**全体** adapter 消费;别拿它论证「其它 provider 忽略」。)

## 4. PR 边界与依赖
- **本 PR = PR-B(toolPolicy 全链 + adapter 双注入 + bot 两 pin)**,单 PR。契约跨 contracts/server/bot;手测编辑 settings.json 的 `feishuChatDefaults.toolPolicy`。**只 Claude adapter 消费**——见下 §3.5 provider 矩阵(其余 4 个真实 provider 有各自原生权限机制但**无 per-tool allowlist/denylist**,`toolPolicy?` 作为共享 optional 字段被它们无害忽略)。
- 流程:实现 → 多维对抗审查(**workflow**,见 `review-fanout-prefer-workflow`)→ 修阻断项 → 用户确认 commit/PR → 真连接 e2e → 合入。
- **后续 PR-C**(叠在 PR-B 上):web 三字段编辑器(commands / workspaces / toolPolicy)+ §5I 首版增量(density 收编 + 危险命令确认);沿用 `FeishuSettings.logic.ts` 纯逻辑 + `normalizeConfig` picker==bot 惯例。⚠ 上级 §4 已点明 PR-C 实际跨 web+契约+bot 三层(density 收编需契约新字段 + bot 迁读、危险命令确认是纯 bot handler),施工时按需再拆——**不在本 kickoff 范围,仅备忘**。

## 5. 红线(不可弱化;承主 kickoff §7 + 上级 §5 全部)
- `callbackAuth.ts` 密码学字节级不动;`payload.o` 布局/取值不动(PR-B 不碰审批链)。**initiator per-turn operator 钉死承重件不得因 PR-B 触碰 turn/建线程路由而弱化**。
- **不做文件路径 sandbox**(需求 3 搁置);**toolPolicy=配置层非安全边界**——PR 描述不得给「已隔离」错觉。**denylist 不阻断 Bash 等价操作**(grep/find 替代 Grep/Glob、shell 重定向替代 Write),须对用户写明(§3 E)。
- **不破 headless/CLI/web**:`toolPolicy` 缺省(absent)时,adapter **不设 `allowed/disallowedTools` key**,对桌面/web/CLI **零行为变更(字节级)**;新契约字段全 `Schema.optional`(前后兼容,其它 driver round-trip 不丢)。bot 两 pin 仅作用飞书入站建线程路径。行为有意变更须 PR 明示。
- **canUseTool denylist 必须插在 full-access 短路(`ClaudeAdapter.ts:3292`)之前**,否则 p2p(pinned full-access)线程 denylist 死掉。
- **SQL 持久层不可漏(§2.2.1)**:toolPolicy 必须贯穿迁移 + repository INSERT/SELECT + row schema + snapshot query(8 处)+ session-set reducer(:1003),否则真实路径静默 no-op。单测必须含 SQL round-trip,不能只测内存 reducer。
- **DB 迁移只增列不改列**:新迁移仅 `ADD COLUMN tool_policy_json TEXT`(nullable),不改动 `runtime_mode` 等既有列;向后兼容(旧 thread 该列 NULL = toolPolicy absent = 不限)。
- 不改 `OrchestrationShellSnapshot` schema;toolPolicy 新增字段只加在 turn-start 管道契约(`ThreadCreateCommand` / `ThreadTurnStartBootstrapCreateThread` / `ProviderSession*`)+ 其 SQL 投影列。
- **键粒度**:policy config(含 `toolPolicy`)取值一律 **bare chatId**(`effectiveChatConfig` 键),不得误用 composite chatKey。
- M-1/M-0 语义不回退;env scrub 7 键不动;`toBindingIdentity` 不掺 owner;server-managed 生命周期/打包入口/bot-binding 不碰。
- **ClaudeProvider.ts:568 探针 `allowedTools:[]` 不动**(与主执行无关,误改会破账号初始化)。

## 6. e2e runbook(真连接)
- **可复用环境**:home `/Users/lizhipeng/.t3-feishu-m0`(已 binding + provisioned app 含 `im:chat:readonly` + web 登录态;settings.json 当前干净基线 = binding + `feishuChatDefaults.approvalMode:initiator`)。启动:被测分支 worktree 起 `T3CODE_HOME=/Users/lizhipeng/.t3-feishu-m0 T3CODE_PORT=3773 node apps/server/src/bin.ts serve`;**bot 由 server-managed 自动 spawn**(凭证走 RPC、pairing token 每次 spawn 现签,均免手动);唯一手动 = 浏览器 pairing `node apps/server/src/bin.ts auth pairing create --base-dir <HOME> --base-url http://localhost:3773`,**浏览器认证走 3773**(静态 apps/web/dist,别另起 5733);**测未合入 web 先 `cd apps/web && pnpm exec vp build` rebuild dist**。细节见 memory `feishu-bridge-e2e-pairing-token`。**起 server 后先校验环境假设**:`/whoami` 或 web 登录页确认 binding 仍有效(app scope/web 登录态不落盘,不可仅凭目录存在断言可用)。
- **M-1 语义注意**:bot 不自动建 project——一律先 `/workspace`。
- **手测配置回路**:在 web 编辑器(PR-C)落地前,直接编辑 `<home>/userdata/settings.json` 的 `feishuChatDefaults.toolPolicy`(`fs.watch` live-refresh 即时生效)验证。
- **验证点**:
  1. 群配 `toolPolicy:{mode:"denylist",tools:["Write"]}` → Write **不出现在可用工具**(SDK disallowedTools)且 canUseTool 同判拒(**注:此仅证明 Write 工具不在清单,非证明写文件被阻断——`Bash` 重定向仍可写,§3 E**)。
  2. **p2p(full-access)下 denylist 仍生效**(证明穿透短路 + canUseTool 插点在 `:3292` 之前有效)。
  3. `toolPolicy:{mode:"allowlist",tools:[...]}` 只放行名单内工具;**allowlist 是否需保底放行 `AskUserQuestion`/`ExitPlanMode` 等控制类工具避免流程死锁**——实测决定(§7)。
  4. **缺省 toolPolicy 时桌面/web/CLI 工具集不变**(no-op 回归,验字节级不破)。
  5. **subagent 实测**:Task 起的 subagent 调不到被禁工具(§3 D,确认哪条路兜底)。
  6. **create-time pin(不是 live-change)**:改 `toolPolicy` 后**新建 thread**(新 `/workspace` 会话 / 新话题)按新策略生效;**已存在 thread 保持建线程时钉死的策略不变**(与 runtimeMode 对飞书行为一致,§3 D-live 的已知局限)。⚠ **不要期望「跑着的 thread 改配置即重启」**——那需新 mutation 路径,不在最小 PR-B。
  7. **SQL round-trip**(BLOCKER 防线):建线程后 kill+重启 server(或直接查 `projection_threads`/`projection_thread_sessions`),确认 toolPolicy 从 SQL 读回非 `undefined`——防「只加契约字段漏 §2.2.1 SQL 层 → 内存单测过但真实路径静默 no-op」。
- **收口**:kill server;home 保留给后续;settings.json 复原为干净基线(移除手测的 toolPolicy)。

## 7. 待确认(实现中定或问用户)
- ~~**toolPolicy 初期仅 Claude provider** vs 其它 provider 报「不支持」~~ **【已核实 · 定】**:只 Claude 消费,其余 4 个真实 provider(Codex/Cursor/Grok/OpenCode)**无害忽略、不报错**(§3.5;`approvalPolicy?`/`sandboxMode?` 先例)。**无需**为非 Claude 加「不支持」报错分支。(可选后续:web 编辑器 PR-C 在群选了非 Claude 模型时提示「toolPolicy 仅 Claude 生效」,非本 PR。)
- **SDK allowlist 语义**:`allowedTools` vs `tools` 哪个是 SDK 的真「白名单闸门」(实测)。
- **allowlist 保底放行**:控制类工具(`AskUserQuestion`/`ExitPlanMode`,已在 canUseTool 短路前特判 `:3266`/`:3270`)是否需在 allowlist 模式无条件放行,避免流程死锁。
- **subagent 继承路径**:`disallowedTools` 是否下传子上下文(实测),决定是靠注入点 1 还是 canUseTool 兜底(§3 D)。
- **live-change 是否纳范围**(§3 D-live):最小 PR-B 采「create-time pin」(改配置仅影响新建 thread);若要 running-thread live-change,需二选一——① 新增 `thread.tool-policy.set` 命令全链(镜像 runtime-mode.set)+ 飞书 watcher dispatch;② turn.start per-turn 重注入 + reactor re-assert(违背 INERT 设计)。**默认①作为独立后续 PR,先问用户是否本 PR 就要**。
- **SQL 列形态**:`tool_policy_json TEXT` + JSON 编解码(镜像 `model_selection_json`);是否需 `projection_thread_sessions` 也加列(session round-trip 用),动手前按 §2.2.1 grep 确认。

## 8. 委派 / 闭环
- **Explore/Plan**(只读,file:line + 结论):动手前复核 §2.2 全链锚点(尤其 `ClaudeAdapter.ts` full-access 短路 `:3292` 与 queryOptions `:3443-3481`、`ProviderCommandReactor` 重启 gate `:517/534` + `resolveThread` `:314`、`chatThreadMap.ts` 两 pin、`Layers/` 路径、client-runtime commands.ts、键粒度 bare chatId);**必查 §2.2.1 SQL 持久层**(`grep -rn "runtime_mode\|model_selection_json" apps/server/src` 找齐迁移/`ProjectionThreads.ts` INSERT+SELECT+row schema/`ProjectionSnapshotQuery.ts` 8 处/`ProjectionPipeline.ts:1003` session-set),确认 toolPolicy 嵌套对象走 JSON 列范式。
- **Test**:`pnpm --filter @t3tools/feishu-bot run typecheck`、server/contracts/client-runtime typecheck、`pnpm exec vp check`(改动子目录)、单测(effectiveChatConfig.toolPolicy 贯穿 / **SQL round-trip 建线程→写→读回非 undefined** / adapter 注入点 1 缺省 no-op / canUseTool 短路上方插点 / bot 两 pin 取值 / create-time pin 而非 live-change)。
- **Review**:多维 + 对抗(**用 Workflow,见 `review-fanout-prefer-workflow`**;维度见下必审规则)。

## 【kickoff 必审 · 自传播规则】
本设计文档交付前**必须**多维对抗审查(**优先 Workflow**,`review-fanout-prefer-workflow`):① **代码事实**——file:line 逐条对真实 main(`caf32408`)核验(尤其 `orchestration.ts` ThreadCreateCommand/Bootstrap runtimeMode 锚 / `decider.ts` thread.created 唯一产出点 + 勿误锚 runtime-mode.set / `Layers/ProjectionPipeline.ts` `:602`+`:1003` + `Layers/ProviderCommandReactor.ts` 投影/重启 gate/`resolveThread` `:314` / **§2.2.1 SQL 持久层:迁移 010/006 + `ProjectionThreads.ts` INSERT `:38`/SELECT `:102`+`:130` + `ProjectionSnapshotQuery.ts` 8 处 runtime_mode** / `provider.ts` Session 两契约 / `ws.ts:834` bootstrap 转发 / `client-runtime/…/commands.ts` `...input` 展开 / `ClaudeAdapter.ts` full-access 短路 `:3292` + queryOptions `:3443-3481` 无 tools key + canUseToolEffect 不读 agentID / `chatThreadMap.ts` 两 pin + 占位卡排除 notices.ts:113/turnRunner.ts:228/observeMirror.ts:1046 / `chatConfig.ts` toolPolicy 字段 :31 + bare chatId / `bridge/turnRunner.ts:180-186` turn.start runtimeMode INERT 注释);② **范围完整**——对照上级 §3.3 A-E 无遗漏无误分类,**「文件隔离搁置」与「toolPolicy=配置层非安全边界」边界没有被混淆或悄悄扩权**,full-access 短路陷阱(§3 B / §5)与 denylist 非安全边界(§3 E)已点明,subagent 覆盖措辞已纠正(canUseTool 当前不读 agentID),**§2.2.1 SQL 持久层承重跳没被漏(否则真实路径静默 no-op)、§3 D-live 的 live-change 不成立已如实降级为 create-time pin(不虚构「复用 runtimeModeChanged 范本」)**;③ **自包含**——memory/文档引用真实(尤其范围红线归属:sandbox 搁置在 `feishu-bridge-per-chat-config-kickoff.md` §3.2,非 desktop kickoff §3.2)、runbook 可执行、红线齐全(callbackAuth 字节级不动、payload.o 承重件、不做文件 sandbox、缺省 no-op 字节级、不改 shell snapshot schema、键粒度 bare chatId、canUseTool 插点在 :3292 之前、SQL 持久层不可漏、迁移只增列)、待确认项已在 §7 点明。修掉阻断项再交付,并把**本规则原样写进**衍生的下一里程碑 kickoff。
