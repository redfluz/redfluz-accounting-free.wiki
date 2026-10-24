# Chart of Accounts Module

The Chart of Accounts module is the foundation of the accounting system. It manages the account structure (chart types and individual charts), configures system-level account mappings, and generates financial reports (Profit & Loss, Balance Sheet, Trial Balance).

## Sidebar Location

**CHART OF ACCOUNTS** folder with two groupings:
- **STRUCTURE**: Chart, Chart Type, Chart Setting
- **REPORTS**: Profit & Loss, Balance Sheet, Trial Balance

## Core Concepts

### Chart Types

Chart types represent the accounting categories that charts belong to. Every chart must be assigned a chart type.

| Chart Type | Accounting Equation | Normal Balance |
|---|---|---|
| **Asset** | Assets = Liabilities + Equity + Income - Expenses | Debit |
| **Liability** | (same) | Credit |
| **Equity** | (same) | Credit |
| **Income** | (same) | Credit |
| **Expenses** | (same) | Debit |
| **None** | No accounting classification | N/A |

### Charts

Charts are the individual accounts in the chart of accounts (e.g., "Cash on Hand", "Accounts Receivable", "Sales Revenue"). Each chart belongs to one chart type and is referenced by every posting transaction in the system.

### Chart Settings

Chart settings map system-level concepts to specific charts. There is only one chart settings record (singleton). It defines which charts to use for:

| Setting | Purpose |
|---|---|
| `cogs_chart_id` | Cost of Goods Sold account |
| `income_chart_id` | Default income account |
| `bank_chart_id` | Default bank account |
| `cash_chart_id` | Default cash drawer account |
| `cash_in_transit_chart_id` | Cash in transit (between drawer and bank) |
| `e_wallet_chart_id` | Default e-wallet account |
| `client_chart_id` | Accounts receivable (client/debtors) |
| `vendor_chart_id` | Accounts payable (vendor/creditors) |
| `inventory_chart_id` | Inventory asset account |
| `stock_shortage_chart_id` | Stock shortage/loss account |
| `stock_surplus_chart_id` | Stock surplus/gain account |
| `deposit_chart_id` | Deposit account |
| `input_tax_chart_id` | Input tax (GST/VAT paid on purchases) |
| `output_tax_chart_id` | Output tax (GST/VAT collected on sales) |
| `retained_arnings_chart_id` | Retained earnings account |
| `disposal_gain_chart_id` | Gain on asset disposal |
| `disposal_loss_chart_id` | Loss on asset disposal |
| `employee_advance_chart_id` | Employee advances |

The chart settings also include a `retained_earnings_formula` field for custom retained earnings calculations.

## Pages

### Charts

| | |
|---|---|
| **Route** | `/charts` |
| **Route Name** | `chart-of-account.charts.index` |
| **Controller** | `ChartOfAccount\ChartController` |
| **Permissions** | read, add, update, remove |

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /charts` | All charts with type, code, name |
| Export | `exportExcel()` | `GET /charts/export-excel` | Download charts as Excel |
| Create | `create()` | `GET /charts/create` | New chart form |
| Store | `store()` | `POST /charts` | Save new chart |
| Edit | `edit()` | `GET /charts/{chart}/edit` | Edit chart form |
| Update | `update()` | `PUT /charts/{chart}` | Save chart changes |
| Delete | `destroy()` | `DELETE /charts/{chart}` | Delete chart (if no ledger entries reference it) |

**Key Fields**: `code`, `name`, `chart_type_id`, `description`, `is_active`

---

### Chart Types

| | |
|---|---|
| **Route** | `/chart-types` |
| **Route Name** | `chart-of-account.chart-types.index` |
| **Controller** | `ChartOfAccount\ChartTypeController` |
| **Permissions** | read, add, update, remove |

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Key Fields**: `name`, `type` (enum: asset, liability, equity, income, expenses, none)

---

### Chart Settings

| | |
|---|---|
| **Route** | `/chart-settings` |
| **Route Name** | `chart-of-account.chart-settings.index` |
| **Controller** | `ChartOfAccount\ChartSettingController` |
| **Permissions** | read, add, update, remove |

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /chart-settings` | View all system account mappings |
| Edit | `edit()` | `GET /chart-settings/{id}/edit` | Edit a mapping |
| Update | `update()` | `PUT /chart-settings/{id}` | Save mapping changes |

