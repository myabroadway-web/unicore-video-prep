# 下一条商业视频 · 事实底稿（W1 修订版 rev7）

| 项 | 值 |
|---|---|
| 版本 | `next-commercial-video-2026-12-w1-rev7` |
| 日期 | 2026-12-12 |
| schema | `content-facts/v1` 的 Markdown 表达（机器可读版随 W2 落 `*.facts.json`） |
| 用途 | 为下一条 60 秒商业片提供**可追溯的事实底座**；本文件不放行的数字与情节，一律不得进脚本 |
| 上游决策 | D1 换音色（3 个盲听包必须含 longanlufeng，按该音色单独校准语速）｜D2 有条件允许真实案例，严禁伪造｜D3 新片单镜 1.2–9s，仅限本项目，不动全局 G06 |
| 本轮拍板 | U1 删除漏单率对比｜U2 本轮取消 3 秒实测｜U3 永久删除"人工首响 4 小时"｜U4 删除省人算账｜U5 暂不依赖客户素材｜**W2 暂不放行** |
| 本文件边界 | 本轮只做**只读核查 + 底稿修正**：未启动服务、未跑测试、未改产品代码、未渲染、未改 R2.2、未动 G08 与全局门禁 |

> **rev2 修订原因**：第一版第 1.7 节写"调度器仅营业时段运行"，第 6 节却安排"23:41 进线 → 01:41 自动接管"。二者自相矛盾。上一轮把故事改成代码能证明的版本，而不是为了让故事成立去改代码。
>
> **rev3 修订原因**：rev2 第 6 节第 4–7 镜把两条不同的产品流程接成了一条故事线——①「客户发来消息 → AI 生成回复 → 审核 → 外发」走 `LeadMessageService`；②「系统扫描沉默客户 → 生成跟进内容 → 创建主动跟进待审卡」走 `ProactiveSalesService`。用①的卡片、按钮、审批记录去证明②，属于证据错位。该轮完成第 6 节重写（连带修正 1.3.2 里被证伪的两行）。
>
> **rev4 修订原因（最后一轮事实收口）**：只修三处。①镜头 2 删掉"这个点没人守着"这类不可证描述，并把生成/入队/真机成功三件事分开；②新增 **6.2.1** 逐字段核查待审卡在 `FeedCard.vue` 里到底显示什么（结论：「客户原话」对主动跟进卡是硬编码占位串「（主动跟进）」，不是客户发言）；③新增 **6.2.2** 把"点击发送／入队／真机执行／取得回执"四态分开，并修正上一版把 `status="sent"` 当送达凭据的错误。
>
> **rev5 修订原因（全文口径一致性清理，未新增审计范围）**：rev4 只在第 6 节建立了四态口径，旧章节仍残留与四态冲突的概括。本轮只对齐文字，不动任何已核实的事实与镜头设计：①1.3.1 删掉"点一下就发出去了"，改为"提交外发任务 → 真机异步执行 → 只有成功回执才可说引擎确认已上屏"；②1.2.4 把"客户半夜发消息，系统当场就回了"改为"系统继续处理这一条：生成回复、交给手机外发"，并把"回复已上屏发出"限定在拿到真机成功回执之后；③1.3.2 及 6.2 中"真实外发调用 / 成功外发 / 外发成功后"等概括统一改为"调用外发接口并提交任务，后续由真机异步执行"。**未启动服务、未跑测试、未发消息、未渲染、未改产品代码、未启动 W2。**
>
> **rev7 修订原因（两处路径口径修正，第三次也是最后一次收口）**：rev6 已确认"流程乙没有 `message_id`、回执写不回时间线"，但第 6.2 节第 5、6 问仍按流程甲写结论。本轮只改：①第 5 问把"四处记录"拆成流程乙实际产生的四项，并点明没有第五项（回执）；②第 6 问明确"流程乙看不到成功记录"，把回执显示能力单独标注为流程甲所有；③第 4 节"点一下发出去"改为"有审批入口，点击后提交外发任务"；④连带把镜头 6 标注里"若拿到④可升级"改为"本路径④不可达"。**镜头 7 维持"已提交"方案（老板拍板：不等 `message_id` 修复，不追求"结果可查"）；未启动服务、未跑测试、未发消息、未上真机、未改产品代码、未启动 W2。**
>
> **rev6 修订原因（语义层收口，只改三处 + 一处连带纠正）**：rev5 靠关键词检索，漏掉了不含关键词但语义相同的句子。本轮只修：①能力表第 12 项"即时处理并回复"→"可即时生成回复并提交外发任务，真机是否执行成功/是否取得回执必须单独确认"；②1.2.3 流程行"外发"→"提交外发任务，后续由真机异步执行"；③镜头 7 旁白"发出去的每一句，都留在对话里"→"每一次处理都留着记录——这一条，已经提交给手机"。**连带纠正（实读新发现，非扩大审计）**：镜头 7 走流程乙，`WechatOutboundService.java:119` 入队时 `message_id` 传 `null`，`findMessage(:585-594)` 返回 null，`syncMessageDelivered/Failed/Uncertain` 全部早退 → **该路径时间线永远拿不到「✅ 已送达」**，失败只出驾驶舱 `alert` 卡（`:578`）。因此 6.2.2④ 与 6.4 第 5 条同步标注"回执仅对带 `message_id` 的路径成立"。**未启动服务、未跑测试、未发消息、未上真机、未改产品代码、未启动 W2。**

---

## 0. 判定口径（本文件所有结论都按这四级）

| 级别 | 定义（严格） |
|---|---|
| **A 已上线** | 有生产部署配置 / 生产库迁移 / 可访问入口的证据 |
| **B 可运行** | 有 API 路由 + 数据库落库 + 调用方，链路闭合，但**未见公网生产部署证据** |
| **C 仅代码存在** | 有类/函数，但无路由、无调用方、或不落库 |
| **D 尚未实现** | 只有 TODO / 文档 / 设计稿 |

事实可用性另用三档：**可用**（可直接上屏）｜**可演示**（可以录屏/实测后再上屏）｜**BLOCKED**（证据不足，禁止上屏）。

---

## 1. 产品能力与证据对应表

> 依据：`unicore-biz` 等后端仓库代码实读（文件:行号可复核）。**代码存在 ≠ 对外已上线**，本表严格区分。

