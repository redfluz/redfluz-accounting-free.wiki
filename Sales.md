# Sales Module

The Sales module manages the complete sales lifecycle — from quotations through orders, delivery, invoicing, returns, and financial adjustments. It supports two distinct product paths and integrates with the Chart of Accounts for double-entry bookkeeping and stock tracking via product ledgers.

---

## Pages and Features

### Quotations

| | |
|---|---|
| **Route** | `/quotations` |
| **Controller** | `QuotationController` |
| **Permission** | `QUOTATIONS` (read, add, update) |

Sales quotations / estimates sent to customers. Can be converted to either a Sales Order (physical products) or directly to a Sales Invoice (services).

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists quotations with search/date filters; eager-loads converted sales order and invoice |
| Create | `create` / `store` | Loads companies (debtors), contacts, products, statuses; generates QT number; calculates line totals |
| Inline Company | `storeCompany` | AJAX creation of a new debtor company; returns JSON |
| View | `show` | Displays quotation with lines, company, contact, conversion status |
| Edit | `edit` / `update` | Blocked if already converted; deletes all lines and recreates them |
| Convert | `convert` | **Key method**: If physical products exist, creates SalesOrder. If service-only, creates SalesInvoice directly. Uses pessimistic locking. |
| PDF | `pdf` | Generates A4 PDF via DomPDF |

**Status flow:** `DRAFT` → `SENT` → `ACCEPTED` → `CONVERTED` (also supports `REJECTED`, `EXPIRED`)

**Conversion logic:**
- Physical products → creates `SalesOrder` + `SalesOrderLines`, sets quotation status to `CONVERTED`
- Service-only → creates `SalesInvoice` + `SalesInvoiceLines` directly with `sales_type=SERVICE`

---

### Sales Orders

| | |
|---|---|
| **Route** | `/sales-orders` |
| **Controller** | `SalesOrderController` |
| **Permission** | `SALES_ORDERS` (read, add, update, remove, approve) |

Confirmed customer orders for physical products. Only physical products allowed (no services).

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists sales orders with search/date filters |
| Create | `create` / `store` | Validates physical products only; resolves discount/tax per line from product defaults; calculates subtotal/total |
| Inline Company | `storeCompany` | AJAX creation of a new debtor company |
| View | `show` | Displays SO with lines, delivery orders, quotation, invoice |
| Edit | `edit` / `update` | Only if DRAFT; deletes and recreates lines |
| Delete | `destroy` | Only if DRAFT |
| Approve | `approve` | Changes status DRAFT → APPROVED; no stock movement |
| Create Invoice | `createSalesInvoice` | Creates pending SalesInvoice directly from approved SO (no delivery order path); checks stock availability |
| PDF | `pdf` | Generates A4 PDF |

**Status flow:** `DRAFT` → `APPROVED` → `PARTIALLY_DELIVERED` → `DELIVERED` (also supports `CANCELLED`)

**Line term resolution:** `resolveSalesOrderLineTerms()` resolves discount (from product default, manual, or selected Discount model), tax (from product default, manual, or selected Tax model), calculates subtotal, discount amount, tax amount (inclusive or exclusive), and line total.

---

### Delivery Orders

| | |
|---|---|
| **Route** | `/delivery-orders` |
| **Controller** | `DeliveryOrderController` |
| **Permission** | `SALES_DELIVERY_ORDERS` (read, add, update, remove, approve) |

Physical shipment of products to customers. Linked to a Sales Order.

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists delivery orders with search/date filters |
| Create | `create` | Requires `sales_order` query param; loads SO with APPROVED or PARTIALLY_DELIVERED status |
| Store | `store` | Validates SO status, stock location, quantities don't exceed remaining (ordered - delivered); resolves/creates company address |
| View | `show` | Displays DO with linked invoice lookup |
| Edit | `edit` / `update` | Posted DOs: only shipping/address fields. Draft DOs: full edit including lines |
| Delete | `destroy` | Only if DRAFT |
| Post | `post` | **Key method — stock posting**: Creates ProductLedger entries (direction=OUT, status=ACTIVE, source=DELIVERY_ORDER); creates COGS journal entries (DR COGS, CR Inventory); updates `sales_order_lines.delivered_quantity`; updates SO status; sets shipping PENDING→SHIPPED |
| Create Invoice | `createSalesInvoice` | Creates SalesInvoice from POSTED delivery order; sets `deduct_inventory=false` (delivery already deducted stock) |
| PDF | `pdf` | Generates A4 PDF |

