<p align="center">
  <img src="assets/app-icon.png" width="76" alt="Logo SCIMS" />
</p>

<h1 align="center">SCIMS · Escritorio Inteligente de Proveedores, Clientes y Comercio Exterior</h1>

<p align="center">
  <strong>Plataforma local de escritorio para comercio internacional, compras, cotizaciones multidivisa, logística consolidada y cálculo de beneficio neto real</strong><br/>
  <sub>Local-First Desktop Workspace for International Trade, Sourcing &amp; Supply Chain Teams</sub>
</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.ru.md"><strong>Русский</strong></a>
  &nbsp;|&nbsp;
  <strong>🌐 Español</strong>
  &nbsp;|&nbsp;
  <a href="./README.de.md"><strong>Deutsch</strong></a>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/scims-beta-downloads/releases/tag/v1.3.53-beta.1"><img src="https://img.shields.io/badge/Latest-v1.3.53--beta.1-2563eb?style=flat-square" alt="Latest Release v1.3.53-beta.1" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(M1--M4%20%2F%20Intel)-0f172a?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/Storage-Local%20SQLite%20%7C%20Offline--First-059669?style=flat-square" alt="Local SQLite Offline First" />
  <img src="https://img.shields.io/badge/Database%20Schema-v30-475569?style=flat-square" alt="Schema v30" />
  <a href="#solicitar-acceso-beta-y-contacto"><img src="https://img.shields.io/badge/Beta%20Access-Invitaci%C3%B3n%20Gratuita-d97706?style=flat-square" alt="Beta Access" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 Sitio Web Oficial</strong></a>
  &nbsp;·&nbsp;
  <a href="#descarga-instalación-y-actualizaciones"><strong>⬇ Descargar (Windows y macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#solicitar-acceso-beta-y-contacto"><strong>Solicitar código beta gratis</strong></a>
  &nbsp;·&nbsp;
  <a href="#capturas-de-pantalla">Capturas</a>
  &nbsp;·&nbsp;
  <a href="#flujo-comercial-completo">Flujo de trabajo</a>
</p>

---

## ¿Qué es SCIMS? (Resumen en 30 segundos)

**SCIMS** es una **aplicación de escritorio 100% local (Electron + SQLite)** diseñada para **importadores, exportadores, agentes de compras (sourcing) y pymes de comercio exterior**. Reúne en un solo lugar toda la operación que suele quedar repartida en decenas de hojas de Excel, chats y correos:

| Problema diario en comercio exterior | Cómo lo resuelve SCIMS |
| --- | --- |
| **Decenas de Excel sin sincronizar e historial de precios perdido** | Trazabilidad completa de principio a fin: Consulta → Matriz comparativa de fábricas → Cotización multidivisa → Pedido de Venta (SO) → Orden de Compra (PO) → Envío consolidado → Cobros/Pagos → Posventa |
| **Riesgo de subir clientes y precios de fábrica a ERP en la nube** | **Base de datos SQLite 100% local + bóveda de archivos local**, funciona sin internet, con copias de seguridad ZIP en 1 clic o programadas |
| **Errores de tipo de cambio al comprar en CNY y cotizar en USD/EUR** | **Tipo de cambio congelado a 6 decimales** por línea; las órdenes de compra adoptan automáticamente la moneda original del proveedor; bloqueo de cierre si falta mercancía por recibir |
| **Generación lenta de PI / CI / Packing List / Estados de cuenta** | Exportación PDF y Excel bilingüe con **miniaturas de SKU**, membrete/sello, cuenta bancaria según divisa y **paquete ZIP en 1 clic (`PI+SO+CI+PL`)** |
| **Margen real confuso tras fletes, gastos extra y diferencias cambiarias** | **Gráfico de flujo de caja a 6 meses** + ranking de beneficio neto real por cliente, SKU y proveedor (descontando gastos extra, muestras y diferencias de cambio) |
| **Curva de aprendizaje en pantalla vacía** | **Entorno Demo integrado** con pedidos reales en USD y EUR, envíos, facturas y miniaturas de productos para probar en 3 minutos |

---

## Descarga, instalación y actualizaciones

### Última versión beta: `v1.3.53-beta.1` (2026-12-25)

| Plataforma | Descarga directa del instalador | Tamaño | Notas |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.3.53-beta.1.exe) | 142.1 MB | Acceso directo automático + descarga silenciosa y actualización en 1 clic |
| **macOS Apple Silicon (M1–M4)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-arm64.dmg) | 174.9 MB | DMG nativo `arm64` con firma ad-hoc + verificación RSA/SHA-512 |
| **macOS Intel (x64)** | [Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-beta-downloads/releases/download/v1.3.53-beta.1/Supplier-Customer-Management-System-Beta-1.3.53-beta.1-x64.dmg) | 181.5 MB | DMG nativo `x64` con firma ad-hoc + verificación RSA/SHA-512 |

