# Xnoll Inventory – Offline Desktop Inventory & Billing Software

Offline-first desktop application for small and medium businesses to manage products, stock, purchases, customers and invoices, with no internet connection required. Part of the [Xnoll](https://xnoll.com) business suite.

## Features

- **Dashboard:** a quick overview of stock and business activity
- **Products & SKUs:** product catalogue with SKU management and custom fields
- **Inventory:** stock movements across multiple **warehouses**
- **Purchases & Suppliers:** record purchases and manage suppliers
- **Customers & Invoices:** billing with tax support and printable / PDF invoices
- **Reports:** sales, stock and business reports
- **Notes:** built-in notes for day-to-day records
- **Global search** across records
- **Backup** of the local database
- **Optional sync** with the online Xnoll suite (configurable)
- **Multi-language UI** (i18n)
- Built-in **user guide**

## Tech Stack

| Layer | Technology |
|---|---|
| Desktop shell | Electron |
| UI | React, Vite |
| Local database | SQLite (better-sqlite3) |
| PDF / printing | jsPDF, html2canvas |
| UX | react-toastify, SweetAlert2, Day.js |
| Packaging | electron-builder |
| CI | GitHub Actions (Windows installer build) |

## Architecture

```
electron/   Main process: IPC handlers, services (billing, stock, reports, backup, sync), SQLite database
shared/     Constants and validators shared by main and renderer
src/        React renderer: pages, components, hooks, store, i18n
```

The React UI talks to the Electron main process over **IPC**. All data is stored locally in **SQLite**, so the app works fully offline.

## Getting Started

**Requirements:** Node.js 20+

```bash
npm install          # also rebuilds native modules (better-sqlite3)
npm run dev          # start Vite + Electron in development
```

### Build installers

```bash
npm run build        # builds the renderer and packages the app with electron-builder
```

The Windows installer is also built automatically by the GitHub Actions workflow in `.github/workflows/windows-build.yml`.

## Download

Free installers are available for registered users at **[xnoll.com](https://xnoll.com)**.

## Author

**Milind Daraniya**, Senior PHP Laravel / Full Stack Developer
[milinddaraniya.com](https://milinddaraniya.com) · [LinkedIn](https://www.linkedin.com/in/milind-daraniya) · [GitHub](https://github.com/mkdaraniya)
