# Project Summary

## Overall Goal
Tk-Agent 项目提案阶段：为 TikTok Shop 达人运营构建一个「个人向、可带走」的桌面 AI worker，核心定位是「解放运营一个人的生产力、降低注意力损失」。本轮（Goal 2）完成了对「流程可编辑/可带走」类现成产品与开源编排器的系统调研（14 个主线对象 + 28 行存在性核查），回答了「能否避免从头开发」的核心问题，并将结论回写至架构文档。

## Key Knowledge

### 硬件与环境约束
- **目标工位机**：i5-12代 / 16 GB（仅剩约 3.2 GB 可用）/ 500 GB（C 盘紧张，一切落 D 盘）/ 公司电脑 / 用完可撤离
- **开发机 ≠ 目标机**：32.5 GB RAM / i5-13600K / RTX 4070 Ti / Win11 26100 / C 剩 102.9 GB / D 剩 178.8 GB。**所有内存/磁盘/GPU 结论只对开发机成立**，内存预算不得按开发机放宽
- 网络：公司拉专线到 LA，网线自动定向；IP 质量不稳

### 技术栈结论（04 §2，V0.3 不变）
| 位置 | 选型 |
| --- | --- |
| 桌面外壳 | Tauri 2.x（Rust 编译壳 + 系统 WebView2） |
| 前端 UI | TypeScript + React + Vite |
| Agent 运行时 | Node.js LTS sidecar（pkg/Node SEA 单文件），开发机 v24.12.0 |
| 浏览器自动化 | playwright-core + channel:'msedge' + 独立 profile（CDP 接管现有浏览器为新增候选，需用户授权） |
| 本地存储 | SQLite 单文件（better-sqlite3），data\tk-agent.db |
| 定时调度 | node-cron，进程内；窗口关即停 |
| 邮件通道 | imapflow + nodemailer + Gmail 应用专用密码 |
| 插件形态 | plugins\*.mjs，ES Module 动态加载 |
| LLM | 国内模型优先（DeepSeek 主 / Qwen 备），Gemini 可选上限，Claude/GPT 排除（无支付通道） |
| 构建 | pnpm + Vite + Tauri CLI + Rust toolchain；CARGO_HOME/CARGO_TARGET_DIR/pnpm store 全指 D 盘 |

### 本轮（Goal 2）核心发现
- **宿主判定：可当零件 + 自研壳**。15 个对象无一通过宿主门槛（D3/D6/D9=2 且 D1+D2+D10≥5）。最接近的是 OpenWorker（MIT, Tauri 2 + React 18 + Python FastAPI sidecar + Rust harness SDK, 本地 SQLite coworker.db），仅败在安装器形态 + open beta 自动更新 + 数据目录未公布 + RAM 未公布
- **四条硬否决**：① Dify 最低 4 GiB RAM + ~15 容器 → 装不进 3.2 GB；② Flowise 已 EOL（2026-08-10 仓库归档）；③ Node-RED 无原生审批节点且不持久化等待态（D6=0）；④ n8n 是 Sustainable Use License（fair-code，非 OSI 开源）
- **自研范围收窄到三件事**：通用编排器集体缺失 ① 跨进程重启存活的等待态 ② 到点没开机的补算与延迟明示 ③ 副作用动作的平台回执。其余先引后写（PocketFlow-TS 做图执行内核、agentic-stack 做权限钩子、AIM 做迁移导出、OpenWorker 做权限模型）
- **vibe-seller**（Apache-2.0, zpoint/vibe-seller）：最有价值的开源零件 — CDP 驱动紫鸟/AdsPower/Chrome 复用已登录店铺会话，官方支持 TikTok Shop，有定时任务、审批后一键应用、Skill+MCP 扩展、每店隔离。⚠️ 与「不碰用户日常浏览器登录态」纪律冲突，采用前需用户显式授权
- **极光 Agent**（auroviagent.com, 深圳市极光星痕科技, 粤ICP备2026174101号）：商业 SaaS，已把 N2/N3/N6/N7/N14 做成产品（五维打分、样品审批方案卡、确认卡三标签三状态、金额上限系统强制、执行回执）。免费版 2000 点/30天，付费 ¥199/¥699 起。构成真实「买 vs 建」选项，但数据在厂商侧不可带走、不写回 Aolon、聊天内容出公司 → 本轮不推荐采购，挂账待用户决定
- **极光 Agent ≠ GPTBots**：粘贴清单将两者混为同一旗下产品，实际无关联证据（不同主体）
- **PersonalJarvis 许可更正**：社区帖称 MIT，LICENSE 原文为 Apache-2.0