| # | 能力 | 判定 | 代码证据 | 对外可说的边界 |
|---|---|---|---|---|
| 1 | 企业微信进线接入 | **A 已上线** | `unicore-biz/src/main/java/com/unicore/biz/controller/WecomCallbackController.java:34,114,181,272`（真实回调 → 落 `biz_lead`/`biz_message` → `publishEvent`）；`.env` 已配 `WECOM_INBOUND_TENANT` | 可说"企微进线已接"，**不可**说"全渠道接入" |
| 2 | 抖音私信接入 | **C 仅代码存在** | `service/douyin/DouyinDmService.java:65,258-265`：`app-secret` 默认空，发送仅落 `pending_credentials`；验签默认密钥 `douyin_dm_2026_demo` | **不可**说"接了抖音"。当前只具备回调验签骨架 |
| 3 | 微信客服接入 | **D 尚未实现（关闭）** | `service/WecomKfService.java:58,92`：`enabled:false`，corpId/secret 为空即整体关闭 | **不可**提 |
| 4 | 小红书进线 | **D 尚未实现** | 全库 grep `xiaohongshu\|xhs\|小红书` 零命中 | **不可**提 |
| 5 | 个人微信进线（真机巡检） | **B 可运行** | `scheduler/WechatInboundPatrolScheduler.java:94,130` 每 5s 巡检真机；巡检时段 `08:00-22:30`（`WX_INBOUND_ACTIVE_HOURS`） | 可说"真机巡检"，须限定在有设备的环境，且**不可**说 22:30 之后还在巡检 |
| 6 | 线索自动分配 / 派单 | **B 可运行** | `controller/AgentsController.java:748`（`POST /dispatch`，支持 `dry_run`）；`service/AgentDispatchService.java:107,121,527,626,640`；落库 `entity/AgentDispatchLog.java:20-59`，`lead.agent_id` 回写 `:183` | 可说"自动分流并落库、可查谁接的"。**不可**说"客户可自定义规则"——4 种策略是**硬编码**（`:50`），无规则表 |
| 7 | 超时未跟进自动接管 | **B 可运行，但受营业时段硬门禁** | `scheduler/ProactiveSalesScheduler.java:45-52,57,109,127-128,136-152`（**只在 9–20 点执行**）；`service/ProactiveSalesService.java:97-102,393-395,399,453-482,464-465`（金卡 2h / 专员 12h 未首触即接管，计时起点=线索创建时间）；`LeadMessageService.java:460-501` 建待审卡 | 只能说"**营业时段内**、超出门槛的线索会被 AI 挑出来写第一句话，并推给老板审"。**不可**说"凌晨自动接管""全天候自动跟进"（见 1.2） |
| 8 | 首次响应时长统计 | **D 尚未实现** | `entity/Lead.java`（无 `first_response_at`）；全库 grep `首次响应\|响应时长\|first_response` 零命中 | **致命**：产品自身没有这个指标，所以"人工 4 小时 vs 系统 3 秒"在这个产品里无法自证。已按 U3 永久删除 |
| 9 | 漏单率 / 转化率 / 漏斗 | **B 可运行（真实聚合）** | `controller/DashboardController.java:591-653`（`lost_rate`、`avg_follow_days`、漏斗由 `countByTenantId*` 实时算）；`service/AgentPerformanceService.java:123,135,228` | 可说"后台能算漏单率和转化率"，**但**只能报"我们后台算出来的数"，不能报行业对比数 |
| 10 | 多租户计费（AP 原子扣减 + 幂等） | **B 可运行** | `service/ApBillingService.java:102-116`（Redisson 锁 + 单 SQL 原子扣减）、`:132-140` 落 `transaction_flow`；幂等键 `V5__direct_charge_idempotency.sql`、`V6__recharge_idempotency.sql` | 可说"不会重复扣费"（有幂等键实证） |
| 11 | 租户数据隔离（RLS） | **C 仅业务层过滤** | `deployment.md:37` 明示"PostgreSQL RLS 列为 P1 演进项（尚未实现）"；现仅 `TenantContext.getTenantId()` | **不可**说"数据库级隔离" |
| 12 | AI 销售 / 客服员工（入站自动回复） | **B 可运行，且无营业时段门禁** | `listener/NewMessageEventListener.java:90`（`@Async("webhookExecutor")`）、`:207-228`（生成 → 落库 → 提交外发任务）；`service/AgentReplyService.java:73,161`；事实闸门 `service/agent/prompt/ReplyFactGuard.java` | 可说"进线消息可**即时生成回复并提交外发任务**，不区分上下班"；**真机是否执行成功、是否取得送达回执，必须单独确认**。**不可**说"等于把线索接管了"（见 1.2.3） |
| 13 | AI 内容运营员工 | **B 可运行** | `service/ContentEngineService.java:112,150`（出选题/脚本）、`:503`（排期发布） | 可说"能出选题与排期" |
| 14 | 公网生产部署 | **D 未见证据** | 无 nginx / 域名 / 公网配置；`unicore-h5/vite.config.js:6` 仅代理 `localhost:8091`；`unicore-v2026-core/docker-compose.yml` 为单机常驻 | **不可**说"已服务多少家企业"——没有任何生产部署证据 |

### 1.1 明确被标为 demo / mock / fixture 的资产（不得作为客户证据）

```
DemoService.java:54            fallback mock 线索
MockVoiceCallProvider.java:14  模拟外呼
SandboxController.java:242     沙箱表单
SandboxReportService.java:21   沙箱报表
Lead.java:73                   is_mock 列（库表自带"这是假数据"标记）
unicore-h5/src/api/mock.js     前端 mock
unicore-h5/src/api/dashboard.js:7-9,18-20   前端 mock 驾驶舱 + mock 审批（演示若走 mock，卡片与"通过"都是假的）
demo_seed.sql / tmp_demo_seed.sql / .promo3/seed.sql
.env: UNICORE_SANDBOX_ENABLED=false, SANDBOX_*_demo
```

> **拍摄红线**：录屏必须连真实后端（`unicore-h5` 默认 baseURL `/api` → 真实 8091）。一旦落到 `api/dashboard.js` 的 mock 分支，画面里的"待审卡片"和"通过"就不是产品行为，属于伪造。

---

## 1.2 【问题 A】自动接管：运行条件与时间边界（只读核查）

### 1.2.1 代码事实（可复核）

| 事实 | 位置 | 原文要点 |
|---|---|---|
| 心跳注册时机 | `ProactiveSalesScheduler.java:75-78` | `@EventListener(ApplicationReadyEvent)`，启动后注册；每 5 分钟同步一次销售员工名单 |
| 节拍 | `:57`、`:127-128` | `interval-ms` 默认 `600000`（10 分钟）；`scheduleWithFixedDelay(..., Math.max(60000, intervalMs))`，最小 60 秒 |
| 起始相位 | `:54-55`、`:109` | `initial-delay-ms` 默认 `180000`；`phase = initialDelayMs + intervalMs * i / total`，多个员工错开 |
| 营业时段门禁 | `:136-138` | `beat()` 第一行 `if (!inBusinessHours()) return;` —— **直接返回，不进入任何接管逻辑** |
| 时段判定 | `:146-152` | `LocalTime.now().getHour()` 落在 `[startHour, endHour)` |
| 默认时段 | `:45-52` | `business-hours-only` 默认 `true`；`start-hour` 默认 `9`；`end-hour` 默认 `20` |
| 配置来源 | `unicore-biz/src/main/resources` 全目录 grep `proactive` | **0 命中**；`application.yml` 只有 `unicore.wx.*` 等段，**没有** `unicore.proactive` 子键 → 只能走代码默认 9–20 |
| 时区 | `application.yml` | 未设置 `spring.jackson.time-zone` 或 `user.timezone` → 用 JVM 默认时区（部署机本地时区），代码未显式固定 |
| 计时起点 | `ProactiveSalesService.java:464-465` | `Duration.between(lead.getCreatedAt(), now).toHours() < minHours` → **起点是线索创建时间，不是最后跟进时间** |
| 门槛值 | `:97-102`、`:393-395` | 金卡 `first-touch-min-hours-gold` 默认 **2 小时**；其他专员 `first-touch-min-hours-standard` 默认 **12 小时**；按 `AgentLevel` 取 |
| 候选条件 | `:453-482` | 来源必须以 `wecom`/`wechat` 开头；`status` 为空或 `CONTACTED`；有可寻址名称；**无客户档案**；**该线索没有任何"非失败"的 agent 消息**；归属该员工 |
| 额度 | `:568-575`、`:604-607` | 受每日额度与单轮预算约束，额度为 0 时即使命中候选也不发 |

### 1.2.2 五个直接回答

