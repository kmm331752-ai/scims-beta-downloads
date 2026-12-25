<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS Logo" />
</p>

<h1 align="center">SCIMS · Lokale Desktop-Plattform für Außenhandel, Einkauf &amp; Lieferantenmanagement</h1>

<p align="center">
  <strong>Offline-fähiger Desktop-Arbeitsplatz für Exporteure, Importeure &amp; Beschaffungsteams: Mehrwährungs-Angebote, Bestellungen, Sammelsendungen &amp; echte Nettomargen-Analyse</strong><br/>
  <sub>Local-First Desktop Workspace for International Trade, Sourcing &amp; Supply Chain Teams</sub>
</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.ru.md"><strong>Русский</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.es.md"><strong>Español</strong></a>
  &nbsp;|&nbsp;
  <strong>🌐 Deutsch</strong>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/scims-beta-downloads/releases/tag/v1.3.53-beta.1"><img src="https://img.shields.io/badge/Latest-v1.3.53--beta.1-2563eb?style=flat-square" alt="Latest Release v1.3.53-beta.1" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(M1--M4%20%2F%20Intel)-0f172a?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/Storage-Local%20SQLite%20%7C%20Offline--First-059669?style=flat-square" alt="Local SQLite Offline First" />
  <img src="https://img.shields.io/badge/Database%20Schema-v30-475569?style=flat-square" alt="Schema v30" />
  <a href="#beta-zugang-anfragen--kontakt"><img src="https://img.shields.io/badge/Beta%20Access-Kostenlose%20Einladung-d97706?style=flat-square" alt="Beta Access" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 Offizielle Website</strong></a>
  &nbsp;·&nbsp;
  <a href="#download-installation--updates"><strong>⬇ Download (Windows &amp; macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#beta-zugang-anfragen--kontakt"><strong>Beta-Code anfragen</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#durchgängiger-geschäftsprozess">Workflow</a>
</p>

---

## Was ist SCIMS? (Überblick in 30 Sekunden)

**SCIMS** ist eine **100 % lokale Desktop-Anwendung (Electron + SQLite)** für **Außenhandelsunternehmen, Importeure, Einkaufsagenturen und Beschaffungsteams**. Statt 18 unverbundener Excel-Tabellen, Chatverläufe und E-Mail-Ordner vereint SCIMS Ihre gesamte Handels- und Lieferkette lokal auf Ihrem eigenen Rechner:

| Typische Herausforderung im Außenhandel | Lösung mit SCIMS |
| --- | --- |
| **Verstreute Excel-Listen & verlorene Preishistorie** | Durchgängige Rückverfolgbarkeit: Kundenanfrage → Lieferanten-Vergleichsmatrix → Mehrwährungs-Angebot → Kundenauftrag (SO) → Bestellung (PO) → Sammelsendung → Zahlungen → Reklamationen |
| **Keine sensiblen Kunden- & Einkaufspreise in einer Cloud-ERP** | **100 % lokale SQLite-Datenbank + lokaler Dateitresors**, komplett offline nutzbar, inklusive 1-Klick- und automatischem ZIP-Vollbackup |
| **Wechselkursfehler bei Einkauf in CNY und Angebot in EUR/USD** | Zeilenweise **Wechselkurs-Snapshots mit 6 Nachkommastellen**; Bestellungen übernehmen automatisch die Originalwährung des Lieferanten; Abschluss-Sperre bei offenen Liefermengen |
| **Zeitaufwendige PI / CI / Packlisten / Kontoauszüge (SOA)** | Zweisprachiger PDF- & Excel-Export mit **SKU-Produktbildern**, Briefkopf/Stempel, währungsabhängigen Bankdaten und **1-Klick-Dokumentenpaket als ZIP (`PI+SO+CI+PL`)** |
| **Unklare echte Nettomarge nach Fracht, Nebenkosten & Kursdifferenzen** | **6-Monats-Cashflow-Trend** im Dashboard + mehrdimensionale Gewinnanalyse (nach Kunde, SKU, Lieferant) inklusive Zusatzkosten, Musterkosten & realisierter Wechselkursdifferenzen |
| **Hürde beim Einstieg mit leerer Datenbank** | Integrierte **Demo-Sandbox** (komplette USD- & EUR-Aufträge, Sendungen, offene Posten & SKU-Bilder) zum risikofreien Testen in 3 Minuten |

---

## Download, Installation & Updates

### Aktuelle Beta-Version: `v1.3.53-beta.1` (2026-12-25)

| Plattform | Direkter Download | Größe | Hinweise |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe) | 142.1 MB | Automatische Desktop-Verknüpfung + stiller Hintergrund-Download & 1-Klick-Neustart |
| **macOS Apple Silicon (M1–M4)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg) | 174.9 MB | Natives `arm64`-DMG (Ad-hoc-Signatur) + RSA/SHA-512-geprüfter Update-Download |
| **macOS Intel (x64)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg) | 181.5 MB | Natives `x64`-DMG (Ad-hoc-Signatur) + RSA/SHA-512-geprüfter Update-Download |

