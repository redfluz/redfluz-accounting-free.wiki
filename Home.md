# Redfluz Accounting Free — Wiki

Redfluz Accounting Free is a lightweight accounting and business management system built with Laravel 12. It covers the core workflows every small business needs: invoicing, payments, stock tracking, and financial reporting — all organised around a double-entry chart of accounts.

## System Requirements

| Requirement | Version |
|---|---|
| PHP | >= 8.4 |
| Laravel | 12.x |
| Database | SQLite (default) or MySQL/MariaDB |
| Node.js | >= 18 |

## Modules

The application is organised into 9 sidebar modules. Each module maps to a folder in the navigation, and every page within it is permission-controlled by role.

| Module | Description | Wiki Page |
|---|---|---|
| **System** | Roles, users, application settings | [System](System-Module) |
| **Menu Management** | Sidebar navigation, folder/page permissions | [Menu Management](Menu-Management) |
| **Chart of Accounts** | Accounts, chart types, financial reports (P&L, Balance Sheet, Trial Balance) | [Chart of Accounts](Chart-of-Accounts) |
| **Finance** | Journal entries, general ledger, taxes, discounts, currencies | [Finance](Finance) |
| **Bank** | Bank/cash/e-wallet accounts, receipts, payment vouchers, refunds, transfers, bank journals | [Bank](Bank) |
| **Inventory** | Products, brands, categories, product types | [Inventory](Inventory) |
| **CRM** | Companies, contacts, company files, outstanding tracking | [CRM](CRM) |
| **Purchases** | Purchase orders, goods receipts, purchase invoices, returns, adjustments | [Purchases](Purchases) |
| **Sales** | Quotations, sales orders, delivery orders, sales invoices, adjustments | [Sales](Sales) |

## Core Concepts

### Double-Entry Accounting

Every financial transaction creates balanced debit/credit entries against the chart of accounts. The system enforces this at the posting layer — no document can be approved without balanced ledger entries.

### Document Lifecycle

Most transactional documents follow a consistent lifecycle:

```
Draft → Approved/Posted → (Optional) Cancelled
```

- **Draft**: Editable, deletable. No ledger impact.
- **Approved/Posted**: Locked for editing. Ledger entries are created. Financial reports reflect the transaction.
- **Cancelled**: Reverses the ledger entries. The record remains visible in the "Cancelled" tab for audit purposes. Can be uncancelled to restore.

### Permission System

Access control is managed through the **Menu Management** module. The system uses a 3-level navigation hierarchy:

```
Folder (e.g., "SALES")
  └── Page Grouping (e.g., "ORDER FULFILLMENT")
        └── Page (e.g., "SALES ORDERS")
```

Each role (Super Admin, Manager, Editor, User, Finance) can be granted granular permissions per page: `read`, `add`, `update`, `remove`, `approve`, `cancel`.

### Posting Architecture

The posting layer follows a thin-controller pattern. Per-table poster services read from `*_charts` config tables (e.g., `sales_invoice_charts`, `purchase_invoice_charts`) to determine which accounts to debit and credit. COGS is calculated at posting time from `product.base_price × quantity` — never stored on line tables. Currency is read from the settings table at posting time.

### Numbering

All documents use auto-incrementing sequence numbers managed by the `document_sequences` table. Each document type has its own prefix (e.g., `IV` for sales invoices, `PI` for purchase invoices, `RCP` for receipts).

## Free vs Premium

| Feature | Free | Premium |
|---|:---:|:---:|
| CRM (Contacts & Companies) | Yes | Yes |
| Finance (Journal & Ledger) | Yes | Yes |
| Bank & Payments | Yes | Yes |
| Purchase Orders & Invoices | Yes | Yes |
| Sales Orders & Invoices | Yes | Yes |
| Quotations & Delivery Orders | Yes | Yes |
| Multi-Stock Location | 1 | Unlimited |
| Project Management | — | Yes |
| Bank Reconciliation | — | Yes |
| Returns (RMA) | — | Yes |
| HR & Payroll | — | Yes |
| Fixed Assets & Depreciation | — | Yes |
| Activity Logs | — | Yes |

## Quick Start

```bash
git clone <repository-url>
cd redfluz-accounting
composer install
npm install && npm run build
cp .env.example .env
php artisan app:install
```

Default login: `admin@example.com` / `password`
