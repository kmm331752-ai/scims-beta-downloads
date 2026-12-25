<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS Логотип" />
</p>

<h1 align="center">SCIMS · Локальная система управления поставщиками, клиентами и ВЭД</h1>

<p align="center">
  <strong>Автономное десктопное рабочее пространство для международной торговли, закупок, мультивалютных КП, отгрузок и расчёта реальной чистой прибыли</strong><br/>
  <sub>Local-First Desktop Workspace for International Trade, Sourcing &amp; Supply Chain Teams</sub>
</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
  &nbsp;|&nbsp;
  <strong>🌐 Русский</strong>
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
  <a href="#запросить-доступ-и-контакты"><img src="https://img.shields.io/badge/Beta%20Access-%D0%91%D0%B5%D1%81%D0%BF%D0%BB%D0%B0%D1%82%D0%BD%D0%BE%D0%B5%20%D0%BF%D1%80%D0%B8%D0%B3%D0%BB%D0%B0%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-d97706?style=flat-square" alt="Beta Access" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 Официальный сайт</strong></a>
  &nbsp;·&nbsp;
  <a href="#скачать-установить-и-обновить"><strong>⬇ Скачать (Windows и macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#запросить-доступ-и-контакты"><strong>Получить бета-код бесплатно</strong></a>
  &nbsp;·&nbsp;
  <a href="#скриншоты-интерфейса">Скриншоты</a>
  &nbsp;·&nbsp;
  <a href="#сквозной-бизнес-процесс">Бизнес-процесс</a>
</p>

---

## Что такое SCIMS за 30 секунд?

**SCIMS** — это **полностью локальное десктопное приложение (Electron + SQLite)** для **участников ВЭД, импортёров, экспортёров, байеров и торговых компаний**. Вместо 18 разрозненных таблиц Excel, переписок в мессенджерах и папок с инвойсами вся цепочка сделок хранится и управляется на вашем компьютере:

| Повседневная боль в ВЭД и закупках | Как решает SCIMS |
| --- | --- |
| **Десятки файлов Excel и потерянная история цен** | Сквозная прослеживаемость: Запрос клиента → Матрица сравнения поставщиков → Мультивалютное КП → Заказ клиента (SO) → Заказ поставщику (PO) → Сборная отгрузка → Взаиморасчёты → Рекламации |
| **Опасения загружать базу клиентов и цены фабрик в облачные ERP** | **100% локальная база SQLite + локальное хранилище файлов**, полная работа офлайн, резервные ZIP-копии в 1 клик и по расписанию |
| **Ошибки курсов при закупке в CNY и продаже в USD/EUR** | Построчная **фиксация курса до 6 знаков** в КП; заказы поставщикам автоматически наследуют валюту и цену фабрики; запрет закрытия заказа до полной приёмки товара |
| **Долгое оформление PI / CI / PL / актов сверки (SOA)** | Экспорт PDF и Excel на 1–2 языках с **фотографиями SKU**, логотипом/печатью компании, реквизитами под нужную валюту и **выгрузкой пакета документов ZIP (`PI+SO+CI+PL`) в 1 клик** |
| **Непонятно, какая реальная прибыль после фрахта и курсовых разниц** | **График денежного потока за 6 месяцев** + многомерная аналитика чистой прибыли (по клиентам, SKU и поставщикам) с учётом допрасходов, образцов и реализованных курсовых разниц |
| **Сложно тестировать пустую систему** | Встроенная **демо-песочница** (готовые сделки в USD и EUR, отгрузки, платежи и фото SKU) + пошаговое руководство |

---

## Скачать, установить и обновить

### Актуальная бета-версия: `v1.3.53-beta.1` (2026-12-25)

| Платформа | Прямая ссылка на установщик | Размер | Особенности |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe) | 142.1 MB | Автоярлык на рабочем столе + фоновая загрузка и обновление в 1 клик |
| **macOS Apple Silicon (M1–M4)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg) | 174.9 MB | Нативный `arm64` DMG с ad-hoc подписью + проверка обновлений RSA/SHA-512 |
| **macOS Intel (x64)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg) | 181.5 MB | Нативный `x64` DMG с ad-hoc подписью + проверка обновлений RSA/SHA-512 |