- **Windows EXE SHA-256**: `de79f339d2217b547a620e396641f0fab0f2a414faef287016b93dab9e378a01`
- **Datenbankschema**: `v30` (verlustfreies Upgrade ohne Migration)
- **Alle Releases**: [GitHub Releases](https://github.com/kmm331752-ai/scims-beta-downloads/releases)

### Neu in `v1.3.53-beta.1`

- **SKU-Produktbilder in PDF- & Excel-Dokumenten**: automatische Einbettung von Produktfotos in Angebote, PI, Kataloge (inkl. HS-Code, Stück/Karton, CBM & Bruttogewicht), SO, PO, RFQ, CI und Packlisten.
- **1-Klick-Handelsdokumenten-ZIP (`PI + SO + CI + PL`)**: komplettes Exportpaket direkt aus dem Kundenauftrag oder der Sendung inklusive optionaler Archivierung.
- **6-Monats-Cashflow-Trend im Executive Dashboard**: übersichtliches Balken-/Liniendiagramm für Zahlungseingänge, Lieferantenzahlungen und Netto-Cashflow in der Basiswährung.
- **Kontrollierte Kundenzusammenführung (Admin)**: Auswirkungsvorschau über alle 15 verknüpften Tabellen und transaktionale Zusammenführung inklusive Audit-Log.
- **Native macOS-Builds (Apple Silicon & Intel) + Ausfallsicherung bei der Aktivierung**.

### Hinweis zum Erststart (Beta-Builds ohne kommerzielles Zertifikat)

- **Windows (SmartScreen)**: Prüfen Sie den SHA-256-Hash oben und wählen Sie **„Weitere Informationen“ → „Trotzdem ausführen“**.
- **macOS (Gatekeeper)**: Öffnen Sie das DMG und ziehen Sie **`SCIMS Beta.app`** in den Ordner **Programme (Applications)**. Falls macOS beim ersten Start eine Sicherheitswarnung anzeigt, führen Sie einmalig im **Terminal** aus:
  ```bash
  xattr -cr "/Applications/SCIMS Beta.app"
  ```
  (Alternativ unter **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen**.)
- Vor jedem Update erstellt SCIMS automatisch ein vollständiges ZIP-Backup Ihres Arbeitsbereichs (`update-backups`).

---

## Screenshots

Echte Desktop-Aufnahmen aus der integrierten Demo-Sandbox. Klicken Sie auf ein Bild für die volle Auflösung.

[![SCIMS Executive Dashboard](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)

| Kunden-Arbeitsplatz | Projektfluss & Auftragsverfolgung |
| --- | --- |
| [![Kunden](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![Projektfluss](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |

| SKU-Produktbibliothek (HS & CBM) | Lieferanten-Vergleichsmatrix |
| --- | --- |
| [![Produktbibliothek](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) | [![Vergleichsmatrix](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |

| Mehrwährungs-Angebote & Dokumente | Sammelsendungen & Packdaten |
| --- | --- |
| [![Angebote](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![Sendungen](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png) |

| Forderungen & Kontoauszug (SOA) | Echte Nettomargen-Auswertung |
| --- | --- |
| [![Forderungen](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![Gewinnberichte](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png) |

---

## Durchgängiger Geschäftsprozess

```mermaid
flowchart LR
    A[Kundenanfrage / Versionen] --> B[SKU-Matching & Sourcing]
    B --> C[Lieferanten-RFQ & Vergleich]
    C --> D[Mehrwährungs-Angebot]
    D --> E[Kundenauftrag SO]
    E --> F[Lieferantenbestellung PO]
    F --> G[Fertigung / QS / Muster]
    G --> H[Sammelsendung / Container]
    H --> I[Zahlungen, SOA & Nettomarge]
```

---

## Beta-Zugang anfragen & Kontakt

Die kostenlose Einladungs-Beta steht für Windows und macOS bereit (1 Code pro Gerät, danach vollständig offline nutzbar):

- **Entwickler Lab** · E-Mail: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · Website: [https://www.scims.gleeze.com](https://www.scims.gleeze.com)
- Schreiben Sie kurz mit dem Betreff **„SCIMS Beta Request“**, Ihrem Betriebssystem (Windows / macOS M / Intel) und Ihrem Handels-Workflow.

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="WeChat QR-Code von Lab" />
</p>
<p align="center">WeChat QR-Code scannen · <a href="assets/wechat-contact.jpg">Originalbild anzeigen</a></p>
