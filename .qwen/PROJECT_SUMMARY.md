# Project Summary

## Overall Goal
Tk-Agent 是一个面向 TikTok Shop 达人运营的个人桌面助手（Tauri + TypeScript），核心定位是「解放一个运营的生产力、降低注意力损失」，通过插件化架构接管批量聊天与样品审批闭环，并可在用户换公司时通过简单二次开发复用。

## Key Knowledge

### 项目边界与定位（2026-12-02 由用户明确）
- **服务对象是一个人**，不是公司；不做多用户/权限后台/团队看板
- **核心指标是「打断次数 × 每次打断时长」**，不是自动化率
- **可带去新公司二次开发** → 只用 MIT/Apache-2.0 零件，**AGPL 一律排除**（Open Interpreter、Skyvern 因此出局）
- 当「更自动」与「更少打断 + 更可带走」冲突时，选后者

### 技术栈（唯一结论，`04` §2）
| 层 | 选型 | 备注 |
|---|---|---|
| 桌面外壳 | Tauri 2.x (Rust + WebView2) | 非 Electron（3.2GB 内存约束） |
| 前端 | TypeScript 5 + React 18 + Vite | |
| Agent 运行时 | Node.js LTS sidecar (pkg/SEA 单文件) | 开发机实测 v24.12.0，构建锁定 LTS |
| 浏览器自动化 | playwright-core, `channel:'msedge'`, `launchPersistentContext` | 不下载 Chromium |
| 本地存储 | better-sqlite3, `data\tk-agent.db` | |
| 定时调度 | node-cron（进程内，关即停） | DSH Scheduled Dispatch 为 session-local 不可用 |
| 邮件 | imapflow + nodemailer + Gmail 应用专用密码 | |
| 插件 | `plugins\*.mjs`, runtime `import()` | 能力缺失 → `CAPABILITY_UNAVAILABLE` → agent 说"做不了" |
| LLM | **国内模型优先**（DeepSeek 主 / Qwen 备），Gemini 可选上限，Claude/GPT 排除 | OpenAI 兼容协议 + Tool Calls；config.json 存 baseUrl/model/apiKey 三元组，不写死供应商 |

### ⚠️ 开发机 ≠ 目标工位机（关键前提）
- **开发机**（本机）：32.5 GB RAM / i5-13600K / RTX 4070 Ti / Win11 26100 / C 剩 102.9 GB / D 剩 178.8 GB
- **目标工位机**（用户描述）：16 GB / i5 12代 / 500 GB / 仅剩约 3.2 GB 可用内存
- **所有环境探测结论只对开发机成立**，目标机必须由用户按 `06` T-8 复测
- 内存预算仍按 3.2 GB 上限设计，不得因开发机宽裕而放宽

### Aolon 真实 Schema（只读实测确认，`06` A-1/A-2/A-3）
- 版本 3.7.3，Flyway V1–V34，20 表 + 8 视图
- `journal_mode=delete`（非 WAL）→ **禁止共享库文件读写**，只能走 REST API 或文件导入
- `app-api` 模块至今只有 build.gradle，无 HTTP API
- creators 33 列：handle(NOT NULL)、tiktok_user_id、tiktok_backend_id、cooperation_status(默认'未触达')、today_status、whatsapp、email、instagram 等
- cooperation_status 枚举：未触达/已触达/已发送合作/已同意合作/已寄样/已交付/已删除；**「正在交付」是 UI 派生态，不是库值**
- shipment_status 8 值：待寄样/已寄样等视频/部分交付/已完成/缺代码/超时毁约风险/爆款提前完成/无视频毁约
- follow_up_status.status: CHECK IN ('pending','acknowledged','completed')
- operation_log 已有 before_json/after_json/group_id/undone → 审计与撤销已具备
- Excel 导入模板列序：A 达人质量 / B 快递单号 / C SKU / D 寄样日期 / **E handle(必填)** / F WhatsApp / G 联系位置 / H 邮箱 / I 其他 / J 最新联系日期
- 日志显示单日待跟进量级 ~113 位达人

### 渠道接入硬约束
- **TikTok**：官方 Partner API 已排除（只有合作名单内公司能拿到）；只走已登录会话凭据 + UI 自动化兜底
- **WhatsApp**：个人账号，人工粘贴录入 + AI 起草 + 人工发送；**非官方自动化明确违反 ToS**，2025末检测增强，发3条就被封；本机未安装 WhatsApp
- **Gmail**：IMAP/SMTP + 应用专用密码（需两步验证，待确认 T-1）
- **Aolon**：P1 走文件对接（xlsx → POI 导入），API 就绪后切 HTTP

