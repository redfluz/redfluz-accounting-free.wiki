# Purchases Module

The Purchases module manages the complete procurement lifecycle — from supplier purchase orders through goods receipt, invoicing, returns, and financial adjustments. It integrates with the Chart of Accounts for double-entry bookkeeping and tracks stock movements via product ledgers.

---

## Pages and Features

### Purchase Order Settings

| | |
|---|---|
| **Route** | `/purchase-order-settings` |
| **Controller** | `PurchaseOrderSettingController` |
| **Permission** | `PURCHASE_ORDER_SETTINGS` (read, update) |

Singleton configuration for default values applied when creating new purchase orders.

**Key fields:** `default_credit_term_days`, `default_required_days`, `default_rfq_response_days`

---

### Purchase Orders

| | |
|---|---|
| **Route** | `/purchase-orders` |
| **Controller** | `PurchaseOrderController` |
| **Permission** | `PURCHASE_ORDERS` (read, add, update, remove, approve) |

Full CRUD for purchase orders with attachment support (max 10 files).

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists POs with search/date filters |
| Create | `create` / `store` | Loads creditors, contacts, default credit terms; generates document number; calculates subtotal |
| View | `show` | Displays PO with lines, attachments, linked invoice |
| Edit | `edit` / `update` | Blocked if PO is locked (approved); replaces all lines |
| Delete | `destroy` | Deletes PO + lines + attachments in transaction |
| Approve | `approve` | Locks PO (sets `approved_by/at/name`); requires non-empty lines, no existing invoice |
| Create Invoice | `createPurchaseInvoice` | Creates PurchaseInvoice from approved PO; copies PO lines to invoice lines |
| PDF | `pdf` | Generates PDF via DomPDF |
| Download | `downloadAttachment` | Streams file download |

**Key fields:** `company_id`, `contact_id`, `purchase_type` (bill/purchase), `document_number`, `supplier_reference_number`, `supplier_sales_order_number`, `date`, `expected_date`, `credit_term_days`, `due_date`, `subtotal`, `tax_amount`, `total_amount`, `notes`, `is_partial_received`, `is_received`

**PO Locking:** When approved, `abortIfLocked()` prevents edits/deletes. The PO becomes read-only.

**PO Receiving Status:** `recomputePurchaseOrderStatus()` updates `is_received` and `is_partial_received` based on GRN movements.

---

### Goods Receipts

| | |
|---|---|
| **Route** | `/goods-receipts` |
| **Controller** | `GoodsReceiptController` |
| **Permission** | `GOODS_RECEIPTS` (read, add, update, remove, approve) |

Tracks physical stock received against approved purchase orders.

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists GRNs grouped by document_number; filter by completion (complete/partial/none) |
| Create | `create` / `store` | PO selector; validates quantities against remaining PO quantities; writes ProductLedger rows (direction=IN, status=PENDING) |
| View | `show` | Displays GRN with receipt lines showing ordered/received/shortfall quantities |
| Edit | `edit` / `update` | Blocked if any line is ACTIVE or invoice already posted |
| Delete | `destroy` | Soft-deletes pending GRN; blocked if any line is ACTIVE |
| Approve | `approve` | Sets all pending lines to ACTIVE; recomputes PO receiving status |

**Special behavior:** GRNs do not have their own database table. Receipt lines are stored in `product_ledgers` with `source_type=GOODS_RECEIPT`, `direction=IN`.

---

### Goods Receipt Adjustments

| | |
|---|---|
| **Route** | `/goods-receipt-adjustments` |
| **Controller** | `GoodsReceiptAdjustmentController` |
| **Permission** | `GOODS_RECEIPT_ADJUSTMENTS` (read, add, approve, cancel) |

Signed correction movements for GRN quantities.

| Action | Method | Description |
|---|---|---|
| List (pending) | `index` | Lists pending corrections grouped by document_number |
| List (history) | `history` | Lists posted corrections |
| List (cancelled) | `cancelled` | Lists cancelled corrections |
| Create | `create` / `store` | Shows current quantities and ceilings; books IN/OUT correction rows as PENDING |
| Approve document | `approveDocument` | Posts all pending corrections for a document |
| Approve single | `approve` | Sets pending correction to ACTIVE; recomputes PO status |
| Cancel | `cancel` | Cancels an active correction; recomputes PO status |
| Uncancel | `uncancel` | Restores cancelled correction to ACTIVE |
| Delete | `destroy` | Discards a pending correction |