---

### Chart Reports

| | |
|---|---|
| **Route** | `/chart-reports` |
| **Route Name** | `chart-of-account.chart-reports.index` |
| **Controller** | `ChartOfAccount\ChartReportController` |
| **Permissions** | read, add, update, remove |

Custom financial report templates. Each report defines a structure of detail lines (rows) that pull values from charts using formulas.

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Report Output**:
| Action | Method | Route | Description |
|---|---|---|---|
| View | `show()` | `GET /chart-reports/{id}/output` | Render the report with live data |
| Export PDF | `exportPdf()` | `GET /chart-reports/{id}/output/pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /chart-reports/{id}/output/excel` | Download as Excel |

### Chart Report Details

Each report has detail lines (rows) that define what to show. Details can be nested (parent-child) and use formulas referencing chart codes.

| Action | Method | Route | Description |
|---|---|---|---|
| Create | `create()` | `GET /chart-reports/{report}/details/create` | Add a new row |
| Store | `store()` | `POST /chart-reports/{report}/details` | Save new row |
| Edit | `edit()` | `GET /chart-reports/{report}/details/{detail}/edit` | Edit row |
| Update | `update()` | `PUT /chart-reports/{report}/details/{detail}` | Save row changes |
| Delete | `destroy()` | `DELETE /chart-reports/{report}/details/{detail}` | Remove row |

---

### Profit & Loss

| | |
|---|---|
| **Route** | `/profit-loss` |
| **Route Name** | `chart-of-account.profit-loss.index` |
| **Controller** | `ChartOfAccount\ProfitLossController` |
| **Permissions** | read |

Standard financial report showing income minus expenses over a period.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| View | `index()` | `GET /profit-loss` | Display P&L report |
| Export PDF | `exportPdf()` | `GET /profit-loss/pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /profit-loss/excel` | Download as Excel |
| Clean PDF | `exportCleanPdf()` | `GET /profit-loss/clean-pdf` | Download printer-friendly PDF |

---

### Balance Sheet

| | |
|---|---|
| **Route** | `/balance-sheet` |
| **Route Name** | `chart-of-account.balance-sheet.index` |
| **Controller** | `ChartOfAccount\BalanceSheetController` |
| **Permissions** | read |

Standard financial report showing assets, liabilities, and equity at a point in time.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| View | `index()` | `GET /balance-sheet` | Display Balance Sheet |
| Export PDF | `exportPdf()` | `GET /balance-sheet/pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /balance-sheet/excel` | Download as Excel |
| Clean PDF | `exportCleanPdf()` | `GET /balance-sheet/clean-pdf` | Download printer-friendly PDF |

---

### Trial Balance

| | |
|---|---|
| **Route** | `/trial-balance` |
| **Route Name** | `chart-of-account.trial-balance.index` |
| **Controller** | `ChartOfAccount\TrialBalanceController` |
| **Permissions** | read |

Lists all charts with their debit and credit balances. Used to verify that total debits equal total credits.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| View | `index()` | `GET /trial-balance` | Display Trial Balance |
| Export PDF | `exportPdf()` | `GET /trial-balance/pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /trial-balance/excel` | Download as Excel |

## Database Tables

| Table | Purpose |
|---|---|
| `chart_types` | Account categories (asset, liability, equity, income, expenses, none) |
| `charts` | Individual accounts (code, name, type, is_active) |
| `chart_settings` | Singleton: system-level account mappings (COGS, income, bank, cash, tax, etc.) |
| `chart_reports` | Custom financial report templates |
| `chart_report_details` | Report rows with formulas referencing charts |

## Related Modules

- **Finance** — Journal entries post debits/credits against charts
- **Bank** — Receipts, payment vouchers, and transfers reference charts for ledger entries
- **Sales** — Invoices post revenue entries against income charts
- **Purchases** — Invoices post expense/asset entries against cost charts
- **Inventory** — Stock movements post against inventory, COGS, shortage, and surplus charts
- **System** — Chart settings are configured as part of system setup
