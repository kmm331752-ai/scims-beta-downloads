<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS Logo" />
</p>

<h1 align="center">SCIMS · Supplier &amp; Customer Intelligence Desktop</h1>

<p align="center">
  <strong>Local-First Desktop Workspace for International Trade, Sourcing, Multi-Currency Quoting, Order Fulfillment &amp; Real Net-Profit Analytics</strong><br/>
  <sub>面向外贸 SOHO、中小外贸公司与供应链采购团队的纯本地全链路桌面工作台</sub>
</p>

<p align="center">
  <strong>🌐 English</strong>
  &nbsp;|&nbsp;
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.ru.md"><strong>Русский</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.es.md"><strong>Español</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.de.md"><strong>Deutsch</strong></a>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/scims-beta-downloads/releases/tag/v1.3.53-beta.1"><img src="https://img.shields.io/badge/Latest-v1.3.53--beta.1-2563eb?style=flat-square" alt="Latest Release v1.3.53-beta.1" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(M1--M4%20%2F%20Intel)-0f172a?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/Storage-Local%20SQLite%20%7C%20Offline--First-059669?style=flat-square" alt="Local SQLite Offline First" />
  <img src="https://img.shields.io/badge/Database%20Schema-v30-475569?style=flat-square" alt="Schema v30" />
  <a href="#request-beta-access--contact"><img src="https://img.shields.io/badge/Beta%20Access-Free%20Invite-d97706?style=flat-square" alt="Free Beta Invite" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 Official Website</strong></a>
  &nbsp;·&nbsp;
  <a href="#download-install--auto-update"><strong>⬇ Download (Windows &amp; macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#request-beta-access--contact"><strong>Request Free Beta Code</strong></a>
  &nbsp;·&nbsp;
  <a href="#product-screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#end-to-end-trade-workflow">Workflow</a>
</p>

---

## What Is SCIMS? (30-Second Overview)

**SCIMS** is a **100% local-first desktop application (Electron + SQLite)** built for **exporters, importers, trading companies, SOHO traders, and sourcing teams**. Instead of juggling 18 disconnected spreadsheets, chat threads, and email folders, SCIMS unifies your entire trade pipeline on your own computer:

| Everyday Trade & Sourcing Pain Point | How SCIMS Solves It |
| --- | --- |
| **Scattered Excel sheets & lost quote history** | Full end-to-end traceability: Customer Inquiry → Sourcing Matrix → Multi-Currency Quote → Sales Order → Purchase Order → Consolidated Shipment → AR/AP → After-Sales |
| **Unwilling to upload customer lists & factory prices to cloud SaaS** | **100% local SQLite database + managed File Vault**, works completely offline with one-click & scheduled ZIP full backups |
| **FX mistakes when buying in CNY and quoting in USD/EUR** | Line-level **6-decimal FX snapshots** on cross-currency quotes; POs auto-match supplier currency & unit cost; receipt-gated order closing prevents premature closure |
| **Slow PDF/Excel paperwork & wrong bank accounts** | One-click bilingual PDF & Excel export (**Quotation, PI, CI, PL, SO, PO, RFQ, Catalog, SOA**) with **SKU thumbnails**, company letterhead/stamp, currency-matched bank details, and **one-click Trade Bundle ZIP (PI+SO+CI+PL)** |
| **Unclear real net profit after freight, extras & FX gain/loss** | Executive **6-Month Cashflow Trend** + multi-dimensional profit rankings (by Customer / SKU / Supplier) deducting extra costs, sample exposure & realized FX gain/loss |
| **Empty-screen onboarding friction** | Built-in **Demo Sandbox** (complete USD & EUR trade orders, shipments, receivables & SKU thumbnails) + 9-chapter interactive guide |

> **Want to try SCIMS in your own workflow?** Free invite-only beta is open for **Windows x64** and **macOS (Apple Silicon M1–M4 & Intel)** — 1 code binds 1 device, works offline after initial activation, with signed update checks.
> Contact developer **Lab**: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · [WeChat QR Code](#request-beta-access--contact)

---

## Download, Install & Auto-Update

### Latest Beta Release: `v1.3.53-beta.1` (2026-12-25)

| Platform | Installer Direct Download | Size | Notes |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe) | 142.1 MB | Auto desktop shortcut + silent background update & one-click restart pill |
| **macOS Apple Silicon (M1–M4)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg) | 174.9 MB | Native `arm64` ad-hoc signed DMG + RSA/SHA-512 verified DMG updater |
| **macOS Intel (x64)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg) | 181.5 MB | Native `x64` ad-hoc signed DMG + RSA/SHA-512 verified DMG updater |