### 平台事实
- TikTok 后台账号**多人共用**，不同人回复不同品，**不能标记未读** → Tk-Agent 必须自己维护处理状态（按消息 ID 去重）
- TikTok Shop 自身对每周邀约有平台上限，批量建联要留余量
- 公司拉专线到 LA，IP 质量不稳 → Gemini 理论可达但需实测

### DSH（DeepSeek Harness）评估结论（`05` §三）
- **不采纳作宿主，采纳作原型验证台 + 设计参考**
- 原因：调度 session-local（进程关即停）、Electron 壳（与 3.2GB 冲突）、closeToTray=true（与窗口关即停冲突）、插件无沙箱、撤离面大
- 价值：link: 本地私有插件、cordis patch 机制、plugin-operations 审计日志、dsh-browser-agent 可做快速原型验证
- 重新评估触发条件：DSH 提供持久化跨会话调度 / 插件沙箱 / 摆脱 Electron / 自研成本超预算

### 竞品调研结论（`05`）
- WorkBuddy（腾讯）：形态最接近（技能+连接器+本地文件+高危拦截），闭源绑腾讯生态，作为产品设计参照
- 兽牙（云知声）：企业级平台，不对口
- 第四范式 Phancy：企业级 Agent 平台，定位相反
- 垂类 SaaS（EchoTik/FastMoss/Kalodata/Hubfluence/达秘）：卖数据和触达量，不接管状态机，只借维度词表
- 开源 computer-use：browser-use(MIT)、Midscene.js(MIT,TS 同栈优先评估)、Agent-S(Apache-2.0)、UI-TARS(Apache-2.0,需GPU)；Open Interpreter(AGPL)/Skyvern(AGPL) 排除
- OpenClaw(MIT)：设计值得抄（工作区/状态目录分离、插件默认禁用+allowlist、属主校验），但 2026-03 中国限制在办公电脑运行 → 合规风险

### 用户交互偏好（来自 memory feedback）
- 执行类指引压缩成单个可复制命令块 + 期望输出，一次只说一步
- 系统级改动只出文档，用户自己执行
- 破坏性步骤前必须先关闭未答阻塞问题