- **SHA-256 (Windows EXE)**: `de79f339d2217b547a620e396641f0fab0f2a414faef287016b93dab9e378a01`
- **Esquema de base de datos**: `v30` (actualización sin pérdida de datos)
- **Todas las versiones**: [GitHub Releases](https://github.com/kmm331752-ai/scims-beta-downloads/releases)

### Novedades en `v1.3.53-beta.1`

- **Miniaturas de producto (SKU) en PDF y Excel**: inserción automática de fotos en cotizaciones, PI, catálogos (con código HS, uds/caja, CBM y peso bruto), SO, PO, RFQ, CI y PL.
- **Paquete ZIP de documentos comerciales (`PI + SO + CI + PL`)**: exporta toda la documentación de un pedido o embarque en un solo archivo ZIP y guárdala automáticamente en la bóveda.
- **Tendencia de flujo de caja (6 meses)**: panel ejecutivo con cobros vs. pagos en moneda base y flujo neto mensual.
- **Fusión controlada de clientes duplicados (Admin)**: vista previa de impacto en las 15 tablas vinculadas y migración transaccional con registro de auditoría.
- **Instaladores nativos para macOS (M1–M4 e Intel) + conmutación automática de servidores de activación**.

### Autorización en la primera apertura (versiones beta sin certificado comercial)

- **Windows (SmartScreen)**: comprueba el SHA-256 superior y haz clic en **«Más información» → «Ejecutar de todas formas»**.
- **macOS (Gatekeeper)**: abre el DMG y arrastra **`SCIMS Beta.app`** a **Aplicaciones**. Si al abrirlo por primera vez macOS indica desarrollador no verificado, ejecuta una sola vez en **Terminal**:
  ```bash
  xattr -cr "/Applications/SCIMS Beta.app"
  ```
  (O ve a **Ajustes del Sistema → Privacidad y seguridad → Abrir de todos modos**.)
- Antes de cada actualización se genera automáticamente una copia de seguridad ZIP completa (`update-backups`).

---

## Capturas de pantalla

Capturas reales de la aplicación de escritorio Electron usando el entorno Demo integrado. Haz clic en cualquier imagen para verla en alta resolución.

[![Panel Ejecutivo SCIMS](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)

| Espacio de trabajo del cliente | Flujo del proyecto y pedidos |
| --- | --- |
| [![Clientes](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![Flujo](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |

| Catálogo SKU (HS, CBM y fotos) | Matriz comparativa de proveedores |
| --- | --- |
| [![Catálogo](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) | [![Comparativa](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |

| Cotizaciones multidivisa y documentos | Envíos consolidados y contenedores |
| --- | --- |
| [![Cotizaciones](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![Envíos](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png) |

| Cuentas por cobrar y SOA | Informes de beneficio neto real |
| --- | --- |
| [![Cobros](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![Informes](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png) |

---

## Flujo comercial completo

```mermaid
flowchart LR
    A[Consulta / Versiones] --> B[Búsqueda de SKU y Fábricas]
    B --> C[RFQ y Comparativa]
    C --> D[Cotización Multidivisa]
    D --> E[Pedido de Venta SO]
    E --> F[Orden de Compra PO]
    F --> G[Producción / Calidad / Muestras]
    G --> H[Envío Consolidado]
    H --> I[Cobros/Pagos, SOA y Beneficio Neto]
```

---

## Solicitar acceso beta y contacto

La beta privada gratuita está disponible para Windows y macOS (1 código por dispositivo, uso offline tras activación):

- **Desarrollador Lab** · Correo: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · Web: [https://www.scims.gleeze.com](https://www.scims.gleeze.com)
- Envía un correo con el asunto **«SCIMS Beta Request»** indicando tu sistema operativo (Windows / macOS M / Intel) y tu flujo habitual de importación/exportación.

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="Código QR de WeChat de Lab" />
</p>
<p align="center">Escanear código QR de WeChat · <a href="assets/wechat-contact.jpg">Ver imagen original</a></p>