**Status flow:** `DRAFT` → `POSTED` → `CANCELLED`

**Stock posting detail:** When posted, the delivery order creates `product_ledgers` entries for each line (direction=OUT, status=ACTIVE). It also creates a journal entry in the `ledgers` table: DR COGS account (5000), CR Inventory account (1300). The SO's `delivered_quantity` is incremented and its status changes to PARTIALLY_DELIVERED or DELIVERED.

**Double stock deduction prevention:** The `invoiceOwnsStockDeduction()` check ensures stock is never deducted twice — either the delivery order or the invoice owns the movement, never both.

---

### Sales Invoices

| | |
|---|---|
| **Route** | `/sales-invoices` |
| **Controller** | `SalesInvoiceController` |
| **Permission** | `SALES_INVOICES` (read, add, update, remove, approve, cancel) |

Full CRUD with GL posting. Supports creation from SO, from DO, or standalone.

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists PENDING invoices (the "to approve" queue) |
| Create | `create` / `store` | Resolves commercial terms per line (discount, tax); creates invoice with IV number; syncs pending product movements |
| Inline Company | `storeCompany` | AJAX creation of a new debtor company |
| View | `show` | Shows invoice with lines, payments (ArLedger), return audit, deduct-inventory status |
| Edit | `edit` / `update` | Blocked if POSTED; deletes and recreates lines |
| Delete | `destroy` | Only if PENDING; also deletes pending product movements |
| Approve | `approve` | **Key method — GL posting**: Posts to AR ledger and General Ledger; sets status=POSTED; does NOT move stock |
| Reverse | `reverse` | Full reversal: creates reversing JournalEntry; soft-deletes AR entries; creates credit notes for unreturned quantities; creates product movements IN |
| Batch Approve | `batchApprove` | Approves multiple invoices in one transaction |
| Batch Cancel | `batchCancel` | Cancels multiple PENDING invoices |
| Deduct Inventory | `deductInventory` | For product invoices that bypassed delivery; sets `deduct_inventory=true`; activates pending product movements; creates COGS journal entries |
| Receive Return | `receiveReturn` | Accepts returned goods; creates IN product movements; creates SalesAdjustment (credit note); posts COGS reversal |
| Invoice PDF | `pdf` | Generates invoice PDF |
| Payment PDF | `paymentPdf` | Generates receipt/payment voucher PDF from ArLedger entries |

**Sub-pages:**

| Page | Route | Description |
|---|---|---|
| Cancelled | `/sales-invoices/cancelled` | Lists cancelled invoices; supports uncancel, PDF/Excel export |
| History | `/sales-invoices/history` | Lists posted invoices; supports clone (pre-fills create form), PDF/Excel export |

**Status flow:** `PENDING` → `POSTED` / `CANCELLED`

**Sales types:** `PRODUCT`, `SERVICE`, `RECURRING`, `DURATION`

---

### Sales Adjustments (Debit Notes / Credit Notes)

| | |
|---|---|
| **Route** | `/sales-adjustments` |
| **Controller** | `SalesAdjustmentController` |
| **Permission** | `SALES_ADJUSTMENTS` (read, add, update, approve, cancel) |

Manual financial adjustments linked to posted sales invoices.

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists PENDING adjustments |
| Create | `create` / `store` | Creates debit note or credit note linked to a posted invoice; validates accounts |
| Invoice Options | `invoiceOptions` | Returns JSON of posted invoices for a company |
| View | `show` | Shows adjustment with chart entries |
| Update | `update` | Full replacement of lines and charts |
| Approve | `approve` | Posts to GL via InvoiceLedgerPoster |
| Reverse | `reverse` | Creates reversing journal entry |
| Batch Approve | `batchApprove` | Approves multiple adjustments |
| Batch Cancel | `batchCancel` | Cancels multiple pending adjustments |
| PDF | `pdf` | Generates PDF |

**Account validation rules:**

- **Increase Adjustment (Debit Note):** DR Accounts Receivable (asset), CR Sales Revenue (income)
- **Decrease Adjustment (Credit Note):** DR Sales Revenue (income), CR Accounts Receivable (asset)

**Sub-pages:** Cancelled (with uncancel) and History — same pattern as Sales Invoices.

---

### Customer Outstanding

| | |
|---|---|
| **Route** | `/customer-outstanding` |
| **Controller** | `CustomerOutstandingController` |
| **Permission** | `SALES_CUSTOMER_OUTSTANDING` (read) |

