<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS 图标" />
</p>

<h1 align="center">SCIMS · 供应商与客户智能管理系统</h1>

<p align="center">
  <strong>面向外贸 SOHO、中小外贸公司与供应链采购团队的「纯本地全链路桌面业务工作台」</strong><br/>
  <sub>Local-First Desktop Workspace for Foreign Trade, Sourcing, Multi-Currency Quoting, Order Fulfillment, Logistics &amp; Real Net-Profit Analytics</sub>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/scims-beta-downloads/releases/tag/v1.3.53-beta.1"><img src="https://img.shields.io/badge/Latest-v1.3.52--beta.9-2563eb?style=flat-square" alt="Latest Release v1.3.53-beta.1" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0f172a?style=flat-square" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Storage-Local%20SQLite%20%7C%20Offline--First-059669?style=flat-square" alt="Local SQLite Offline First" />
  <img src="https://img.shields.io/badge/Database%20Schema-v30-475569?style=flat-square" alt="Schema v30" />
  <a href="#申请使用与联系开发者"><img src="https://img.shields.io/badge/Beta%20Access-%E9%99%90%E9%87%8F%E5%85%8D%E8%B4%B9%E7%94%B3%E8%AF%B7-d97706?style=flat-square" alt="Beta Access" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 访问产品官网</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe"><strong>⬇ 直接下载 Windows 安装包 (v1.3.53-beta.1)</strong></a>
  &nbsp;·&nbsp;
  <a href="#申请使用与联系开发者"><strong>申请免费内测码</strong></a>
  &nbsp;·&nbsp;
  <a href="#实际软件界面">查看 18 张实机截图</a>
  &nbsp;·&nbsp;
  <a href="#完整业务流程">业务全链路</a>
  &nbsp;·&nbsp;
  <a href="#下载安装与自动更新">安装与更新说明</a>
</p>

---

## 30 秒看懂：这是什么软件？解决什么痛点？

**SCIMS** 是一套专为 **外贸业务与供应链采购** 打造的 **本地桌面客户端（Electron + SQLite）**，把平时散落在十几个 Excel、微信聊天、邮箱和文件夹里的客户、工厂、SKU、报价、订单、装柜出运、收付款和单证全部串联在同一套本地工作台里：

| 外贸 / 采购日常痛点 | SCIMS 的直接解法 |
| --- | --- |
| **Excel 满天飞、查历史价全靠翻聊天记录** | 客户询盘 → 采购比价矩阵 → 跨币种报价 → SO → PO → 出运 → 应收应付 → 售后一条线穿透追溯 |
| **客户名单与工厂底价不敢上传云端 ERP** | **100% 本地 SQLite 数据库 + 本地文件库**，核心业务断网可用，支持一键/定时全量 ZIP 备份与迁机恢复 |
| **人民币采购、美元/欧元报价算错汇率亏钱** | 客户报价支持跨币种逐行 **6 位精度汇率快照**；转采购单自动匹配供应商原币与单价；货未收齐禁止关单 |
| **做英文 PI / CI / PL / 对账单耗时长易发错账号** | 一键导出中/英/双语 PDF & Excel 单证，带公司抬头/Logo/透明电子公章，按币种自动匹配收款银行并联动双语跟进邮件 |
| **年底算不清扣除海运费/杂费/汇兑后的真实净利** | 多维毛利排行（按客户 / SKU / 供应商）自动归集杂费、打样费敞口与已实现汇兑损益，一键导出 **5 表 Excel 经营月报** |
| **新软件空白页难上手、怕改坏正式账本** | 内置 **「外贸示范沙盒模式」+ 9 章实操手册**（自带完整 USD/EUR 订单、出运、应收与样品数据），3 分钟零风险试操 |