| 问题 | 结论 |
|---|---|
| **23:41 创建的测试线索，能否在 01:41 自动接管？** | **不能。** 01:41 只是"满 2 小时门槛"的时间点；20:00–09:00 期间每个心跳都在 `:136-138` 第一行返回，根本不会走到接管逻辑。 |
| **如果不可能，实际最早何时接管？** | 金卡档：**次日 09:00 之后第一个 10 分钟节拍**（心跳相位 = 应用启动时刻 + 3 分钟 + 员工序号错开，所以具体落在 09:00–09:10 之间，取决于服务启动时间）；专员档：门槛 11:41，**11:41 之后第一个节拍（11:41–11:51 之间）**。且这只是"最早"，还要过额度与候选排序，**不保证**恰好在第一个节拍被处理。 |
| **金卡 2h / 标准 12h 的计时起点是什么？** | `lead.getCreatedAt()`（线索创建时间），不是最后跟进时间、不是加好友时间。 |
| **调度器是否存在其他夜间执行入口？** | 自动触发的**没有**。手动/旁路存在，详见 1.2.3。 |
| **能不能把口径改成"夜间也有人接住首轮"？** | **不能这么写。** 夜间真正在跑的是"入站消息即时处理"，不是"接管线索"。两者在代码里是两条完全不同的链路，混写就是造假（见 1.2.3）。 |

### 1.2.3 夜间真的在跑什么（逐条澄清，避免再次混写）

| 组件 | 夜间是否执行 | 它做的事 | 能否称为"接管线索" |
|---|---|---|---|
| `ProactiveSalesScheduler.beat` | **否**（9–20 门禁） | 唤醒销售员工做首触 | — |
| `NewMessageEventListener`（`:90` `@Async`） | **是**，无时段判断 | 客户来消息 → 生成回复 → 落库 → **提交外发任务，后续由真机异步执行** | **否**。它是"接住一条消息"，不是"接管一条无人跟进的线索" |
| `WecomOutboundTaskScheduler`（`:100,131,211`） | **是**，固定轮询 | 把外发队列交给真机发送 | 否。且真机离线就发不出去 |
| `WechatInboundPatrolScheduler`（`:94,130`） | **否**（`08:00-22:30`） | 巡检真机会话 | 否 |
| `DashboardDeferScheduler`（`:28`，60 秒） | **是** | 把到期的 `deferred` 卡片恢复 `pending` | 否 |
| `FishpondCruiseScheduler`（`:59`，cron `0 20 * * * *`） | **是** | 整点 20 分巡鱼塘、产出线索/卡 | 否。不等于首触接管 |
| `JobTaskWorkScheduler`（`:32`，cron `0 5 9 * * *`） | **否**（每天 09:05） | 派工作给员工 | 否 |
| `POST /api/v1/agents/proactive/scan`（`AgentsController.java:89` → `ProactiveSalesService.java:210-240`） | **技术上可以**，但需**人工调用** | `scan()` 只判 `enabled`，**不判营业时段** | 可以，但这是"人点了按钮"，不是"系统自动"。**不能作为凌晨自动接管的证据** |
| `POST /api/v1/paperclip/heartbeat`（`PaperclipHeartbeatController.java:39-53` → `SalesAgentHeartbeatService.java:133-172`） | 是，无时段校验 | 处理**外部审批系统**回传的心跳/跟进动作 | **否**。需 Paperclip 已配置且带 taskId，不挑新线索做首触 |

> **结论一句话**：自动接管 = 营业时段内才会发生；夜间能自动发生的只有"消息被即时接住"。所以"01:41 自动接管"必须删掉，不能靠改文案蒙过去。

### 1.2.4 由此得到的可用 / 不可用表述

| 可以说（有代码） | 不能说（无证据或已被证伪） |
|---|---|
| "白天在线的时候，超过两小时没人开口的客户，系统会自己挑出来写第一句话。" | "凌晨两点它自己醒了，把客户接了过去。" |
| "上班后第一个节拍就把它捞出来，不用等人想起来。"（不写具体分钟） | "两小时后自动接管"（跨越 20:00–09:00 就不成立） |
| "夜里客户发来消息，系统会继续处理这一条：生成回复，交给手机外发。"（限入站消息；**只有拿到真机成功回执**才可说"回复已上屏发出"，否则只能说"已交给手机"） | "24 小时在线，全天候接管" |
| "加了微信一句话没说过的客户，它也知道该怎么开口。" | "所有渠道的线索都会在夜里被自动跟进。" |

---

## 1.3 【问题 B】老板审核：三级结论与代码证据（只读核查）

### 1.3.1 三级判定（老板要求必须分开说）

| 级别 | 结论 | 依据 |
|---|---|---|
| ① 已有待审卡片 | **成立** | 卡片会真实落库，`status` 默认 `pending` |
| ② 已有可用审批入口 | **成立** | 前端有三按钮，接口存在；点击后**调用外发接口并提交任务**，后续由真机异步执行——**不等于已送达**（四态见 6.2.2） |
| ③ 已验证完整审批闭环 | **不成立** | 无自动化测试覆盖"建卡→通过→状态变更→外发"，本轮也未启动服务跑过一次真机闭环 |

> 因此脚本最多只能写到"你在驾驶舱点一下，这条外发任务就提交了"，**不能**写"点一下就发出去了"，也不能写"已经跑通、零故障、全自动闭环"。只有时间线出现「✅ 已送达（引擎确认消息已上屏）」（`WecomOutboundTaskScheduler.java:618-637`），才可升级为"已经发出去了"——**而该回执事件只对带 `message_id` 的流程甲成立；流程乙不回写，只能停在"已提交"（见 6.2 第 5/6 问）**。

### 1.3.2 代码路径（逐段可复核）

| 环节 | 位置 | 事实 |
|---|---|---|
| 建卡（线索首触待审） | `LeadMessageService.java:460-501` | `DashboardCard`，`type="message"`，`priority="normal"`，标题「消息审核 · 公司名」，描述「待发送：…」，payload=`{leadId, leadMessageId, leadName, content, mode:"review"}`；同一线索已有 pending 卡则更新而不新建（`:469-485`、`:504-511`），避免刷屏 |
| 建卡（客户沉默跟进待审） | `ProactiveSalesService.java:780-825` | `type="message"`、`priority="medium"`，`DashboardCard.title` 存「主动跟进 · 客户名」，payload 含 `proactive:true`、`customerId`、`silentDays`、`intent`；同客户去重（`:784-792`）。**建卡前必须先 `createApproval` 成功（`:806`），未配置 Paperclip 时 `PaperclipApprovalClient.java:77-79` 抛错，`:742-749` 只记日志、不建卡** |
| 卡片标题在界面上实际显示什么 | `FeedCard.vue:11` + `:596-602` | **卡头用 `titleMap[card.type]` 重新取标题，`message` 类型显示「消息审核」，`DashboardCard.title` 里的「主动跟进 · 客户名」不上屏**；卡身 `:48-54` 显示 客户名 / 客户原话 / AI 拟回复（80 字截断，`:53`） |
| 实体与默认状态 | `entity/DashboardCard.java:11-38` | 表 `biz_dashboard_card`；`status` 默认 `"pending"`（`:28`）；代码中只出现 `pending` / `deferred` / `resolved` |
| 查询（列表） | `DashboardController.java:87` | `GET /api/v1/dashboard/feed` |
| 前端渲染 | `unicore-h5/src/components/FeedCard.vue:175-178` | `message` 卡三按钮：`拒绝` / `修改后发送` / `发送` |
| 前端调用 | `unicore-h5/src/api/dashboard.js:22`、`:56` | `POST /v1/dashboard/cards/{id}/resolve`、`POST /v1/messages/review/{cardId}/send` |
| 审批（线索卡） | `DashboardController.java:335-360` → `LeadMessageService.java:377-406` | `approve` → `approveCard` → 合规校验（`:396-399`）→ `deliver`（`:401`）→ 卡片 `resolved`（`:349-350`）；已发消息会被 409 拦截（`:392-394`） |
| 审批（主动跟进卡点「发送」） | `MessageReviewController.java:142-263` | **不走 `DashboardController`**：`:155-160` 按 cardId+租户取卡 → `:174-180` content 缺省时回退取卡片里存的 `agentReply` 全文 → `:210-226` 按 `customerId` 调 `wechatOutboundService.sendMessageToCustomer`（**只把任务入队，见 6.2.2②**）→ `:228-234` 落 OUTBOUND Message → `:236` `appendAgentReply` 进时间线（`status="sent"` 是**提交态**，`LeadMessageService.java:442`）→ `:245-246` 卡片 `resolved` → `:249-256` Paperclip 通过为 best-effort（失败只 warn，**不回滚已提交的外发任务**） |
| 审批（主动跟进卡点「拒绝」） | `DashboardController.java:405-429` → `PaperclipApprovalClient.java:157-169` | 该卡 `approvalId` 是 Paperclip 审批单、不是本地审批单，`:371-403` 分支不命中，直接落 Paperclip reject；未配置或不可连时 `:422-427` 把失败返回前端。**「否决」本轮不成立、不得上屏** |
| 审批（本地审批单 / Paperclip 通用分支） | `DashboardController.java:371-384`、`:412-414` | 本地审批单 → `LocalApprovalExecutor.execute`；Paperclip 审批单 → `paperclipApprovalClient.approve/reject`。适用于 `approval` / `outreach_batch` 类型卡，**不适用于线索消息卡与主动跟进卡的「发送」** |
| 后端副作用 | `LeadMessageService.java:401-403` | `deliver()` 返回 `code=0`（**即任务已提交、尚未真机送达**）就写时间线 `✅ 审核通过并已外发（审核人：老板）`。字面含"已外发"，但写在提交点；真机送达另由 `WecomOutboundTaskScheduler.java:618-637` 追加「✅ 已送达（引擎确认消息已上屏）」 |
| 权限边界 | `TenantInterceptor.java:20-44`；`DashboardController.java:208` | 只有租户级 Bearer 校验 + `findByIdAndTenantId`；**无 `@PreAuthorize` 角色校验** |
| 幂等 / 状态保护 | `DashboardController.java:204-433` | **不校验卡片当前是否为 `pending`**，已 `resolved` 的卡可被再次 resolve；只有消息层有 `sent` 409 兜底 |