- **Windows EXE SHA-256**: `de79f339d2217b547a620e396641f0fab0f2a414faef287016b93dab9e378a01`
- **Database Schema**: `v30` (zero-migration, lossless upgrades)
- **All Releases**: [View GitHub Releases](https://github.com/kmm331752-ai/scims-beta-downloads/releases)

### What's New in `v1.3.53-beta.1`

- **SKU Product Thumbnails in PDF & Excel Documents**: Optional product image column (on by default) across Quotes, PI, Product Catalog, SO, PO, RFQ, CI, and PL; Product Catalogs also export HS Code, pcs/CTN, carton CBM & gross weight.
- **One-Click Trade Document Bundle ZIP (`PI + SO + CI + PL`)**: Export a complete PDF or Excel trade paperwork bundle from any Sales Order or Shipment with optional File Vault archiving.
- **Executive Dashboard 6-Month Cashflow Trend**: Interactive bar + net-line chart comparing actual collections vs. supplier payments in base currency (preferring settled FX rates), respecting operator data scopes.
- **Controlled Customer Merge (Admin)**: Preview impact across all 15 linked tables and atomically merge duplicate customer records with full audit logging.
- **macOS Apple Silicon & Intel Beta Builds + Activation Failover**: Native cloud-built macOS DMGs, multi-endpoint beta activation failover, and fixes for PO line price export and quote default Incoterm fallback.

[![Status Bar One-Click Auto-Update Pill](assets/screenshots/19-auto-update-pill.png)](assets/screenshots/19-auto-update-pill.png)

### First-Launch OS Authorization (Beta Builds Without Paid Commercial Certs)

- **Windows (SmartScreen)**: Beta installers are not yet signed with a paid Microsoft Authenticode certificate. Verify the SHA-256 above, then click **More info → Run anyway** in SmartScreen.
- **macOS (Gatekeeper)**: Open the DMG and drag **`SCIMS Beta.app`** into **Applications**. On first launch, if macOS says the developer cannot be verified or the app is damaged, run once in **Terminal**:
  ```bash
  xattr -cr "/Applications/SCIMS Beta.app"
  ```
  (Or go to **System Settings → Privacy & Security → Open Anyway**.)
- **Safe Upgrades**: Every update verifies RSA manifest signatures + SHA-512 checksums and automatically creates a full workspace ZIP backup (`update-backups`) before installing.

---

## Product Screenshots

All screenshots are captured from the live Electron desktop app using the built-in Demo Sandbox. Click any image for full resolution.

### Executive Dashboard

Track multi-currency receivables, payables, active sales orders, quote pipeline, 6-month cashflow trends, overdue alerts, and upcoming PO delivery deadlines in one view.

[![SCIMS Executive Dashboard](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)

### Customer Hub & Project Flow

| Customer Workspace | Project Overview & Fulfillment Graph |
| --- | --- |
| [![Customer Workspace](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![Project Overview](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |
| 10-stage customer overview, risks & follow-ups | Trace SO links to POs, production, QC, shipments & finance |

### Suppliers & Product Library

| Supplier Directory & Details | SKU Product Library |
| --- | --- |
| [![Supplier Directory](assets/screenshots/04-suppliers.png)](assets/screenshots/04-suppliers.png) | [![Product Library](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) |
| Supplier profiles, terms, contacts & product series | SKU gallery, specs, HS/CBM packing, MOQ & price history |

### Inquiries, Sourcing & Quoting

| Customer Inquiries | Sourcing Comparison Matrix |
| --- | --- |
| [![Customer Inquiries](assets/screenshots/06-inquiries.png)](assets/screenshots/06-inquiries.png) | [![Sourcing Matrix](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |
| Versioned customer requirements & inquiry items | Side-by-side multi-factory pricing & terms comparison |

| Multi-Currency Customer Quotes | Sales Orders |
| --- | --- |
| [![Customer Quotes](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![Sales Orders](assets/screenshots/09-sales-orders.png)](assets/screenshots/09-sales-orders.png) |
| Frozen revisions, 6-decimal FX & PI/CI export | Order revisions, procurement matching & fulfillment |

### Purchasing, Manufacturing & Logistics

| Purchase Orders (Auto Supplier Currency) | Manufacturing & Sample Tracking |
| --- | --- |
| [![Purchase Orders](assets/screenshots/10-purchase-orders.png)](assets/screenshots/10-purchase-orders.png) | [![Manufacturing](assets/screenshots/11-manufacturing.png)](assets/screenshots/11-manufacturing.png) |
| Auto-split POs from SOs in native supplier currency | Work orders, batches & sample fee credit tracking |

**Consolidated Shipments & Packing** — Manage multi-order container consolidation, cartons, G.W./N.W., CBM, and receipt-gated order completion.

[![Consolidated Shipments](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png)

### Finance, Statements (SOA) & Profit Analytics

| Accounts Receivable & Customer SOA | Accounts Payable & Staged Payments |
| --- | --- |
| [![Receivables](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![Payables](assets/screenshots/15-payables.png)](assets/screenshots/15-payables.png) |
| Multi-currency collections, aging & one-click SOA | Flexible payment schedules & outstanding balances |

**Multi-Dimensional Real Net-Profit BI** — Analyze real net profit (after extra costs, sample exposure & FX gain/loss) by Customer, SKU, and Supplier with 5-sheet Excel monthly report export.

[![Profit Reports](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png)

### AI Sourcing Advisor & Excel Import Sandbox

| Local AI Sourcing Advisor | Excel / CSV Import Sandbox |
| --- | --- |
| [![AI Advisor](assets/screenshots/17-ai-advisor.png)](assets/screenshots/17-ai-advisor.png) | [![Import Center](assets/screenshots/18-import-center.png)](assets/screenshots/18-import-center.png) |
| Inquiry breakdown & quote risk check (human-approved) | Column mapping, dedup checks & transactional commit |

---

## End-to-End Trade Workflow

```mermaid
flowchart LR
    A[Customer Inquiry / Versions] --> B[SKU Matching & Sourcing]
    B --> C[Supplier RFQ & Comparison]
    C --> D[Cross-Currency Quote]
    D --> E[Sales Order SO]
    E --> F[Native-Currency PO]
    F --> G[Production / QC / Samples]
    G --> H[Consolidated Shipments]
    H --> I[AR/AP, SOA & Net Profit]
```

## Tech Stack & Repository Scope

- **Stack**: Electron 30, Vue 3, TypeScript, Vite, Pinia, SQLite (single local DB + managed local File Vault).
- **Repository**: Core source code is maintained privately; this public repository hosts product documentation, Windows & macOS beta releases, and RSA-signed update manifests.

---

## Request Beta Access & Contact

To request a free beta activation code for Windows or macOS:

1. Contact developer **Lab** via email or WeChat below with subject **"SCIMS Beta Request"**.
2. Briefly share your trade/sourcing workflow and OS (Windows / macOS M-series / macOS Intel).
3. Receive your activation code, explore the built-in Demo Sandbox in 3 minutes, then switch to your own local workspace.

**Developer Lab** · Email: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · Website: [https://www.scims.gleeze.com](https://www.scims.gleeze.com)

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="Lab WeChat QR Code" />
</p>
<p align="center">Scan WeChat QR Code · <a href="assets/wechat-contact.jpg">View full image</a></p>
