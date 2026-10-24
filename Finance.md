# Finance Module

The Finance module is the operational heart of the accounting system. It manages journal entries (the primary way to record financial transactions), the general ledger, and configuration for taxes, discounts, and currencies.

## Sidebar Location

**FINANCE** folder with two groupings:
- **OPERATIONS**: Journal, Cancelled Journal Entries, Journal Entries History
- **ACCOUNTS**: Ledgers, Taxes, Discounts, Currencies

## Core Concepts

### Journal Entries

Journal entries are the primary mechanism for recording financial transactions. Each entry contains one or more line items (charts) with debit and credit amounts that must balance. The journal entry lifecycle is:

```
Draft → Approved (Posted) → (Optional) Cancelled
```

- **Draft**: Editable and deletable. No impact on ledgers or financial reports.
- **Approved**: Locked for editing. Creates ledger entries. Reflected in all financial reports.
- **Cancelled**: Reverses the ledger entries. Record remains for audit. Can be uncancelled.

### General Ledger

The general ledger is an immutable record of all posted financial transactions. Every approved journal entry, receipt, payment voucher, invoice, refund, and adjustment creates ledger lines. The ledger is the single source of truth for account balances used in financial reports.

### Ledger Types and Sub-Types

Ledger entries are categorised by their source:

| Type | Sub-Types | Prefix |
|---|---|---|
| Invoice | Sales Invoice, Manual Sales Invoice, Purchase Invoice | `IV`, `MIV`, `PI` |
| Payment | Receipt, Payment Voucher | `RCP`, `PV` |
| Journal | Manual journal entries | `JV` |
| Stock | Stock Variance | `STK` |
| Adjustment | Increase Adjustment, Decrease Adjustment, Purchase Debit Note, Purchase Credit Note | `DN`, `CN`, `PDN`, `PCN` |
| Refund | Receipt Refund, Supplier Refund, Refund | `RR`, `SR`, `RF` |
| Transfer | Transfer, Withdrawal | `TR`, `WD` |
| Bank | Bank Journal | `BJ` |

## Pages

### Journal Entries

| | |
|---|---|
| **Route** | `/journal-entries` |
| **Route Name** | `finance.journal-entries.index` |
| **Controller** | `Finance\JournalEntryController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Manual journal entries for recording transactions that don't originate from other modules (e.g., accruals, adjustments, corrections).

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /journal-entries` | All draft/approved journal entries |
| Create | `create()` | `GET /journal-entries/create` | New journal entry form |
| Store | `store()` | `POST /journal-entries` | Save new journal entry |
| View | `show()` | `GET /journal-entries/{id}` | View journal entry details |
| Edit | `edit()` | `GET /journal-entries/{id}/edit` | Edit draft journal entry |
| Update | `update()` | `PUT /journal-entries/{id}` | Save changes |
| Approve | `approve()` | `PATCH /journal-entries/{id}/approve` | Post/approve a single entry |
| Batch Approve | `batchApprove()` | `POST /journal-entries/batch-approve` | Approve multiple entries at once |
| Batch Cancel | `batchCancel()` | `POST /journal-entries/batch-cancel` | Cancel multiple entries at once |
| Reverse | `reverse()` | `PATCH /journal-entries/{id}/reverse` | Create a reversing journal entry |
| PDF | `pdf()` | `GET /journal-entries/{id}/pdf` | Download as PDF |
| Delete | `destroy()` | `DELETE /journal-entries/{id}` | Delete draft entry |

**Key Fields**: `document_number`, `date`, `description`, `status` (draft/approved/cancelled), `approved_by`, `approved_at`

**Journal Entry Lines** (`journal_entry_charts`):
| Field | Description |
|---|---|
| `chart_id` | Which account |
| `debit` | Debit amount |
| `credit` | Credit amount |
| `description` | Line description |

---

### Cancelled Journal Entries

| | |
|---|---|
| **Route** | `/journal-entries/cancelled` |
| **Route Name** | `finance.journal-entries.cancelled.index` |
| **Controller** | `Finance\JournalEntry\CancelledController` |
| **Permissions** | read |