IN adds to received quantity, OUT subtracts. Also stored in `product_ledgers`.

---

### Purchase Invoices

| | |
|---|---|
| **Route** | `/purchase-invoices` |
| **Controller** | `PurchaseInvoiceController` |
| **Permission** | `PURCHASE_INVOICES` (read, add, update, remove, approve, cancel) |

Full CRUD with GL posting. Supports standalone creation or creation from approved PO.

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists pending invoices with `paid_amount` subquery from PaymentVoucher |
| Create | `create` / `store` | Resolves debit/credit accounts from ChartSetting; handles tax; creates optional PaymentVoucher for on-account payment |
| View | `show` | Shows invoice with lines and linked payments |
| Edit | `edit` / `update` | Blocked if posted or linked payments have ledger entries |
| Delete | `destroy` | Blocked if generated from PO |
| Approve | `approve` | Posts to GL: validates debit=credit, writes `ap_ledgers` + `ledgers`, posts payment vouchers |
| Reverse | `reverse` | Creates reversing journal entry with swapped debit/credit |
| Batch Approve | `batchApprove` | Approves multiple invoices in single transaction |
| Batch Cancel | `batchCancel` | Cancels multiple pending invoices |
| Invoice PDF | `pdf` | Invoice PDF |
| Payment PDF | `paymentPdf` | Payment voucher PDF |

**Sub-pages:**

| Page | Route | Description |
|---|---|---|
| Cancelled | `/purchase-invoices/cancelled` | Lists cancelled invoices; supports uncancel, PDF/Excel export |
| History | `/purchase-invoices/history` | Lists posted invoices; supports clone (pre-fills create form), PDF/Excel export |

---

### Purchase Adjustments (Debit Notes / Credit Notes)

| | |
|---|---|
| **Route** | `/purchase-adjustments` |
| **Controller** | `PurchaseAdjustmentController` |
| **Permission** | `PURCHASE_ADJUSTMENTS` (read, add, update, remove, approve, cancel) |

Financial corrections linked to posted purchase invoices.

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists pending adjustments |
| Create | `create` / `store` | Validates linked posted invoice; validates account roles |
| Invoice Options | `invoiceOptions` | Returns searchable posted purchase invoices for reference selection |
| View | `show` | Shows adjustment with lines |
| Update | `update` | Replaces all lines |
| Approve | `approve` | Posts via InvoiceLedgerPoster; validates debit=credit balance |
| Reverse | `reverse` | Creates reversing journal entry |
| Batch Approve | `batchApprove` | Approves multiple adjustments |
| Batch Cancel | `batchCancel` | Cancels multiple pending adjustments |

**Account validation rules:**

- **Debit Note:** expense/asset account (debit) + payable account (credit)
- **Credit Note:** payable account (debit) + expense/asset account (credit)

**Sub-pages:** Cancelled (with uncancel) and History — same pattern as Purchase Invoices.

---

### Purchase Returns

| | |
|---|---|
| **Route** | `/purchase-returns` |
| **Controller** | `PurchaseReturnController` |
| **Permission** | `PURCHASE_RETURNS` (read, add, approve, cancel) |

Stock returns to suppliers. Does NOT post to the general ledger — only affects stock.

| Action | Method | Description |
|---|---|---|
| List | `index` | Lists returns from ProductLedger where `source_type=PURCHASE_RETURN` |
| Create | `create` | Shows available GRN lines grouped by company/document for return selection |
| Store | `store` | Validates against active GRN line; creates ProductLedger row (direction=OUT, status=PENDING) |
| View | `show` | Shows return and its source GRN line |
| Approve | `approve` | Verifies sufficient saleable stock; sets status=ACTIVE |
| Batch Approve | `batchApprove` | Approves multiple returns |
| Batch Cancel | `batchCancel` | Cancels multiple pending returns |
| Delete | `destroy` | Deletes pending return |

Financial corrections for returns are handled separately via Purchase Adjustments (Credit Notes).

---

### Supplier Outstanding

| | |
|---|---|
| **Route** | `/supplier-outstanding` |
| **Controller** | `SupplierOutstandingController` |
| **Permission** | `SUPPLIER_OUTSTANDING` (read) |