### 1.3.3 仍然不能说的话

- 不能说「一链闭环已验证」——没有测试类覆盖（`unicore-biz/src/test` 内检索 `DashboardCard|resolveCard|dashboard/cards` 无命中），本轮也未运行服务。
- 不能说「点错了也没关系」——卡片层没有状态保护，重复点击靠消息层 409 兜底。
- 不能说「手机上随处可批」——前端有按钮，但没有已验证的移动端公网部署（第 14 项 D）。

---

## 2. 数字与承诺的逐项核查（按本轮拍板更新）

| 数字 / 承诺 | R2.2 用法 | 现有出处 | 本轮结论 | 处置 |
|---|---|---|---|---|
| 人工分配**漏单约 30%** | 对比柱状图左侧 | `lead-routing.facts.json:22` source.type=`brief`，ref 明写"非客户实测" | BLOCKED | **删除（U1，老板拍板）** |
| 系统分流**漏单 6%** | 对比柱状图右侧 | 同上 `:38-41` source.type=`assumption` | BLOCKED | **删除（U1）** |
| 自动分流耗时**3 秒** | 首屏金句 + 多镜 | `facts.json:74-80` 仅"产品能力口径"，代码无计时埋点 | 无实测支撑 | **本轮不得出现（U2 取消实测）**；如日后要用，需另行授权实测 |
| 人工首次响应**平均 4 小时** | 对比图核心 | `facts.json:108-115` 自注"按行业平均估算"；产品**无该字段**（1-8） | BLOCKED | **永久删除（U3），不补埋点** |
| **7 条待分配**、**5 条超时** | 屏幕特写 | 指向 `assets/local/demo/lead-table.png`（demo 截图） | 只能作界面演示 | 保留，但必须常驻"情境示意"标注，不得口播成客户现状 |
| 每月漏掉**30 单** | 算账段 | 由 100 条/月 × 30% 推算，输入本身是假设 | BLOCKED | **删除（U4）** |
| 省下**2 个人力** | 结果段 | 无 source | BLOCKED | **删除（U4）** |
| **24 小时**接住首轮 | 承诺句 | 无运行时长统计；且夜间销售心跳被 9–20 门禁拦住（1.2） | **证伪** | **删除**；原拟的替代表述"夜间也有人接住首轮"同样不准，一并作废 |
| 重复跟进**零次** | 结果段 | 无 source，无去重统计实现证据 | BLOCKED | **删除（U4）** |
| 金卡 **2 小时** / 专员 **12 小时** 未首触门槛 | 未用过 | `ProactiveSalesService.java:97-102` 代码默认值 | **可用（代码事实，非客户数据）** | 新增可用：可说"超过两小时还没人开口，系统会挑出来" |
| 营业时段 **9:00–20:00** | 未用过 | `ProactiveSalesScheduler.java:45-52` 代码默认值，无配置文件覆盖 | **可用（代码事实）** | 新增可用：可说"上班时间它才动手"，也可反过来当成诚实卖点 |
| 次日 **09:00 后第一个节拍**接管 | 未用过 | 由 `:136-152` + `:464-465` 推导 | **可演示，不可精确到分钟** | 只能说"上班后第一批"，具体时刻以真实录屏时间戳为准 |

### 2.1 公开可核验资料检索结果：**0 条**

- 检索词：`UniCore 壹控 AI 员工 中小企业 官网`（2026-12-12）
- 结果：返回的全部是同名无关主体（上海联核贸易、武汉独角兽壹号、深圳寰芯纪元、和芯星通等），没有任何一条与"壹控 AI 员工"产品相关。
- 仓库侧交叉验证：GitHub 账号 `myabroadway-web` 下只有交付仓与源码仓（私有），无公开产品站、无白皮书、无第三方评测。
- 结论：**当前不存在可对外引用的第三方公开资料**。任何"行业平均""据调研"的说法，在拿到具体报告（机构 + 报告名 + 页码 + 年份）之前，一律 BLOCKED。

---

## 3. 可以安全上屏的表述（白名单）

只允许以下三类：

1. **机制描述**（有代码 + 行号）：企微进线自动落库；进线消息会即时生成回复并**提交外发任务**、不分上下班（真机是否执行成功、是否取得回执另说）；按规则自动分流并留下"谁在几点接的"；营业时段内超出门槛的线索由 AI 挑出来写第一句话并推给老板审；扣费有幂等键。
2. **代码事实值**（不是客户数据）：金卡 2 小时 / 专员 12 小时门槛；营业时段 9–20；次日上班后第一个节拍才会动手。
3. **情境示意**（必须显式标注）：以"示意"角标 + 口播一句"以下为情境演示"呈现的典型场景，**不得**冒充实拍客户。

> 注意：白名单里**没有**"可实测指标"这一类了——U2 取消后，任何耗时数字都没有来源，进了脚本就是无证驾驶。

## 4. 禁止上屏的表述（黑名单）

- 任何客户数量、客户名称、客户评价、客户聊天截图（除非拿到书面授权且脱敏）。
- 行业平均水平、行业漏单率、"据调研/据测算"式数字。
- 全渠道接入、小红书接入、抖音已打通、数据库级租户隔离。
- "省 X 个人 / 月增 X 单 / 提升 X 倍"这类无基数推算。
- 把 demo 数据（7 条待分配、5 条超时）说成真实客户经营状况。
- **新增**：「凌晨自动接管」「全天候接管」「24 小时在线」「夜间也有人接住首轮」。
- **新增**：「人工首响 4 小时」「3 秒分流」（U2/U3）。
- **新增**：「一键通过，全自动闭环」（只能说"有审批入口，点击后提交外发任务"）。
- **新增**：把审核卡说成"系统自动发出"（默认要人点；不点不会发）。