> **想体验或在自己的业务中使用 SCIMS？** 当前开放 Windows x64 限量共创内测（一码一机，首次激活后支持离线使用与在线自动更新）。
> 联系开发者 **Lab**：邮箱 [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · [微信扫码领取内测码](#申请使用与联系开发者)

---

## 下载安装与自动更新

### 最新内测版本：`v1.3.53-beta.1`

| 项目 | 内容 |
| --- | --- |
| **当前最新** | `v1.3.53-beta.1`（2026-12-24，Latest） |
| **适用平台** | Windows 10 / 11 (x64) |
| **安装包直链** | [Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe)（142.1 MB） |
| **SHA-256 校验值** | `de79f339d2217b547a620e396641f0fab0f2a414faef287016b93dab9e378a01` |
| **数据库结构** | Schema v30（老版本升级零数据损失） |
| **历史版本** | [查看全部 GitHub Releases](https://github.com/kmm331752-ai/scims-beta-downloads/releases) |

### 近期核心更新亮点（`beta.5` → `beta.9`）

- **`v1.3.53-beta.1`（最新）**：
  - **自动创建桌面图标**：内测版开启 `createDesktopShortcut = always`，全新安装与在线升级完成后均自动在桌面生成「供应商客户信息管理系统 内测版」快捷方式。
  - **内置官方网站入口**：默认预置产品官网 [https://www.scims.gleeze.com](https://www.scims.gleeze.com) 到顶部「帮助 → 官方网站」、设置页与内测激活页，并通过系统默认浏览器安全打开。
- **`v1.3.52-beta.8`**：
  - **后台静默自动下载与 SHA-512 验签**：在「应用设置 → 应用更新」新增后台自动下载开关（内测版默认开启），管理员登录后自动检测已签名更新并在后台完成下载校验。
  - **底部状态栏常驻一键重启升级胶囊**：下载时显示实时进度，校验完毕后常驻绿色 `新版 vX.X.X 已就绪 · 重启升级` 按钮并弹出 20 秒提示，随时点击自动全量 ZIP 备份工作区并静默重启升级。
- **`v1.3.52-beta.7`**：登录后更新提醒延长至 15 秒并精准跳转更新区；补齐软件内中/英双语《更新日志》；主进程按域拆包提速。
- **`v1.3.52-beta.6`**：跨币种客户报价（6 位汇率快照）、采购订单自动匹配供应商报价原币、未收齐全部货物禁止提前关单、应收/应付/售后 Excel 导入复用合并货运关联校验。
- **`v1.3.52-beta.5`**：合并货运创建/编辑售后精准识别客户与订单归属。

[![底部状态栏一键重启升级胶囊](assets/screenshots/19-auto-update-pill.png)](assets/screenshots/19-auto-update-pill.png)

### 首次安装提示（Windows SmartScreen 说明）

1. 先[联系开发者 Lab 申请内测激活码](#申请使用与联系开发者)，再下载上方 Windows 安装包。
2. 当前内测安装包尚未购买微软商业 Authenticode 代码签名证书，首次双击运行时 Windows 可能弹出蓝色 SmartScreen 保护提示。核对上方 SHA-256 校验值一致后，点击 **「更多信息」→「仍要运行」** 即可正常安装。
3. 安装后输入激活码完成 1 秒联网绑定（之后断网也可离线使用），创建本地工作区与首位管理员账号即可开始使用；推荐先点击内置 **「外贸示范沙盒」** 3 分钟熟悉全链路。
4. 软件内含 5 项防改包 Electron 熔丝与 RSA 签名更新清单校验，每次在线升级前均会自动将工作区（SQLite + 附件库）打包为 ZIP 备份至用户数据目录 `update-backups`。

---

## 实际软件界面

以下为 Electron 桌面端真实运行截图（使用内置外贸示范工作区），点击任意图片可查看 1440 × 900 高清原图。

### 经营驾驶舱

实时查看多币种待收应收、待付应付、在执行销售订单、活跃报价池，以及今日到期/逾期应收和近期采购交期提醒。

[![SCIMS 经营驾驶舱](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)

### 客户管理与项目全览

| 客户工作台 | 项目全览与订单履约关系 |
| --- | --- |
| [![客户工作台](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![项目全览与订单履约关系](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |
| 客户资料、跨项目风险与跟进待办 | 查看销售订单关联的采购、制造、质检、物流与财务记录 |

### 供应商与产品档案

| 供应商目录和详情 | SKU 产品库 |
| --- | --- |
| [![供应商目录及详情](assets/screenshots/04-suppliers.png)](assets/screenshots/04-suppliers.png) | [![SKU 产品库](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) |
| 合作状态、付款条件、联系人、产品系列 | 产品规格、供应商、MOQ、价格走势和交期 |

### 询盘、寻源与报价

| 客户询盘 | 采购比价矩阵 |
| --- | --- |
| [![客户询盘](assets/screenshots/06-inquiries.png)](assets/screenshots/06-inquiries.png) | [![采购比价矩阵](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |
| 管理询盘、项目归属与需求版本 | 横向比较 SKU、多供应商报价与交易条件 |

| 客户报价（支持跨币种与单证） | 销售订单 |
| --- | --- |
| [![客户报价详情](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![销售订单详情](assets/screenshots/09-sales-orders.png)](assets/screenshots/09-sales-orders.png) |
| 报价版本、6 位汇率快照、成本毛利及 PI/CI 单证 | 订单状态、采购匹配、订单明细和履约进度 |

### 采购、生产与物流履约

| 采购订单（自动匹配供应商原币） | 生产制造与样品跟踪 |
| --- | --- |
| [![采购订单](assets/screenshots/10-purchase-orders.png)](assets/screenshots/10-purchase-orders.png) | [![生产制造与工单](assets/screenshots/11-manufacturing.png)](assets/screenshots/11-manufacturing.png) |
| 销售与采购订单关联、原币采购与状态跟踪 | 工单、生产批次及样品打样费管理 |

**物流货运与合并装柜** — 查看货运明细、装箱数量、毛重净重、CBM、承运商及运输进度；未完成全部收货禁止提前关单。

[![物流货运及装柜详情](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png)

### 财务管理与经营分析

| 应收账款与对账单 SOA | 应付账款与分期付款 |
| --- | --- |
| [![应收账款](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![应付账款](assets/screenshots/15-payables.png)](assets/screenshots/15-payables.png) |
| 按币种查看回款进度、余额、逾期账款与一键对账单 | 跟踪供应商账款、任意分期付款计划与未付余额 |

**报表与多维毛利排行** — 按客户、SKU 和供应商分析含杂费与汇兑损益的真实净利、成本、收入及回款，一键导出 5 工作表 Excel 经营月报。

[![报表与多维毛利排行](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png)

### AI 辅助与 Excel 导入沙箱

| 本地 AI 寻源顾问 | Excel / CSV 导入沙箱 |
| --- | --- |
| [![AI 寻源顾问](assets/screenshots/17-ai-advisor.png)](assets/screenshots/17-ai-advisor.png) | [![Excel CSV 导入中心](assets/screenshots/18-import-center.png)](assets/screenshots/18-import-center.png) |
| 询盘拆解与报价风险体检，人工审核确认后才入库 | 字段映射、重复检测、货运归属校验、事务安全写入 |

---

## 适合谁使用

- **外贸 SOHO 与 1–5 人外贸创业团队**：告别 20 张散乱 Excel，从询盘、跨币种报价、出英文 PI/CI/对账单到算清真实净利一套搞定。
- **5–20 人中小外贸公司 & 采购供应链团队**：沉淀供应商档案、SKU 规格和历史底价，规范多角色权限、审计留痕、拆单采购与收货风控。
- **看重数据主权与离线稳定的业务负责人**：客户资料、工厂底价与毛利账本 100% 存在本地硬盘，不被云端 SaaS 订阅绑架。

## 完整业务流程

```mermaid
flowchart LR
    A[客户询盘 / 需求版本] --> B[产品匹配 / 供应商寻源]
    B --> C[供应商询价 / 比价矩阵]
    C --> D[跨币种客户报价]
    D --> E[销售订单 SO]
    E --> F[原币采购订单 PO]
    F --> G[制造 / 质检 / 样品]
    G --> H[合并货运 / 装柜交付]
    H --> I[应收应付 / 对账单 / 净利月报]
```

## 核心功能一览

| 模块 | 功能与应用场景 |
| --- | --- |
| **供应商与产品库** | 供应商档案、联系人、系列与 SKU 规格/图片/视频/文档、历史价格走势、画廊视图与产品目录（Catalog）导出。 |
| **客户工作台与项目管理** | 客户全貌、沟通记录、自定义跟进提醒、需求版本历史与交互式项目关系画布。 |
| **采购寻源与比价** | 供应商 RFQ、多工厂报价对比矩阵（主选/备选/待定/排除）、成本来源与采购分配计划。 |
| **跨币种报价与翻单** | 供应商原币与客户报价币种分离、逐行 6 位精度汇率快照、杂费分摊、到岸成本测算与快速翻单草稿。 |
| **销售与采购履约** | 报价一键转 SO、自动按供应商原币拆分 PO、受控商业变更、未完成收货禁止提前关单。 |
| **制造、质检与合并货运** | 生产工单、质检记录、多订单合并装柜、箱规/毛净重/CBM 核算与合并货运归属校验。 |
| **样品与售后服务** | 样品物流追踪、打样费与冲抵敞口登记；客诉与售后案例精准关联销售订单及货运记录。 |
| **财务与多维真实净利** | 应收应付、任意分期收付款计划、账龄分析、库存成本台账、含杂费与汇兑损益的真实净利排行及 5 表 Excel 经营月报。 |
| **中英外贸商务单证** | Quotation / PI / CI / PL / RFQ / PO / 销售订单 / 产品目录 / 客户与供应商对账单（SOA）导出（PDF & Excel），支持公司抬头、电子公章、按币种自动匹配收款银行与双语跟进邮件生成。 |
| **Excel 友好与 AI / MCP** | 表格批量粘贴改价、Excel 导入沙箱校验；可选本地 AI 询盘拆解/报价体检与本机 MCP（14 个受控工具），严格人工审阅后入库。 |
| **权限审计与数据保护** | 本地账号与角色权限、数据范围隔离、操作审计日志、回收站、一键与定时滚动 ZIP 全量备份/恢复。 |

## 技术架构与仓库说明

- **桌面技术栈**：Electron 30、Vue 3、TypeScript、Vite、Pinia、SQLite（本地关系型数据库 + 本地附件文件库）。
- **仓库说明**：核心源码为私有仓库管理；本公开仓库专门用于展示产品功能、发布 Windows 内测安装包（Releases）与 RSA 签名在线更新清单，欢迎 Star 关注与提交体验建议。

---

## 申请使用与联系开发者

**如果你希望免费试用 SCIMS 内测版，欢迎直接联系开发者 Lab：**

1. 通过下方微信二维码或邮箱联系，注明 **「SCIMS 试用申请」**。
2. 简单说明你的行业与日常工作流（如外贸 SOHO、采购比价、英文单证、毛利核算等）。
3. 领取专属内测激活码，下载安装后先体验内置示范沙盒，再导入自己的正式业务资料。

**开发者 Lab** · 邮箱：[l3254366784@outlook.com](mailto:l3254366784@outlook.com)

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="Lab 的微信联系二维码" />
</p>
<p align="center">微信扫码添加好友 · <a href="assets/wechat-contact.jpg">查看原图</a> · 欢迎注明「SCIMS 试用申请 / 外贸 / 采购 / 合作交流」</p>
