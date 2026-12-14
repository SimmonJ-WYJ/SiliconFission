# SiliconFission（硅基裂变）跨项目交接文档（Handoff）

- **交接日期**：2026-12-14
- **来源对话**：[企业级路由平台开发与竞品参考](conversation://9133b802-3b61-4743-93cb-5d5f02da6fc5)
- **交接目标**：将新平台 **SiliconFission（硅基裂变）** 的立项调研、已定稿 Spec 与待审 PRD 无损迁移至用户的 **SiliconFission（GitHub）** Antigravity 项目继续推进。

---

## 1. 当前所处阶段与产研纪律（严格遵守）

创始人明确要求**按正规科技公司 Stage-Gate 流程推进，未完成 PRD 与设计稿评审前绝不写业务代码**：

1. **Gate 1 — Product Spec v1.0**：✅ **已完成并锁定**
2. **Gate 2 — PRD v0.1**：🟡 **已起草，等待创始人审阅与签核**（当前停留点）
3. **Gate 3 — Figma / Stitch 静态设计稿**：⬜ 待 PRD 签核后启动（6 张客户控制台稿 + 4 张独立运维后台稿）
4. **Gate 4 — Tech Spec / 架构与 DB Schema RFC**：⬜ 待设计稿评审通过后启动
5. **Gate 5 — 分阶段施工**：⬜ 先搭建水下网关内核与独立运维后台，再对接极简客户前台与灰度发布

---

## 2. 权威产物引用（不重复正文，请直接读取）

- **Product Spec v1.0（已定稿）**：
  - 仓库路径：`docs/product/01_product_spec.md`
- **PRD v0.1（待创始人评审签核）**：
  - 仓库路径：`docs/product/02_prd.md`

---

## 3. 创始人已拍板的 5 项核心决策（勿重复提问）

1. **品牌与核心哲学**：平台正式名称为 **SiliconFission（硅基裂变）**；贯彻**冰山理论**（水面之上 10% 极简高质感客户前台 + 一把 API Key 接全模型；水面之下 90% 极速稳定、零报错感的路由内核与深度运维配置后台）。
2. **合规先行红线**：基础设施部署于正规海外云；海外用户直连即用；中国大陆用户须在自身合规网络（自备合规 VPN/专线）环境下访问；平台**绝不做任何违规跨境加速、翻墙工具或灰产号池**；上游仅限官方直连与正规企业云（OpenAI / Anthropic / Gemini / Vertex AI / Bedrock / Azure）；客户 API Key 全线 **Hash 存储 + 仅展示一次（Show-Once）**。
3. **D1 独立运维后台**：对标 OpenRouter / Stripe，彻底物理拆分客户控制台（`console.siliconfission.com`）与独立内部运维后台（`admin.siliconfission.com`，独立认证 + 强制 2FA + 可选 IP 白名单 + 内部 RBAC 与审计日志）。
4. **D2 底层埋线 + V1 极简（选项 A）**：数据库底层第一天建好 `Organization → Workspace → Member(RBAC)` 三层企业多租户模型；V1 前台界面先保持极简（注册自动创建默认空间 + 多把 Key），二期零迁移解锁企业团队协作。
5. **D3 路由暴露度 / D4 账本结算 / D5 设计稿形式**：
   - 客户侧默认**全自动零配置路由** + 仅预留极简偏好（默认均衡 / 极致稳定 / 成本优先 / ZDR 零数据留存），绝不暴露底层繁杂渠道分组名；
   - 底层统一 **微美元（`10^-6 USD`）复式账本**（同时记录上游成本与客户售价），支持合规在线支付与企业对公转账人工核销；
   - Gate 3 产出 **Figma / Stitch 静态视觉设计稿**。

---

## 4. 竞品调研与旧代码复用结论速览

### 4.1 竞品 DataEyesAI（`https://www.dataeyes.vip/admin/data`）取舍结论
- **吸收精华**：现代高质感 React SPA 视觉层级（Tailwind + shadcn 风格）、顶栏 `/` 全局快捷命令面板、侧边栏常驻月度预算进度条、`/admin/data` 的四层指标架构（KPI 环比 + TTFT/429/缓存命中率 + 输入/输出/缓存费用三拆解 + 双曲线环比趋势 + 归因聚合表）、`/admin/analytics` 故障问题组自动聚类、`/admin/status` 24 段实时心跳条。
- **坚决砍掉**：冗杂的 16+ 菜单、花哨折扣促销标签、代理分销/返佣、多档套餐墙（Coding Plan/VIP 卡）、非核心副业（MCP 商店/SD 素材库）、向客户暴露几十个上游资源分组名、以及旧版可输密码看明文 Key 的设计。

### 4.2 原生产仓库（`/Users/simmonj/Documents/Antigravity/SiliconFission`）代码复用边界
- **可直接抽取复用的干净资产（零 `new-api` 依赖）**：
  - `deploy/production/new-api-current/midspan-proxy/` 下的纯 Go 1.26 模块：`internal/hygiene`（协议净化与错误脱敏）、`internal/normalize`（>32KiB 快速扫描与脏参数修复）、`internal/relay/{relay,translate,sse,timing}.go`（禁用出站 H2 防大包阻塞的 HTTP/1.1 隔离连接池、Bulkhead 舱壁、双向工具调用/Thinking/图片转换、95% SSE 零反序列化快路径、Redis Lua 预占、选择性短冷却）、`cmd/midspan-proxy/main.go`（512 MiB 全局背压与 540s 优雅停机）。
  - `deploy/freeleaps/` 下的海外云运维模板：`web/Caddyfile`（全入口 API Key 脱敏日志）、`prod/{postgres,monitoring,first-token,log-retention,networkpolicies}.yaml`、`prod/restore_drill.sh`、`prod/sanity_check.py`、`client-kit/sf_test.py`、`test_vertex_sig.py`。
- **需重写升级**：`router.go`（升级为策略路由 + 动态健康遥测）与 `store.go`（丢弃 `new-api` 表与 `500000` quota，重写为 Org/Workspace/RBAC + 微美元复式账本 + 分析型聚合存储）。
- **彻底丢弃**：`new-api` 补丁链、`frozen-frontend/`、`supervisor.go` 以及进程内存验证码导致的单副本限制。
- **必须固化的历史事故教训**（详见原仓库 `docs/incident-report-2026-12-08-to-11.zh-CN.md`）：C1 工具调用契约必测、C2 失败请求 100% 写错误日志、C3 单模型 404/429 不误伤整渠道冷却、C4 防止超大请求体内存多副本拷贝、C5 禁用出站 HTTP/2 多路复用防队头阻塞、S1/S2 单/零渠道模型强制告警、S4 禁止未经灰度直接 100% 推生产、S5 边缘日志全量脱敏密钥。

---

## 5. 新会话接手后的第一步动作

1. 直接读取本仓库 `docs/product/01_product_spec.md` 与 `docs/product/02_prd.md`（已完成入库）。
2. 向用户确认 **PRD v0.1 第 8 节的 3 个签核点**：
   - 客户前台 6 个一级菜单的极简度是否满意；
   - Playground（极简在线测试）留在 P1 还是前置到 V1；
   - 独立运维后台 B1–B7 是否覆盖全部日常运维配置需求。
3. 收到 PRD 签核确认后，锁定 **PRD v1.0**，立即启动 **Gate 3：产出 Figma / Stitch 静态高保真设计稿**（PRD 第 7 节列出的 6 张客户控制台稿 + 4 张独立运维后台稿）。

---

## 6. Suggested Skills（推荐新会话按阶段加载的技能）

- **Gate 3（设计系统与静态设计稿阶段）**：
  - `taste-design`（`/Users/simmonj/.gemini/config/plugins/stitch-utilities/skills/taste-design/SKILL.md`）— 制定克制高级的 Stripe/Linear 级设计规范，杜绝泛化平庸 UI
  - `design-md`（`/Users/simmonj/.gemini/config/plugins/stitch-utilities/skills/design-md/SKILL.md`）— 沉淀项目统一的 `DESIGN.md`
  - `enhance-prompt`（`/Users/simmonj/.gemini/config/plugins/stitch-utilities/skills/enhance-prompt/SKILL.md`）— 优化 Stitch 静态界面生成提示词
  - `stitch::generate-design`（`/Users/simmonj/.gemini/config/plugins/stitch-design/skills/generate-design/SKILL.md`）— 生成客户控制台与独立运维后台高保真设计稿
  - `figma-create-new-file`（`/Users/simmonj/.gemini/config/plugins/figma/skills/figma-create-new-file/SKILL.md`）— 如需在 Figma 中落稿评审时必先加载
- **Gate 4–5（后续技术设计与施工阶段）**：
  - `tdd`（`/Users/simmonj/.agents/skills/tdd/SKILL.md`）— 网关协议转换与容错熔断契约测试驱动开发