### 许可核实结果（14 个主线对象）
| 对象 | 许可（LICENSE 原文） |
| --- | --- |
| PocketFlow Creator | BSD-2-Clause (Randall Morgan/Monotoba) |
| PocketFlow 本体 | MIT (Zachary Huang) |
| Binex | MIT (Alex) |
| CFlow | ISC (npm package.json; GitHub 仓库不可访问) |
| ezness | MIT (Easyblue11) |
| PersonalJarvis | **Apache-2.0** (Ruben Lütke) ← 更正 |
| OpenWorker | MIT (Andrew Ng) |
| agentic-stack | Apache-2.0 (Avidlive; 仅 master 分支有 LICENSE) |
| AIM | MIT (Rory) |
| n8n | Sustainable Use License 1.0 + .ee. 企业授权 |
| Dify | Modified Apache-2.0（多租户/LOGO/外观专利附加条件） |
| Flowise | Apache-2.0（enterprise 目录除外）→ **EOL** |
| Activepieces | MIT Expat（packages/ee/ 除外） |
| Node-RED | Apache-2.0 (OpenJS Foundation) |

### 产品定位硬规则（01 §12）
- 解放运营**一个人**的生产力（不做多用户/权限管理后台）
- 核心目的是**降低注意力损失**（打断次数 × 每次打断时长）
- 可带去新公司，简单二次开发即有同样效果（只用 MIT/Apache-2.0，AGPL 一律排除）
- 公司级产品注定不好用（追求「该停就停、停得清楚、批完就走」）
- **当「更自动」与「更少打断 + 更可带走」冲突时，选后者**

### 业务关键事实
- 达人主身份 = Aolon 美区账号；TikTok 后台账号多人共用
- 后台回复不能标记未读 → Tk-Agent 必须自己维护已处理状态
- Aolon: 3.7.3, Flyway V1-V34, 28 对象(20表+8视图), journal_mode=delete（排他锁，禁止共享库文件读写）
- cooperation_status 9 值（"正在交付"是 UI 派生态，非库值）
- Excel 导入模板列序 A-J（E 列 handle 必填）
- operation_log 已有 before_json/after_json/group_id/undone
- 客服话术表不在 Aolon 里
- WhatsApp 自动化明确违反 ToS，2025年末检测增强

### 调研纪律规则（05 §六，本轮新增 7/8/9）
1. 厂商自述规模数字一律记【待核实】
2. 插件名/产品名必须以一手来源为准
3. benchmark 不等于我们的场景
4. 许可只看仓库 LICENSE 文件
5. 价格与模型版本接入前复核
6. 「能自动」和「该自动」分开记
7. **存活度检查**：除许可外必须核最近提交时间、是否 archived/deprecated/被收购（Flowise EOL 教训）
8. 许可要看具体分支与例外目录
9. 另一个 AI 给出的产品清单同样按「待核实」处理

### 文件结构
```
docs/proposal/
├── 01-愿景整理.md (V0.1, 含 §12 产品定位)
├── 02-待决策问题清单.md (V0.3, Q1-Q8 已答复, Q9-Q16 待确认)
├── 03-user-story.md
├── 04-架构与技术栈.md (V0.3, §2 末尾新增外部印证与自研边界)
├── 05-系统调研指南.md (V0.1, 含 R1-R8 + §3.4 本轮重评 + §六 规则7-9)
├── 06-实测任务清单.md (A区15条 + T区18条 + U区6条)
└── 07-可编辑流程与现成宿主调研.md (V0.1, NEW, C1-C14 + E1-E28 + 打分表)
```

## Recent Actions

### Goal 1（已完成，上一轮）
- 创建 05-系统调研指南.md（R1-R8 调研）和 06-实测任务清单.md（A/T/U 三区分类）
- 只读实测 Aolon schema（28 对象）、DSH 安装状态、开发机环境
- 回写 01（§9/§10/§12）、02（V0.3）、04（V0.2）
- 首次 update_goal 因 verifier 要求贴 verbatim 命令输出被拒，第二次修正后通过