Report showing unpaid purchase invoices.

| Action | Method | Description |
|---|---|---|
| List | `index` | Joins PurchaseInvoice with PaymentVoucher totals; filters by outstanding/overdue/due_soon |
| Export Excel | `exportExcel` | Excel export |
| Export PDF | `exportPdf` | PDF export |

**Key computed fields:** `balance_amount` (invoice total minus payments), `days_overdue`, `receipt_completion`

---

## Complete Workflow

```
1. PURCHASE ORDER (PO-xxxxx)
   Create -> Add Lines -> [Approve] -> Locked
                            |
   (optional: Create Purchase Invoice from approved PO)

2. GOODS RECEIPT (GRN-xxxxx)
   Select approved PO -> Enter received quantities -> [Approve]
   -> Stock moves to ACTIVE (product_ledgers: direction=IN)
   -> PO receiving status updated (partial/complete)

3. GOODS RECEIPT ADJUSTMENT
   Select GRN -> Enter correction (+/- quantities) -> [Approve]
   -> Signed correction movements (IN adds, OUT subtracts)
   -> Can cancel/uncancel active corrections
   -> PO receiving status recomputed

4. PURCHASE INVOICE (PI-xxxxx)
   Create standalone OR from approved PO
   -> [Approve] posts to GL:
      DR Inventory/Purchases (inventory_id from purchase_invoice_charts)
      DR Input Tax (tax_id)
      CR Accounts Payable (payable_id)
      CR Purchase Discounts (discount_id)
   -> Also writes ap_ledgers (supplier sub-ledger)
   -> Optional: Payment Voucher created for on-account payment

5. PURCHASE RETURN (PR-xxxxx)
   Select GRN line -> Enter return quantity -> [Approve]
   -> Stock moves OUT (product_ledgers: direction=OUT)
   -> NO GL posting (stock only)
   -> Requires sufficient saleable stock

6. PURCHASE ADJUSTMENT (PDN-xxxxx / PCN-xxxxx)
   Select posted invoice -> Create Debit Note or Credit Note
   -> [Approve] posts to GL via InvoiceLedgerPoster
   -> Debit Note: DR Expense/Asset, CR Accounts Payable
   -> Credit Note: DR Accounts Payable, CR Expense/Asset

7. SUPPLIER OUTSTANDING
   Report: Invoice totals - Payment totals = Balance
   Filters: outstanding / overdue / due soon
```

---

## Database Tables

### Core Purchase Tables

**`purchase_orders`** — Purchase order documents

| Column | Type | Notes |
|---|---|---|
| id | uuid | PK |
| company_id | uuid | FK to companies (supplier) |
| contact_id | uuid | FK to contacts |
| purchase_type | enum | bill / purchase |
| document_number | string | Auto-generated (PO prefix) |
| supplier_reference_number | string | Supplier's reference |
| supplier_sales_order_number | string | Supplier's SO number |
| date | date | PO date |
| expected_date | date | Expected delivery |
| credit_term_days | integer | Payment terms |
| due_date | date | Calculated due date |
| subtotal | decimal(12,2) | |
| tax_amount | decimal(12,2) | |
| total_amount | decimal(12,2) | |
| is_partial_received | boolean | Partial GRN received |
| is_received | boolean | Fully GRN received |
| notes | text | |

**`purchase_order_lines`** — Line items for POs

| Column | Type | Notes |
|---|---|---|
| purchase_order_id | uuid | FK |
| product_id | uuid | FK to products |
| acquisition_type | enum | STOCK / EXPENSE / FIXED_ASSET |
| debit_chart_id | string | Chart of accounts reference |
| quantity | integer | |
| unit_price | decimal(12,2) | |
| total_amount | decimal(12,2) | |

**`purchase_order_attachments`** — File uploads for POs

**`purchase_order_settings`** — Singleton config for default PO terms

### Purchase Invoice Tables

**`purchase_invoices`** — Invoice documents

| Column | Type | Notes |
|---|---|---|
| company_id | uuid | FK to companies |
| contact_id | uuid | FK to contacts |
| purchase_type | enum | bill / purchase |
| status | enum | PENDING / POSTED / CANCELLED |
| document_number | string | Auto-generated (PI prefix) |
| purchase_order_id | uuid | FK (nullable) |
| date | date | |
| due_date | date | |
| subtotal | decimal(12,2) | |
| total_amount | decimal(12,2) | |