Report showing unpaid sales invoices.

| Action | Method | Description |
|---|---|---|
| List | `index` | Shows posted invoices with outstanding balances; joins with payment totals; filters by outstanding/overdue/due_soon |
| Export Excel | `exportExcel` | Exports to .xlsx via PhpSpreadsheet |
| Export PDF | `exportPdf` | Exports to PDF (landscape) |

**Key computed fields:** `balance_amount`, `days_overdue`, `delivery_completion` percentage, `ordered_quantity`, `delivered_quantity`

---

## Complete Workflows

### Workflow A: Physical Product (Full Path)

```
1. QUOTATION (draft) -> set status=accepted
2. CONVERT quotation -> Creates SALES ORDER, copies lines
3. APPROVE Sales Order -> Status: DRAFT -> APPROVED (no stock movement)
4a. DELIVERY ORDER path:
    - Create DO from approved SO
    - POST DO:
      * Creates ProductLedger entries (OUT, ACTIVE, source=DELIVERY_ORDER)
      * Creates COGS journal: DR COGS, CR Inventory
      * Updates SO line delivered_quantity
      * Updates SO status -> PARTIALLY_DELIVERED or DELIVERED
    - Create Invoice from DO (deduct_inventory=false, stock already moved)
    - APPROVE Invoice:
      * Posts to AR ledger (DR AR, CR Revenue, CR Tax, DR Discount)
      * Posts to General Ledger
      * Status -> POSTED

4b. DIRECT Invoice path (skip delivery):
    - Create Invoice from SO (creates PENDING product movements as reservation)
    - APPROVE Invoice: Posts to AR + GL (revenue recognition)
    - DEDUCT INVENTORY:
      * Sets deduct_inventory=true on all lines
      * Activates pending product movements -> ACTIVE
      * Creates COGS journal entries
```

### Workflow B: Service (Direct Path)

```
1. QUOTATION (draft) -> set status=accepted
2. CONVERT quotation:
   -> Detects NO physical products (service-only)
   -> Creates SALES INVOICE directly with sales_type=SERVICE
3. APPROVE Invoice -> Posts to AR + GL (no stock movement for services)
```

### Workflow C: Direct Sales Invoice (No Quotation/SO)

```
1. CREATE invoice directly -> Status = PENDING
2. APPROVE -> Posts to AR + GL
3. DEDUCT INVENTORY (for product invoices) -> Moves stock
```

### Workflow D: Sales Return

```
1. Invoice must be POSTED
2. RECEIVE RETURN:
   - Creates IN product movements (SALES_RETURN source)
   - Creates COGS reversal: DR Inventory, CR COGS
   - Creates SalesAdjustment (DECREASE_ADJUSTMENT / credit note)
   - Posts adjustment to GL via InvoiceLedgerPoster
   - Increments returned_quantity on invoice lines
```

### Workflow E: Invoice Reversal (Full Undo)

```
1. REVERSE:
   - Creates reversing JournalEntry (swapped debit/credit)
   - Soft-deletes AR entries
   - For each unreturned product line: creates IN product movement + credit note
   - Sets reversal_journal_id on invoice
```

### Workflow F: Sales Adjustment (Manual Debit/Credit Note)

```
1. CREATE adjustment linked to posted invoice
   - Choose subtype: INCREASE_ADJUSTMENT or DECREASE_ADJUSTMENT
   - Select debit/credit accounts (validated by subtype)
2. APPROVE -> Posts to GL via InvoiceLedgerPoster
3. REVERSE -> Creates reversing journal entry
```

---

## Database Tables

### Quotation Tables

**`quotations`** — Quotation documents

| Column | Type | Notes |
|---|---|---|
| id | uuid | PK |
| company_id | uuid | FK to companies (customer) |
| contact_id | uuid | FK to contacts |
| status | enum | QuotationStatus |
| document_number | string | Auto-generated (QT prefix) |
| reference_number | string | |
| date | date | |
| expiry_date | date | |
| is_converted | boolean | |
| converted_at | datetime | |
| attachment_path | string | |
| notes | text | |

**`quotation_lines`** — Line items

| Column | Type | Notes |
|---|---|---|
| quotation_id | uuid | FK |
| product_id | uuid | FK to products |
| product_name | string | Denormalized |
| quantity | integer | |
| unit_price | decimal(12,2) | |
| total_amount | decimal(12,2) | |
| description | text | |

### Sales Order Tables

**`sales_orders`** — Sales order documents