Read-only view of all cancelled journal entries with export options.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /journal-entries/cancelled` | All cancelled entries |
| View | `show()` | `GET /journal-entries/cancelled/{id}` | View cancelled entry details |
| Uncancel | `uncancel()` | `PATCH /journal-entries/cancelled/{id}/uncancel` | Restore a cancelled entry |
| Export PDF | `exportPdf()` | `GET /journal-entries/cancelled/export-pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /journal-entries/cancelled/export-excel` | Download as Excel |

---

### Journal Entries History

| | |
|---|---|
| **Route** | `/journal-entries/history` |
| **Route Name** | `finance.journal-entries.history.index` |
| **Controller** | `Finance\JournalEntry\HistoryController` |
| **Permissions** | read |

Read-only view of all posted (approved) journal entries. This is the permanent financial record.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /journal-entries/history` | All posted entries |
| View | `show()` | `GET /journal-entries/history/{id}` | View posted entry details |
| Export PDF | `exportPdf()` | `GET /journal-entries/history/export-pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /journal-entries/history/export-excel` | Download as Excel |

---

### Ledgers

| | |
|---|---|
| **Route** | `/ledgers` |
| **Route Name** | `finance.ledgers.index` |
| **Controller** | `Finance\LedgerController` |
| **Permissions** | read, update |

The general ledger shows all posted transactions across all accounts. This is a read-only view of the immutable financial history.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /ledgers` | All ledger entries with filters |
| Export PDF | `exportPdf()` | `GET /ledgers/export-pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /ledgers/export-excel` | Download as Excel |

**Key Fields**: `chart_id`, `company_id`, `product_id`, `contact_id`, `debit`, `credit`, `type`, `sub_type`, `document_number`, `date`, `description`

---

### Taxes

| | |
|---|---|
| **Route** | `/taxes` |
| **Route Name** | `finance.taxes.index` |
| **Controller** | `Finance\TaxController` |
| **Permissions** | read, add, update, remove |

Tax rate configuration. Taxes can be applied to sales and purchase documents.

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Key Fields**:
| Field | Description |
|---|---|
| `name` | Tax name (e.g., "SST 6%", "GST 8%") |
| `rate` | Tax rate percentage |
| `mode` | `exclusive` (added on top of price) or `inclusive` (included in price) |

---

### Discounts

| | |
|---|---|
| **Route** | `/discounts` |
| **Route Name** | `finance.discounts.index` |
| **Controller** | `Finance\DiscountController` |
| **Permissions** | read, add, update, remove |

Discount configuration for use on invoices and other documents.

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Key Fields**:
| Field | Description |
|---|---|
| `name` | Discount name |
| `rate` | Discount rate (if percentage) |
| `type` | `amount` (fixed value) or `percent` (percentage) |
| `value` | The discount value |

---

### Currencies

| | |
|---|---|
| **Route** | `/currencies` |
| **Route Name** | `finance.currencies.index` |
| **Controller** | `Finance\CurrencyController` |
| **Permissions** | read, add, update, remove |

Multi-currency support. The system's default currency is set in System Settings.

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Key Fields**:
| Field | Description |
|---|---|
| `name` | Currency name (e.g., "Malaysian Ringgit") |
| `code` | ISO code (e.g., "MYR") |
| `symbol` | Currency symbol (e.g., "RM") |
| `exchange_rate` | Exchange rate relative to base currency |
| `is_active` | Whether the currency is available for selection |

## Database Tables

| Table | Purpose |
|---|---|
| `journal_entries` | Manual journal entry headers |
| `journal_entry_charts` | Journal entry line items (debit/credit per chart) |
| `ledgers` | Immutable posted transaction lines (all sources) |
| `taxes` | Tax rate definitions |
| `discounts` | Discount definitions |
| `currencies` | Currency definitions with exchange rates |

## Related Modules

- **Chart of Accounts** — Journal entries post against charts; ledgers reference charts for balances
- **Bank** — Receipts and payment vouchers create ledger entries
- **Sales** — Sales invoices create ledger entries (AR, revenue, tax)
- **Purchases** — Purchase invoices create ledger entries (AP, inventory/expense, tax)
- **System** — Default currency from settings is used across all financial records