### Goal 2（刚完成，update_goal 已提交待验证）
- 新建 `docs/proposal/07-可编辑流程与现成宿主调研.md`（~480 行）
  - §一：判定行「可当零件 + 自研壳」+ 14 对象速览表 + 重评触发条件
  - §二：28 行存在性核查表（E1-E28），覆盖极光 Agent/GPTBots/StoreClaw/QuickCEP/LinkFox/Kua.ai/船长BI/跃算智能/MoonClaw/vibe-seller/merchant-agent/Shopify Sidekick/Amazon Seller Assistant/Accio Work/Symphony/KiWi/UMI/智谱清流/云从/Tiledesk/Sionic AI/Konverso/Glean/watsonx/Zendesk/千问办公/Langflow/05已深挖系列
  - §三：C1-C14 逐对象调研（每节含定位/一手核实/许可/可用性/结论）
  - §四：四层路线重评（宿主层否决理由矩阵、零件层收获表、设计层极光Agent对照表、买vs建开放项、竞争格局回应）
  - §五：D1-D10 打分表（16 行，含 vibe-seller 和极光 Agent）
  - §六：体验顺序建议（插入 0/2.5/3.5/7 四个优先级）
  - §七：对 04 的 7 条增补登记 + 11 条更正记录 + 5 条挂账事项
  - §八：来源清单（15 份 LICENSE/package.json 原文 URL + 文档/官网 URL + 二手来源标注）
- 回写 05-系统调研指南.md：
  - 配套文档行追加 07 指针
  - §一 一句话总结后追加补充引用块（vibe-seller/OpenWorker/自研范围收窄）
  - §三 追加 3.4 本轮重评（7 条要点，原 3.3 保留未删）
  - §六 追加规则 7（存活度检查）/ 8（分支与例外目录）/ 9（AI 清单核实纪律）
- 回写 04-架构与技术栈.md：
  - 版本 V0.2 → V0.3，配套文档行追加 07 指针
  - §2 末尾新增「外部印证与自研边界」小节（5 点：OpenWorker/CFlow 同构印证、4 条硬否决、自研边界收窄到 3 件事、vibe-seller CDP 候选路线及冲突声明、§5/§7 审批闸门待增补项）
  - §12 追加 V0.3 新增开放项（买vs建、浏览器驱动二选一、OpenWorker 内存实测、CFlow 仓库不可访问、merchant-agent 许可未核）
- 未修改 06（避免破坏上一轮验收计数）

### 关键许可核实操作
- 通过 raw.githubusercontent.com 直接获取 12 份 LICENSE 原文（Binex/ezness/agentic-stack/AIM/PocketFlow/PocketFlowCreator/OpenWorker/PersonalJarvis/n8n/Dify/Flowise/Activepieces/Node-RED）
- 通过 cdn.jsdelivr.net/npm 获取 CFlow package.json（ISC license, Node ≥22.13.0, better-sqlite3, @xyflow/react, fastify）
- web_fetch GitHub 直连失败（UND_ERR_CONNECT_TIMEOUT），raw.githubusercontent.com 间歇性成功
- 通过 auroviagent.com/docs/approval-rules 获取极光 Agent 完整确认卡规则（6 大项）
- 通过 raw.githubusercontent.com/zpoint/vibe-seller/main/README.md 获取 vibe-seller 完整能力描述

## Current Plan

- [DONE] Goal 1：系统调研指南 + 实测任务清单
- [DONE] Goal 2：可编辑流程与现成宿主调研（07 新建 + 05/04 回写），update_goal 已提交待 verifier 裁决
- [TODO] 用户决定「买 vs 建」（极光 Agent 是否替代部分 MVP）→ 挂账在 07 §4.4 和 04 §12
- [TODO] 用户执行 06 T 区 18 项实测任务（T-1 至 T-18）
- [TODO] 下一轮修订 04 §5/§7 审批闸门（吸收 OpenWorker 权限模型 + 极光 Agent 确认卡规则）
- [TODO] 06 T-2 中增加 vibe-seller CDP 路线 vs playwright-core 独立 profile 路线的对比实测
- [TODO] P0 骨架实现（明确不在当前 Goal 范围内）

---

## Summary Metadata
**Update time**: 2026-12-02T14:02:43.179Z