- **SHA-256 (Windows EXE)**: `de79f339d2217b547a620e396641f0fab0f2a414faef287016b93dab9e378a01`
- **Схема базы данных**: `v30` (обновление без потери данных)
- **Все релизы**: [GitHub Releases](https://github.com/kmm331752-ai/scims-beta-downloads/releases)

### Новое в `v1.3.53-beta.1`

- **Миниатюры товаров (SKU) в PDF и Excel**: автоматическая вставка фото товаров в КП, PI, каталоги, SO, PO, RFQ, CI и упаковочные листы; в каталогах также выводятся код ТН ВЭД (HS), кол-во в коробе, CBM и вес брутто.
- **Пакет документов ВЭД в 1 клик (ZIP `PI + SO + CI + PL`)**: мгновенная сборка комплекта отгрузочных документов в PDF или Excel с архивацией в хранилище файлов.
- **График денежного потока за 6 месяцев**: наглядная динамика поступлений, оплат поставщикам и чистого денежного потока в базовой валюте.
- **Контролируемое объединение дубликатов клиентов (админ)**: предпросмотр всех 15 связанных таблиц и атомарный перенос истории сделок с журналом аудита.
- **Сборки для macOS (M1–M4 и Intel) + резервные серверы активации**.

### Первый запуск (бета-сборки без платных коммерческих сертификатов)

- **Windows (SmartScreen)**: сверьте SHA-256 и нажмите **«Подробнее» → «Выполнить в любом случае»**.
- **macOS (Gatekeeper)**: перетащите **`SCIMS Beta.app`** из DMG в папку **«Программы» (Applications)**. При первом запуске, если система сообщает о неподтверждённом разработчике, выполните один раз в **Терминале**:
  ```bash
  xattr -cr "/Applications/SCIMS Beta.app"
  ```
  (Либо откройте **Системные настройки → Конфиденциальность и безопасность → Подтвердить вход / Открыть всё равно**.)
- Перед каждым обновлением автоматически создаётся полная ZIP-резервная копия рабочей базы (`update-backups`).

---

## Скриншоты интерфейса

Реальные скриншоты десктопного приложения (встроенная демо-база). Нажмите на любое изображение для просмотра в полном размере.

[![Панель руководителя SCIMS](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)

| Карточка клиента и сделки | Граф связей заказа и поставок |
| --- | --- |
| [![Клиенты](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![Граф проекта](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |

| Каталог SKU с упаковкой и HS | Матрица сравнения поставщиков |
| --- | --- |
| [![Библиотека товаров](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) | [![Сравнение цен](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |

| Мультивалютные КП и документы | Сборные отгрузки и контейнеры |
| --- | --- |
| [![КП клиентам](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![Отгрузки](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png) |

| Дебиторка и акт сверки (SOA) | Аналитика реальной чистой прибыли |
| --- | --- |
| [![Дебиторка](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![Отчёты по прибыли](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png) |

---

## Сквозной бизнес-процесс

```mermaid
flowchart LR
    A[Запрос клиента / Версии] --> B[Подбор SKU и фабрик]
    B --> C[RFQ и сравнение цен]
    C --> D[Мультивалютное КП]
    D --> E[Заказ клиента SO]
    E --> F[Заказ поставщику PO]
    F --> G[Производство / ОТК / Образцы]
    G --> H[Сборная отгрузка / Контейнер]
    H --> I[Взаиморасчёты / SOA / Чистая прибыль]
```

---

## Запросить доступ и контакты

Бесплатное закрытое бета-тестирование открыто для Windows и macOS (1 код на 1 устройство, после первичной активации программа работает офлайн):

- **Разработчик Lab** · Email: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · Сайт: [https://www.scims.gleeze.com](https://www.scims.gleeze.com)
- Укажите в письме тему **«SCIMS Beta Request»**, вашу ОС (Windows / macOS M / Intel) и кратко опишите ваши задачи в ВЭД или закупках.

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="WeChat QR-код Lab" />
</p>
<p align="center">WeChat QR-код · <a href="assets/wechat-contact.jpg">Открыть оригинал</a></p>