**`purchase_invoice_lines`** — Line items with full pricing breakdown (quantity, unit_price, discount, tax, line_total)

**`purchase_invoice_charts`** — Configuration table mapping default accounts per company

| Column | Purpose |
|---|---|
| company_id | Company scope (null = global default) |
| payable_id | AP account (default: 2000) |
| inventory_id | Inventory/Purchases account (default: 1300) |
| tax_id | Input Tax account (default: 1350) |
| discount_id | Purchase Discounts account (default: 5000) |

### Purchase Adjustment Tables

**`purchase_adjustments`** — Debit/credit note documents

| Column | Type | Notes |
|---|---|---|
| company_id | uuid | FK to companies |
| subtype | enum | PURCHASE_DEBIT_NOTE / PURCHASE_CREDIT_NOTE |
| status | enum | PENDING / POSTED / CANCELLED |
| document_number | string | PDN / PCN prefix |

**`purchase_adjustment_lines`** — Line items with full pricing breakdown

### Shared Ledger Tables

| Table | Purpose |
|---|---|
| `product_ledgers` | Stock movements (GRNs, Returns, Adjustments) |
| `ledgers` | General ledger entries |
| `ap_ledgers` | Accounts payable sub-ledger |
| `payment_vouchers` | Payment records linked to invoices |
| `document_sequences` | Auto-numbering counters |

---

## Document Numbering

| Document Type | Prefix | LedgerSubType |
|---|---|---|
| Purchase Order | PO | N/A (not a ledger document) |
| Purchase Invoice | PI | `purchase_invoice` |
| Payment Voucher | PV | `payment_voucher` |
| Purchase Debit Note | PDN | `purchase_debit_note` |
| Purchase Credit Note | PCN | `purchase_credit_note` |
| Goods Receipt | GRN | N/A (stock movement) |
| Purchase Return | PR | N/A (stock movement) |

---

## Enums Reference

| Enum | Values | Used By |
|---|---|---|
| `PurchaseOrderType` | BILL, PURCHASE | PurchaseOrder, PurchaseInvoice |
| `LedgerStatus` | PENDING, CANCELLED, POSTED | PurchaseInvoice, PurchaseAdjustment |
| `AcquisitionType` | STOCK, EXPENSE, FIXED_ASSET | PurchaseOrderLine |
| `ProductMovementSource` | GOODS_RECEIPT, PURCHASE_RETURN | product_ledgers.source_type |
| `ProductMovementStatus` | PENDING, ACTIVE, CANCELLED | product_ledgers.status |
| `ProductMovementDirection` | IN, OUT | product_ledgers.direction |
| `GoodsReceiptCompletion` | COMPLETE, PARTIAL, NONE | GRN list filter |
| `GoodsReceiptLineState` | COMPLETE, PARTIAL, NONE | GRN line display |

---

## Posting Logic

### Purchase Invoice Approval

1. Validates that total debits equal total credits
2. Writes rows to `ap_ledgers` (Accounts Payable sub-ledger)
3. Writes rows to `ledgers` (general ledger):
   - DR Inventory/Purchases account (gross total)
   - DR Input Tax account (tax total)
   - CR Accounts Payable (net invoice total)
   - CR Purchase Discounts (discount total)
4. Posts any linked Payment Vouchers

### Purchase Adjustment Approval

Uses `InvoiceLedgerPoster` service. Validates debit=credit balance. Posts to general ledger.

### Purchase Returns

Do NOT post to GL. Only affect stock via `product_ledgers`. Financial corrections must be done via Purchase Adjustments (Credit Notes).

---

## Configuration

### `purchase_order_settings`

Singleton row. Default values: `default_credit_term_days` (30), `default_required_days`, `default_rfq_response_days`.

### `purchase_invoice_charts`

Maps default chart of accounts for purchase invoice posting per company. Seeded with: Payable=2000, Inventory=1300, Tax=1350, Discount=5000.

### `chart_settings` (system-wide)

Provides system-wide default accounts: `cogs_chart_uuid`, `vendor_chart_uuid`, `input_tax_chart_uuid`, `bank_chart_uuid`.

### `document_sequences`

Auto-incrementing counters for document number generation. One row per document type.