| Column | Type | Notes |
|---|---|---|
| id | uuid | PK |
| company_id | uuid | FK to companies |
| contact_id | uuid | FK to contacts |
| quotation_id | uuid | FK (nullable) |
| status | enum | SalesOrderStatus |
| document_number | string | Auto-generated (SO prefix) |
| customer_reference_number | string | |
| order_date | date | |
| expected_delivery_date | date | |
| subtotal | decimal(12,2) | |
| total_amount | decimal(12,2) | |

**`sales_order_lines`** — Line items with full pricing breakdown

| Column | Type | Notes |
|---|---|---|
| sales_order_id | uuid | FK |
| product_id | uuid | FK |
| ordered_quantity | decimal(15,4) | |
| delivered_quantity | decimal(15,4) | Tracked by DO posting |
| unit_price | decimal(12,2) | |
| discount_id / discount_type / discount_value / discount_amount | | Discount details |
| tax_id / tax_rate / tax_amount / tax_mode | | Tax details |
| warranty_months | integer | |

### Delivery Order Tables

**`delivery_orders`** — Delivery/shipping documents

| Column | Type | Notes |
|---|---|---|
| id | uuid | PK |
| sales_order_id | uuid | FK |
| company_address_id | uuid | FK to company_addresses |
| stock_location_id | uuid | FK to stock_locations |
| courier_company_id | uuid | FK to companies (nullable) |
| status | enum | DeliveryOrderStatus |
| shipping_status | enum | ShippingStatus |
| document_number | string | Auto-generated (DO prefix) |
| delivery_date | date | |
| shipping_date | date | |
| recipient_name | string | |
| recipient_phone | string | |
| delivery_address | text | |
| tracking_number | string | |

**`delivery_order_lines`** — Line items

| Column | Type | Notes |
|---|---|---|
| delivery_order_id | uuid | FK |
| sales_order_line_id | uuid | FK |
| product_id | uuid | FK |
| quantity | decimal(15,4) | |
| unit_price | decimal(12,2) | |
| unit_cost | decimal(12,2) | COGS per unit |

### Sales Invoice Tables

**`sales_invoices`** — Invoice documents

| Column | Type | Notes |
|---|---|---|
| id | uuid | PK |
| company_id | uuid | FK to companies |
| contact_id | uuid | FK to contacts |
| sales_type | enum | SalesType |
| status | enum | LedgerStatus |
| document_number | string | Auto-generated (IV prefix) |
| sales_order_id | uuid | FK (nullable) |
| quotation_id | uuid | FK (nullable) |
| date | date | |
| due_date | date | |
| subtotal | decimal(12,2) | |
| total_amount | decimal(12,2) | |
| reversal_journal_id | uuid | FK to journal_entries (nullable) |

**`sales_invoice_lines`** — Line items with full pricing and return tracking

| Column | Type | Notes |
|---|---|---|
| sales_invoice_id | uuid | FK |
| product_id | uuid | FK |
| quantity | integer | |
| returned_quantity | decimal(15,4) | Cumulative returns |
| unit_price | decimal(12,2) | |
| deduct_inventory | boolean | Whether stock was deducted via this invoice |
| discount/tax fields | | Same pattern as SO lines |
| warranty_months | integer | |

**`sales_invoice_charts`** — Configuration table mapping default accounts per company

| Column | Purpose |
|---|---|
| company_id | Company scope (null = global default) |
| receivable_id | AR account (default: 1200) |
| revenue_id | Revenue account (default: 4000) |
| tax_id | Tax Payable account (default: 2500) |
| discount_id | Sales Discounts account (default: 4050) |
| cogs_id | COGS account (default: 5000) |
| inventory_id | Inventory account (default: 1300) |

### Sales Adjustment Tables

**`sales_adjustments`** — Debit/credit note documents

| Column | Type | Notes |
|---|---|---|
| company_id | uuid | FK to companies |
| subtype | enum | INCREASE_ADJUSTMENT / DECREASE_ADJUSTMENT |
| status | enum | LedgerStatus |
| document_number | string | DN / CN prefix |
| reversal_journal_id | uuid | FK (nullable) |

**`sales_adjustment_lines`** — Line items with full pricing breakdown

**`sales_adjustment_charts`** — Double-entry rows (debit leg + credit leg)

### Shared Ledger Tables

| Table | Purpose |
|---|---|
| `product_ledgers` | Stock movements (delivery orders, returns, invoice deductions) |
| `ledgers` | General ledger entries |
| `ar_ledgers` | Accounts receivable sub-ledger |
| `document_sequences` | Auto-numbering counters |