### 文件布局
```
D:\Projects\Tk-Agent\
├── docs/proposal/    ← 正式文档（用户重组后的位置）
│   ├── 01-愿景整理.md
│   ├── 02-待决策问题清单.md (V0.3)
│   ├── 03-user-story.md
│   ├── 04-架构与技术栈.md (V0.2)
│   ├── 05-系统调研指南.md (V0.1)
│   └── 06-实测任务清单.md (V0.1)
├── docs/thoughts/    ← 原始素材（不动）
│   ├── 产品沟通.md (3268行)
│   ├── 聊天思考.md
│   └── 极光 Agent*.jpg
```
Git 中旧路径(docs/*.md, proposal/*)显示 deleted，docs/proposal/ 和 docs/thoughts/ 为 untracked。**不要动 git**。

## Recent Actions

### Goal 1（已完成）：整理愿景并落盘四份文档
- 创建了 01-愿景整理.md、02-待决策问题清单.md(V0.2)、03-user-story.md、04-架构与技术栈.md(V0.1)
- 用户逐条答复了 Q1-Q8 八个阻塞性问题
- Q9-Q16 为非阻塞，按推荐默认写入

### Goal 2（刚提交验证）：系统调研指南 + 实测任务清单
**完成的实测（A 区 15 项）：**
- sqlite3 mode=ro 打开 aolon.db：.tables(28对象) + pragma table_info(6张关键表) + journal_mode=delete
- 读取 Aolon Java 源码确认状态枚举（9值 cooperation_status、8值 shipment_status、3值 follow_up、3值 today_status）
- 读取 ExcelImportService.java 确认导入模板 A-J 列映射
- 确认 app-api 仍只有 build.gradle
- 环境探测：Edge 158 + WebView2 158 + Node v24.12.0 + MEM 32.5GB + DISK C/D/E/F + WHATSAPP_PROC=0
- 发现开发机 ≠ 目标工位机（32.5GB vs 16GB）
- DSH 桌面版落地形态实测：.dsh 26.3MB/232文件、electron-user-data、cordis.yml+patch、14个bailian skills、sessions含Aolon、active-run clean:true、preferences(closeToTray/networkExposure/scheduleCompleted)
- Aolon 日志分析：113位达人今日待跟进、TodayTaskService每日重置、BackupService定时备份
- grep Aolon 确认无话术表/话术代码

**完成的案头调研（05，8个对象 R1-R8）：**
- DSH：MIT开源、Cordis框架、Scheduled Dispatch(session-local/min 300s)、插件 link: 本地加载、pnpm 转发
- 兽牙：云知声企业级平台、零代码、兽牙Claw桌面Agent
- WorkBuddy：腾讯、混元Hy3、Harness框架、Computer Use、技能+连接器、日活千万
- 第四范式：先知AI升级、Phanthy万神殿、PhanRouter统一网关
- 垂类SaaS：EchoTik(1亿+达人库/AI邀约)、FastMoss、Kalodata、Tabcut、Hubfluence(2000-10000 DM/天)、达秘、紫鸟插件
- 开源computer-use：browser-use/MIT/89.1%WebVoyager、Midscene.js/MIT/TS、Agent-S/Apache-2.0、UI-TARS/Apache-2.0/7B-72B、Open Interpreter/AGPL排除、Skyvern/AGPL排除
- OpenClaw：MIT、Gateway+渠道插件、workspace/state分离、2026-03中国限制办公电脑
- 模型供给：DeepSeek(双协议入口/Tool Calls/0.02-0.04元缓存命中)、Qwen、GLM、Kimi K3(1M上下文/Batch 60%)、K2系列即将下线、Hy3-preview

**回写修订：**
- 04 V0.2：LLM供应商已定、Node版本修正、WebView2关闭(开发机)、Aolon字段/枚举/导入列名关闭、journal_mode=delete硬性约束、风险表新增两行、§12 TODO全部映射到06
- 02 V0.3：§三重写、关闭Aolon schema TODO、其余映射到06 T项、补入用户新答复(Claude/GPT不可用/国内模型优先/专线到LA/美区账号/不能标记未读)
- 01：§9新增五行(开发机≠目标机/账号/后台限制/网络出口)、§10渠道表重写、新增§12产品定位

**用户测试清单（06 T区 18项）：**
T-1 Gmail两步验证、T-2 TikTok会话凭据探测、T-3 客服话术表位置、T-4 公司合规口径、T-5 数据出境口径、T-6 授权改Aolon、T-7 筛选阈值、T-8 目标机环境复测(含PowerShell脚本)、T-9 内存预算校准、T-10 WhatsApp设备形态、T-11 DSH插件实名核实、T-12 Gemini连通性、T-13 共用账号冲突口径、T-14 Aolon空模板导出、T-15 消息列表读取方式、T-16 Sample Request元素定位、T-17 重试次数、T-18 指标可读性

**代理无法确定（06 U区 6项）：**
U-1 不能自行探索生产后台、U-2 不读WhatsApp(违规+本机无)、U-3 风控概率无法先验、U-4 2%错误率需上线统计、U-5 商业产品能否带走需体验、U-6 DSH插件注册面未记录

### TODO计数变化
- 02: 8 → 7
- 04: 15 → 9
- 合计: 23 → 16（均映射到06的T项）

## Current Plan

- [DONE] 01 愿景整理
- [DONE] 02 待决策问题清单 V0.3
- [DONE] 03 User Story (15条 US-01~US-15)
- [DONE] 04 架构与技术栈 V0.2
- [DONE] 05 系统调研指南 V0.1
- [DONE] 06 实测任务清单 V0.1
- [IN PROGRESS] Goal 2 等待独立验证器裁决
- [TODO] 用户执行 06 T区 18项实测任务（尤其 T-8 目标机环境复测、T-2 TikTok会话凭据探测、T-3 客服话术表位置、T-4 公司合规口径）
- [TODO] P0 实现（不在当前Goal范围）：便携目录布局、Tauri空壳、Node sidecar、SQLite、插件加载器、Capability Resolver、「做不了」路径
- [TODO] 基于 T 区结果进一步修订 01/02/03/04

---

## Summary Metadata
**Update time**: 2026-12-02T07:03:30.697Z