---

## 5. BLOCKED 清单（按拍板更新）

| # | 项 | 卡在哪 | 本轮处置 |
|---|---|---|---|
| U1 | 人工漏单率 30% vs 系统 6% | 无出处，自注"非实测/假设" | **删除**（老板拍板） |
| U2 | 系统分流耗时 3 秒 | 无埋点、无实测 | **本轮取消实测**；不进脚本 |
| U3 | 人工首响 4 小时 | 产品无该字段 | **永久删除，不补埋点** |
| U4 | 省 2 人 / 月增 30 单 / 零重复 | 基数全为假设 | **删除** |
| U5 | 客户案例与素材 | 无授权素材 | **暂不依赖**；优先测试租户 + 真实界面 |
| U6 | "24 小时在线" | 无运行时长统计 | **已被证伪，删除**（见 1.2） |
| U7 | 凌晨自动接管 | 销售心跳 20:00–09:00 被门禁拦截 | **证伪，删除**。仅保留"手动触发接口存在"这一技术事实，不进脚本 |
| U8 | "几点几分接管" | 节拍相位与额度依赖运行时，代码只能推出区间 | **BLOCKED**（精确到分钟需运行验证，本轮不做） |
| U9 | 审批完整闭环 | 无测试覆盖、无运行时证据 | **BLOCKED**（只能说"有入口"，不能说"已验证"） |

**规则**：U1–U7 已定处置；U8/U9 未解锁前，脚本里不得出现任何接管时刻承诺与"闭环已验证"的说法。

---

## 6. 故事切入点（rev3：两条流程分开，八镜逐条重审）

> **本轮只做一件事**：把 rev2 第 4–7 镜里混在一起的两条流程拆开。老板原话："它们不是同一条链路，不能把第一条的卡片、按钮和审批记录，拿来证明第二条的主动跟进过程。"
>
> - **流程甲（入站消息）**：客户发来消息 → AI 生成回复 → 老板审核 → 外发。代码主体在 `LeadMessageService`。
> - **流程乙（主动跟进）**：系统扫描沉默客户 → 生成跟进内容 → 创建主动跟进待审卡 → 老板审批 → 外发。代码主体在 `ProactiveSalesService` + `MessageReviewController`。
>
> 本版：镜头 1–2 只讲流程甲；镜头 3–7 只讲流程乙；两条流程用的是**两位不同客户**，不剪成同一条线索的连续动作。

### 6.1 两条链路的真实走向（不得混用的边界）

| 环节 | 流程甲：入站消息审核 | 流程乙：沉默客户主动跟进 |
|---|---|---|
| 触发 | 企微回调 `WecomCallbackController.java:34,114` → `NewMessageEventListener.java:90`（`@Async`，**无营业时段门禁**） | 定时心跳 `ProactiveSalesScheduler.java:127-128`（每 10 分钟一拍，相位错峰）→ `ProactiveSalesService.java:210-251` |
| 生成 | `NewMessageEventListener.java:207-228` | `ProactiveSalesService.java:672-749`（构提示词 → 生成 → 事实守卫清理 → 直发或进待审） |
| 要不要人审 | 全托管直发，其余建审核卡（`LeadMessageService.java:86-140`） | 全托管直发，其余一律进待审（`ProactiveSalesService.java:729-749`） |
| 建卡 | `LeadMessageService.java:460-501`（`type="message"`，**无 `approvalId`**，payload 含 `leadId`） | `ProactiveSalesService.java:780-825`（`type="message"`，**`approvalId` 为 Paperclip 审批单**，payload 含 `proactive:true`、`customerId`） |
| 卡片落库 | `ApprovalCardHelper.java:44-62`（`dashboardCardRepository.save`，`status` 默认 `pending`） | 同一个方法 |
| 点「发送」 | `dashboardStore.sendMessageCard` → `POST /v1/messages/review/{cardId}/send` → `MessageReviewController.java:188-208`（有 `leadId` → `LeadMessageService.approveCard`） | **同一个接口**，走 `MessageReviewController.java:210-262`（无 `leadId`、有 `customerId` → 直接外发） |
| 时间线留痕 | `LeadMessageService.java:403` 写「✅ 审核通过并已外发（审核人：老板）」 | `MessageReviewController.java:236` → `appendAgentReply`，**提交时就写 `status="sent"`（`:442`），此时只代表"已提交/已入队"**。代码里确实存在回执事件（真机成功 `WecomOutboundTaskScheduler.java:634`「✅ 已送达（引擎确认消息已上屏）」、失败 `:602-606`、无法确认 `:609-615`），**但本路径写不进去**：`WechatOutboundService.java:119` 入队时 `message_id` 传 `null`，`findMessage(:585-594)` 返回 null 即早退；失败改用驾驶舱 `alert` 卡提示（`:578`）。**没有"审核人"字样** |

> **红线**：镜头 5 的卡片、镜头 6 的按钮、镜头 7 的时间线，只能引用**流程乙**这一列。甲列的证据只允许出现在镜头 1–2。

### 6.2 主动跟进卡：从创建到外发的完整代码路径（回答七个核查问题）

| # | 核查问题 | 结论 | 证据（文件:行号） | 证据等级 |
|---|---|---|---|---|
| 1 | 主动跟进卡是否真实显示在当前驾驶舱？ | **是，前提是 Paperclip 已配置**。卡片落 `biz_dashboard_card`（`status="pending"`），`GET /api/v1/dashboard/feed` 会把它查出来 | 建卡 `ProactiveSalesService.java:819-822` → `ApprovalCardHelper.java:44-62`；查询 `DashboardController.java:114`、`:176-196` | **B 可运行**；未配置 `paperclip.company-id` 时 `createApproval` 抛错（`PaperclipApprovalClient.java:77-79`），`ProactiveSalesService.java:742-749` 只记日志、**不建卡** → 此时 **BLOCKED** |
| 2 | 前端哪个组件展示它？ | `FeedCard.vue` 的 `card.type === "message"` 分支 | 卡头 `FeedCard.vue:11` + `:596-602`（**实际渲染标题是「消息审核」**）；卡身 `:48-54`（客户名 / 客户原话 / AI 拟回复，`:51` 截 50 字、正文截 80 字）；按钮 `:174-181` | **界面可拍**，但卡头文案与设计稿不一致，见 6.4 |
| 3 | 点击发送后调用哪个接口？ | `POST /api/v1/messages/review/{cardId}/send` | `FeedCard.vue:174-181` → `:528-541` → `api/dashboard.js:56` → `MessageReviewController.java:142` | **B 可运行** |
| 4 | 该接口实际执行哪个审批执行器？ | 既不是 `LocalApprovalExecutor`，也不走 `DashboardController` 任何分支；由 `MessageReviewController` 自己直接调外发服务 | `MessageReviewController.java:155-160`（取卡 + 租户校验）→ `:174-180`（content 缺省时回退取卡片里存的 `agentReply` 全文）→ `:210-226`（按 `customerId` 调 `wechatOutboundService.sendMessageToCustomer`） | **B 可运行** |
| 5 | 点「发送」之后，真实记录写在哪里？ | **流程乙（主动跟进，本片镜头 6/7 走这条）实际只产生四项**：①企微外发任务表 `biz_wecom_outbound_task`（入队）②`biz_message`（`direction="OUTBOUND"`）③线索对话时间线 `biz_lead_message` 里的**提交态** agent 消息④卡片 `resolved`。**没有第五项**：本路径任务不带 `message_id`（`WechatOutboundService.java:119` 入队传 `null`），`findMessage`（`WecomOutboundTaskScheduler.java:585-594`）返回 null，`syncMessageDelivered/Failed/Uncertain`（`:618-637`／`:596-606`／`:609-615`）全部早退 → **真机成功、失败、无法确认三种回执都不会落进这条对话时间线**；失败另走驾驶舱 `alert` 卡（`:578`）。流程甲（入站消息审核，`sendMessageToName(...,messageRefId)` 带 `message_id`）才有回执回写 | `WechatOutboundService.java:101/109 → 119 → 206/224`（入队 `taskRepository.save`；异步真发 `WecomOutboundTaskScheduler.java:100,131,211`）；`MessageReviewController.java:228-234`（OUTBOUND）；`:236`（`appendAgentReply`，`status="sent"` 为**提交态**）；回写早退点 `:585-594` | **B 可运行**；"提交态"与"送达态"是两件事，见 6.2.2 |
| 6 | 有没有证据证明前端能看到这条成功记录？ | **流程乙：看不到成功记录。** 前端对话时间线页只能看到 `status=sent` 的 agent 消息（**提交态**，提交那一刻写的），**看不到**真机成功、失败、无法确认这三种回执事件——本路径任务无 `message_id`，回写逻辑在 `findMessage` 处即返回 null。驾驶舱仍无审批历史，卡片 `resolved` 后从 feed 消失；失败时另出 `alert` 卡。**（对照：流程甲有回执显示能力——`message_id` 存在时，真机成功才追加「✅ 已送达（引擎确认消息已上屏）」，失败追加「❌ 发送失败：…」，无法确认追加「⚠️ 无法确认是否送达」；这条能力不能算到流程乙头上）** | 流程乙可见：`LeadsController.java:189`、`:245-255`；`MessageReviewController.java:236` → `LeadMessageService.java:439-442`；前端 `unicore-h5/src/api/leads.js:47-63`。流程乙不可见：`WecomOutboundTaskScheduler.java:585-594`（早退）、`:618-637`／`:596-606`／`:609-615`；`DashboardController.java:114` 只查 `pending` | **可拍，但只能拍"已提交"**；"谁审批的"与"真机结果"在本路径都不可拍 |
| 7 | 哪些步骤只有代码、哪些有可实际拍摄的界面证据？ | 只有代码：候选筛选、生成与守卫、额度与冷却、建卡前的 Paperclip 前置。需真机：真实送达回执。界面可拍：待审卡本体、三按钮、点发送后的 loading 与结果提示、对话时间线 | 见上各行 | 汇总见 6.4 |