---

## Document Numbering

| Document | Prefix | LedgerSubType |
|---|---|---|
| Quotation | QT | N/A (not a ledger document) |
| Sales Order | SO | N/A (not a ledger document) |
| Delivery Order | DO | N/A (stock movement) |
| Sales Invoice | IV | `sales_invoice` |
| Manual Sales Invoice | MIV | `manual_sales_invoice` |
| Receipt | RCP | `receipt` |
| Increase Adjustment (Debit Note) | DN | `increase_adjustment` |
| Decrease Adjustment (Credit Note) | CN | `decrease_adjustment` |
| Journal Entry | JV | `journal` |

---

## Enums Reference

| Enum | Values | Used By |
|---|---|---|
| `QuotationStatus` | DRAFT, SENT, ACCEPTED, REJECTED, EXPIRED, CONVERTED | Quotation |
| `SalesOrderStatus` | DRAFT, APPROVED, PARTIALLY_DELIVERED, DELIVERED, CANCELLED | SalesOrder |
| `DeliveryOrderStatus` | DRAFT, POSTED, CANCELLED | DeliveryOrder |
| `LedgerStatus` | PENDING, CANCELLED, POSTED | SalesInvoice, SalesAdjustment |
| `SalesType` | PRODUCT, SERVICE, RECURRING, DURATION | SalesInvoice |
| `ShippingStatus` | PENDING, SHIPPED | DeliveryOrder |
| `ProductMovementSource` | SALES_ORDER, DELIVERY_ORDER, SALES_INVOICE, SALES_RETURN | product_ledgers.source_type |
| `ProductMovementDirection` | IN, OUT | product_ledgers.direction |
| `ProductMovementStatus` | PENDING, ACTIVE | product_ledgers.status |

---

## Posting Logic

### Invoice Approval (Revenue Recognition)

When a sales invoice is approved:

**Receivable service** writes to `ar_ledgers`:
- Uses SalesInvoiceChart config to find the receivable account (default: 1200 AR)
- Creates AR entry showing what the customer owes

**Ledger service** writes to `ledgers` (general ledger):
- DR Accounts Receivable (1200) — total invoice amount
- CR Sales Revenue (4000) — gross sales
- CR Tax Payable (2500) — tax amount (if any)
- DR Sales Discounts (4050) — discount amount (if any)

Cost of goods is NOT posted here — it's posted separately via stock movement.

### COGS Posting (Stock Movement)

When stock moves (via DO posting or deduct-inventory):
- DR COGS (5000) — cost of goods sold
- CR Inventory (1300) — inventory asset reduction
- Written to `ledgers` table as type=JOURNAL

Product_ledgers entries created with status=ACTIVE.

### Sales Return COGS Reversal

- DR Inventory (1300) — stock comes back
- CR COGS (5000) — cost of sales reversed

---

## Special Behaviors

### Double Stock Deduction Prevention

The `deduct_inventory` boolean on SalesInvoiceLine and the `invoiceOwnsStockDeduction()` check in DeliveryOrderController ensure stock is never deducted twice — either the delivery order or the invoice owns the movement, never both.

### Pending Stock Reservation

When an invoice is created from an SO (without delivery), PENDING product movements are created as reservations. These block other documents from using the same stock but don't actually reduce it until `deductInventory` is called.

### Variant Stock Pooling

`ensureSalesStockCanBeReserved()` checks stock across parent products AND their variants, allowing an SO to use a parent product and draw from variant stock.

### Address Auto-Creation

DeliveryOrderController's `companyAddress()` method normalizes addresses and auto-creates CompanyAddress records if the submitted address doesn't match any existing one.

### Return Tracking

SalesInvoiceLine.returned_quantity tracks cumulative returns. The receive-return action increments this. The reverse action sets it to full quantity.

---

## Configuration

### `sales_invoice_charts`

Maps Chart of Accounts for sales invoice posting. Seeded with: receivable=1200, revenue=4000, tax=2500, discount=4050, cogs=5000, inventory=1300.

### `chart_settings` (global)

Provides system-wide default accounts: `cogs_chart_uuid`, `inventory_chart_uuid`. Used by DeliveryOrder posting and deduct-inventory to find COGS and Inventory accounts.

### `document_sequences`

Auto-incrementing counters for document number generation. One row per document type. Atomically incremented using `lockForUpdate`.

### `settings` (system)

Company-wide settings (name, logo, address) used on PDFs.