**路径图（流程乙，一行一跳到下一行）**

```
ProactiveSalesScheduler.beat()                    每 10 分钟一拍，仅 9–20 点（:136-152）
  └─ ProactiveSalesService.scan()/wakeAgent()     只跑 enabled 的员工（:210-251、:262-292）
      └─ isCandidate(customer)                    有客户档案、备注名不是哈希串（:634-643）
          └─ bucket(customer, agent)              客户刚说话则让路；我方 48h 内说过则跳过；
                                                  最后活动 ≥ 金牌 2 天 / 专员 7 天（:831-858）
              └─ touchOne()                       构提示词 → 生成 → 守卫清理（:672-749）
                  ├─ 全托管 → 直接外发（:729-741）
                  └─ 否则 → queueForReview()      同客户去重（:784-792）
                        ├─ ensurePaperclipIssue() （:793、:935-945）
                        ├─ createApproval()       Paperclip 未配置则抛错（:806）
                        └─ createCard()           type=message、proactive=true（:808-822）
                              └─ GET /dashboard/feed          卡片上屏（DashboardController:114）
                                  └─ FeedCard「发送」（FeedCard.vue:174-181、:528-541）
                                      └─ POST /messages/review/{cardId}/send（MessageReviewController:142）
                                          ├─ 外发入队（WechatOutboundService:119-224）
                                          ├─ 落 OUTBOUND Message（:228-234）
                                          ├─ 进对话时间线（:236）
                                          └─ 卡片 resolved（:245-246）
```

**旁证（不进画面，但决定能不能拍）**

- **建卡 = Paperclip 已配置且可连**（`ProactiveSalesService.java:806`、`PaperclipApprovalClient.java:76-79`）。拍镜头 5 之前必须先确认这一点，否则现场根本不会有这张卡。
- **「拒绝」是另一条路**：`FeedCard.vue:175` → `resolveAction("reject")` → `DashboardController.java:405-429` → `PaperclipApprovalClient.java:157-169`。该卡 `approvalId` 是 Paperclip 单，`:371-403` 的本地审批分支不命中；Paperclip 不可用时 `:422-427` 把失败返回前端。**"否决"本轮不得上屏。**
- **卡身是摘要、外发是全文**：卡身显示 AI 拟回复的截断版（`FeedCard.vue:48-54`），实际发出的是 `agentReply` 全文（`MessageReviewController.java:174-180`）。

### 6.2.1 待审卡字段的实际显示（只读核查，不改前端）

对 `ProactiveSalesService.java:808-822` 写进卡片的字段，逐个核到 `FeedCard.vue` 的取值行：

| 界面元素 | 前端取值 | 主动跟进卡实际内容 | 结论 |
|---|---|---|---|
| 卡头标题 | `FeedCard.vue:11` → `titleMap[card.type]` | `message` → 「消息审核」 | 真实可见；`DashboardCard.title` 的「主动跟进 · 客户名」不上屏 |
| 客户名 | `:356` `customerName \|\| customer_name \|\| leadName \|\| '未知客户'` | 建卡写 `customer.getWecomRemarkName()`（`ProactiveSalesService.java:811`） | 真实客户备注名；**备注名为空时界面显示「未知客户」** |
| "客户原话" | `:51` `truncate(data.customerMessage, 50)` | 建卡**硬编码** `"（主动跟进）"`（`:812`，Paperclip 同步 `:803`） | **这是系统占位串，不是客户说过的话**。界面会出现「客户原话：（主动跟进）」，不得当客户发言解读，也不得改写成客户台词 |
| AI 拟回复 | `:53` `truncate(replyText \|\| '—', 80)`，`replyText = data.agentReply`（`:358`） | 建卡存**全文**（`:814`，注释明确"存全文，避免审核后发出被截断的 80 字版本"） | 卡身是**摘要（前 80 字）**，外发是全文；空值显示「—」 |
| 卡片描述 | `message` 分支不渲染该字段（`:48-54`） | 建卡写了「沉默 N 天｜意图｜内容前 50 字」（`:821`） | 该信息**只在后台库里，不在卡面上**；画面里看不到"沉默几天" |

> 结论：镜头 5 的卡面，能拍的是「消息审核 + 客户名 + 客户原话：（主动跟进）+ AI 拟回复前 80 字 + 三按钮」。不能拍"客户说过这句话"，也不能拍"沉默 N 天"——后者在卡面上不存在。

### 6.2.2 外发的四个状态（镜头 6 的硬边界）

| 状态 | 触发代码 | 界面能看到的 | 能不能说"客户收到了" |
|---|---|---|---|
| ① 点击发送 | `FeedCard.vue:528-541` | loading | 不能 |
| ② 外发任务入队 | `WechatOutboundService.java:101/109 → 119 → enqueue` → `taskRepository.save`（`:206/224`） | 卡片消失 + Toast「消息已发送」（`stores/dashboard.js:199` 固定文案） | **不能**。该 Toast 只对应接口返回 `code=0`，文案本身越界 |
| ③ 真机执行 | `WecomOutboundTaskScheduler.java:100,131,211`（3–30 秒轮询、无时段限制） | 驾驶舱无进度可见 | 不能 |
| ④ 取得结果/回执 | 成功 `:154-160` + `syncMessageDelivered`（`:618-637`）；失败 `:596-606`；无法确认 `:609-615` | **时间线系统事件**：「✅ 已送达（引擎确认消息已上屏）」/「❌ 发送失败：…」/「⚠️ 无法确认是否送达…」；**前提是任务带 `message_id`**（`findMessage:585-594`，流程甲走 `sendMessageToName(...,messageRefId)` 才有）。流程乙 `sendMessageToCustomer` → `enqueue(...,null)`（`WechatOutboundService.java:119`）**不带 `message_id`**，回执不写时间线，失败只出驾驶舱 `alert` 卡（`:578`） | **只有这一条可以拍成"发出去了"**，且仅限带 `message_id` 的路径；措辞上限是"已上屏"，不是"已读/已回复" |

> 三个陷阱：①`status="sent"` 在提交时就写入（`LeadMessageService.java:442`），不是送达凭据；②卡片消失与「消息已发送」Toast 只代表入队（`stores/dashboard.js:199`）；③`biz_message` 的 OUTBOUND 记录也只证明建了外发消息。**镜头 6 若拿不到第④条，就只能说"提交发送 / 已进入发送队列"。**

### 6.3 修订后的八镜（每镜事实依据 + 可拍性）

| # | 时间 | 画面 | 旁白 | 事实依据（文件:行号） | 标注 | 不得出现的说法 |
|---|---|---|---|---|---|---|
| 1 | 0–3s | 黑屏 → 手机亮起，23:41，企微里弹出一条**普通业务咨询** | "十一点四十一分，有人发来一条咨询。" | 企微入站回调 `WecomCallbackController.java:34,114` | **情境示意**（测试租户自建对话，角标常驻） | 不能说"问价 / 报价"（报价属关键节点，可能停审，见 1.2.3） |
| 2 | 3–9s | 后台：这条消息已落库、AI 回复已生成并交给手机外发；**只有拿到真机回执**，才切到客户对话里看到这条回复上屏 | "夜里收到的普通咨询，系统也能继续处理。" | 生成与外发 `NewMessageEventListener.java:90`（`@Async`，无时段门禁）、`:207-228`；入队 `WechatOutboundService.java:101/109→119→206/224`；真机执行 `WecomOutboundTaskScheduler.java:100,131,211`；送达回写 `:618-637` | **需真机在线**；拍到「✅ 已送达（引擎确认消息已上屏）」才可说"回复已发出"；只到入队就说"已经交给手机" | 删掉"没人守着 / 没人看手机"；**不得把生成、入队、送达混成一句"当场回了"** |
| 3 | 9–15s | 切到客户名单：一批加了微信、长期没说话的客户（**另一位客户**，不是镜头 1 那位） | "还有些人，加了你，就一直没再说话。" | 候选条件：`ProactiveSalesService.java:634-643`（有客户档案、备注名有效且非哈希串）、`:831-858`（客户刚说话则让给回复链路；我方 48h 内说过则跳过；最后活动 ≥ 金牌 2 天 / 专员 7 天）、`:302-314`（必须能解析归属销售） | **可拍**（测试租户数据，标"情境示意"） | 不能说"所有没联系过的客户都会被扫" |
| 4 | 15–24s | 次日上班时段，系统把符合条件的沉默客户筛出来，生成一条跟进内容，放进待办 | "上班后，它把这些客户筛出来，写好了第一句话——先放到你桌上。" | 时段门禁 `ProactiveSalesScheduler.java:45,48,51,136-152`；节拍 `:57,109,127-128`；生成与清理 `ProactiveSalesService.java:672-749`；进待审 `:742-749`、`:780-825`；额度 `:104-106` | **可拍**（以录屏时间戳为准） | 不能说"它自己开口了"；不能承诺"上班没多久就完成"（节拍相位、额度、候选排序都会影响） |
| 5 | 24–33s | 驾驶舱这张待审卡：卡头「消息审核」，客户名 + 「客户原话：（主动跟进）」+ AI 拟回复前 80 字 + 三按钮 | "它不替你说话。写好了，等你点头。" | 建卡 `ProactiveSalesService.java:808-822`；落库 `ApprovalCardHelper.java:44-62`；查询 `DashboardController.java:114,176-196`；字段映射见 **6.2.1**（`FeedCard.vue:11,48-54,174-181,356,358,596-602`） | **需真机 / 需 Paperclip 已配置**；建卡失败则本镜 **BLOCKED** | 不能说卡头是"主动跟进 · 客户名"；**不得把「（主动跟进）」当成客户发言**；**不得拍"沉默 N 天"**（卡面没有该字段）；不得用 `LeadMessageService.java:460-501` 那张卡冒充 |
| 6 | 33–44s | 拇指点「发送」→ loading → 卡片从待办里消失（**到这一帧只证明"已提交、已入队"**） | "你只做一件事：点头。" | ①点击 `FeedCard.vue:528-541` ②入队 `WechatOutboundService.java:119-224` + Toast 固定文案 `stores/dashboard.js:199` ③真机执行 `WecomOutboundTaskScheduler.java:100,131,211` ④结果回执 `:618-637`（四态见 **6.2.2**） | **只能拍到②**；**本路径④不可达**（任务无 `message_id`，回执不落时间线，见 6.2.2④），旁白止步于"已提交、已交给手机" | 不得说"客户已收到"；不得拿"卡片消失"或「消息已发送」Toast 当送达证据；不得说"否决也走通了"；不得说"闭环已验证"；不得把流程甲的回执事件算作本镜结果 |
| 7 | 44–52s | 打开这位客户的对话时间线：这条跟进记录（agent 消息，状态是**提交态**） | "每一次处理都留着记录——这一条，已经提交给手机。" | 时间线 `LeadsController.java:189`、`:245-255`；提交记录 `MessageReviewController.java:236` → `LeadMessageService.java:439-442`（`status="sent"` 为提交态）。回执事件确实存在（`WecomOutboundTaskScheduler.java:634/605/614`），但**流程乙这条不写回执**：`WechatOutboundService.java:119` 入队时 `message_id` 传 `null`，`findMessage(:585-594)` 返回 null，`:597-615`／`:618-637` 全部早退 → 本路径时间线只有提交记录，没有「✅ 已送达」；失败会另出驾驶舱 `alert` 卡（`:578`）。前端 `api/leads.js:47-63` | **可拍，但只能拍到"已提交"**；本镜不得以"结果都在这里"收尾 | 删掉"谁接的、几点接的、谁点的头"；**不得说"发出去的每一句都留在对话里"**；不得把 `status=sent` 当送达凭据；不得把流程甲才有的回执事件挪到流程乙；派单记录只在"员工详情 → 日志"（`AgentDetail.vue:565-587`）与开发者控制台（`DevConsole.vue:213,1071`），**不在驾驶舱** |
| 8 | 52–60s | 回到黑屏，一行字 | "看看你的线索里，哪些客户还没有被联系。" | 无承诺 | — | 不暗示已有经过验证的数量统计 |

### 6.4 仍然无法证明的镜头与表述（W2 不得写进去）

1. **镜头 5 的卡头文案**：`DashboardCard.title` 里存了「主动跟进 · 客户名」，但 `FeedCard.vue:11` 用 `titleMap[card.type]` 覆盖，界面实际显示「消息审核」。要按设计稿出画必须改前端——**本轮未获授权改产品代码**。二选一：拍真实的「消息审核」，或等授权后再改。
2. **"否决"**：拒绝链路强依赖 Paperclip（`DashboardController.java:405-429`、`PaperclipApprovalClient.java:157-169`），本轮没有任何可用配置证据 → 旁白与画面都删掉"否决"。
3. **"谁点的头 / 几点点的头"**：驾驶舱只查 `pending`（`DashboardController.java:114`），无审批历史页；主动跟进路径的时间线只写 `agent/sent`（`MessageReviewController.java:236`），不写审核人 → 该表述删除。
4. **精确到分钟的接管时刻**：节拍相位取决于服务启动时刻，加上额度与候选排序，代码只能给区间（9:00 之后第一个 10 分钟节拍起）→ 不写具体分钟。
5. **"已送达"**：`sendMessageToCustomer` 只是入队（`WechatOutboundService.java:119-224`），真实送达由 `WecomOutboundTaskScheduler` 异步执行 → **只有时间线出现「✅ 已送达（引擎确认消息已上屏）」才可称送达**（`:634`）；没拍到就只能说"已提交 / 已进入发送队列"。**补充（rev5 实读）：流程乙这条时间线根本不会出现该事件**——入队时 `message_id` 传 `null`（`WechatOutboundService.java:119`），`findMessage`（`:585-594`）返回 null，`:597-637` 三处回写全部早退；因此镜头 7 只能拍"已提交"，不能拍"结果都在对话里"。
6. **主动跟进情节的现场可复现性**：建卡前置是 Paperclip 可连（`:806`），本轮未验证该配置 → 镜头 5–6 的"可拍"仅指代码支持，不等于现场一定能出现这张卡。
7. **"已验证的沉默客户数量"**：产品没有对外展示的沉默客户统计口径 → 镜头 8 只能给邀请，不能给数字。
8. **"客户说过这句话"**：卡面「客户原话」对主动跟进卡是硬编码占位串「（主动跟进）」（`ProactiveSalesService.java:812`），不是客户发言；画面要如实呈现这个括号串，旁白不得替它编台词。
9. **"点一下就发出去了"**：卡片消失 + Toast「消息已发送」（`stores/dashboard.js:199`）只对应入队，不是送达；旁白止步于"已经交给手机"。
10. **`status=sent` 当送达凭据**：`appendAgentReply` 在提交时就写 `sent`（`LeadMessageService.java:442`），这是提交态；送达要看系统事件（`WecomOutboundTaskScheduler.java:634`）。

### 6.5 关键设计取舍（守住 D2 红线）

1. **删掉"01:41 自动接管"**。这不是文案问题，是代码不支持；保留它就等于让整条片子建立在假事件上。
2. **"夜里被接住"只指入站消息即时处理**，且限定在真机在线、非关键节点（报价/让价）的前提下；不得延伸成"线索被接管"。
3. **两条流程、两位客户**。夜里那条是普通咨询；次日那条是另一位沉默客户。绝不剪成同一条线索从夜间一路无缝进审批。
4. **主动跟进只能说"生成待审内容"**，不能说"它自己开口了"；什么时候生成只给区间，不给分钟。
5. **"一键通过"降级为"有审批入口"**。镜头只拍"点一下 → 卡片消失 → 时间线出现这条记录"，不喊闭环。
6. **不写"全天候 / 24 小时"**。反过来把"它只在上班时间动手，半夜是消息先接住"讲清楚，可信度更高。
7. **全片零百分比、零省人算账、零耗时数字**。故事靠"时间点 + 真实界面 + 记录"推进，不靠数字。
8. **"发出去了"必须是回执说出来的**。没拍到「✅ 已送达」就不升格。**且镜头 6、7 走流程乙，该路径不回写回执（见 6.2 第 5/6 问），所以这两镜的旁白上限就是"已提交"**；只有镜头 2（流程甲，带 `message_id`）才存在"拍到回执 → 可说回复已上屏"的可能。

---

## 7. 仍然 BLOCKED 的表述清单（W2 写脚本时的红线）

以下句子一旦出现在脚本、字幕、旁白、画面文字里，即为不合格：

1. 任何形式的"凌晨自动接管 / 半夜自动跟进 / 睡着也在接单"。
2. "24 小时在线 / 全天候 / 全年无休"。
3. "夜间也有人接住首轮"（与 1 同源，已被证伪）。
4. "人工首次响应 4 小时"及任何与之对比的句式。
5. "3 秒分流 / 秒级分配 / 即时派单"等耗时承诺。
6. "漏单率 30% / 6% / 少漏三成"及其他百分比对比。
7. "省 2 个人 / 月增 30 单 / 零重复跟进"。
8. "一键通过、全自动闭环、已跑通"。
9. 任何精确到分钟的接管时刻（"01:41""两小时后"）。
10. 把示意数据说成客户真实经营状况。
11. "它自己开口了 / 已经跟客户说了"——主动跟进只生成待审内容（`ProactiveSalesService.java:742-749`），发出与否取决于老板点不点。
12. "谁接的、谁点的头都留在记录里"——驾驶舱没有审批历史（`DashboardController.java:114` 只查 `pending`），主动跟进链路的时间线不写审核人。
13. "夜里来的客户，第二天被系统自动接着跟进"——把流程甲与流程乙剪成同一条线索，属于证据错位（见 6.1）。
14. "否决也走通了"——拒绝链路强依赖 Paperclip（`DashboardController.java:405-429`），本轮无配置证据。
15. 把卡面「客户原话：（主动跟进）」当成客户说过的话——该字段是建卡时硬编码的占位串（`ProactiveSalesService.java:812`）。
16. "点一下就发出去了 / 已发送成功"——卡片消失与「消息已发送」Toast 只对应入队（`stores/dashboard.js:199`）。
17. "时间线显示已发送就等于客户收到了"——`status="sent"` 在提交时即写入（`LeadMessageService.java:442`），与送达无关。

---

## 8. 本底稿明确没做的事

- 没有为了让故事成立去改调度器、营业时间、审批逻辑或任何产品代码。
- 没有启动本地服务、没有发测试线索、没有跑 U2 的 20 条计时。
- 没有编造任何客户、聊天记录、评价或经营数字；R2.2 的 9 个数字里 7 个被判 BLOCKED，本轮又删掉 5 个。
- 没有把代码里存在的功能写成"已上线"：14 项能力中仅 1 项判 A，4 项判 D，其余为 B/C。
- 没有渲染、没有改 R2.2、没有启动 W2–W6、没有动 G08 与全局门禁。
- 没有新增组件、没有改 G06。
- **rev7 补记**：本轮只把第 6.2 节第 5、6 问从"流程甲口径"改成"流程乙口径"，并同步第 4 节一句旧说法与镜头 6 标注。**镜头 7 维持"已提交"不动**（老板拍板）。流程乙无 `message_id` 导致真机结果无法回写时间线，已登记为产品侧后续优化事项，**本轮不授权改代码，未修**。
- **rev6 补记**：本轮只做语义层收口。实读确认了一个此前未被写明的边界：主动跟进路径（流程乙）的外发任务不带 `message_id`，因此真机结果**不写回对话时间线**，镜头 7 只能呈现"已提交"，不能呈现"结果"。这属于既有代码事实的补正，未新增任何核查动作、未启服务、未上真机。
- **rev5 补记**：本轮只做旧章节与 6.2.2 四态的口径对齐（改的是文字概括，没有新增核查、没有改镜头设计），仍未启动服务、未跑测试、未发消息、未上真机；因此全文任何"发出去了"的表述都仍以「✅ 已送达（引擎确认消息已上屏）」为唯一升格条件，现场尚未拍到。
- **rev4 补记**：本轮只读核对了待审卡字段映射与异步外发四态，仍未启动服务、未发测试消息、未上真机，因此「✅ 已送达」只有代码路径（`WecomOutboundTaskScheduler.java:618-637`），现场尚未拍过；建卡前置的 Paperclip 配置同样未验证。
- **rev3 补记**：只读核查了主动跟进链路（`ProactiveSalesService` → `MessageReviewController`），仍未启动服务、未跑测试，因此"点发送能发出"只到代码路径级（B），没有端到端实跑证据；`拒绝` 与"建卡前置的 Paperclip 配置"均未验证。