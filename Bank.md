# Bank Module

The Bank module is the largest module in the system. It manages all money accounts (bank, cash, e-wallet), their ledgers, and transactional documents (receipts, payment vouchers, refunds, transfers, bank journals).

## Sidebar Location

**BANK** folder with five groupings:
- **BANKING**: Bank Accounts, Cash Accounts, E-Wallet Accounts, Cash Ledger, Bank Ledger, E-Wallet Ledger, Cash Transfers, Bank Transfers, Bank Journals
- **RECEIPTS**: Receipts, Cancelled Receipts, Receipts History
- **PAYMENT VOUCHERS**: Payment Vouchers, Cancelled Payment Vouchers, Payment Vouchers History
- **CUSTOMER REFUNDING**: Customer Refunds, Cancelled Customer Refunds, Customer Refunds History
- **SUPPLIER REFUNDING**: Supplier Refunds, Cancelled Supplier Refunds, Supplier Refunds History

## Core Concepts

### Money Account Types

The system supports three types of money accounts, unified by the `BankAccountKind` enum:

| Kind | Table | Purpose |
|---|---|---|
| **Bank** | `banks` | Money at a financial institution |
| **Cash** | `cash_accounts` | Physical cash held by the business (drawer, petty cash) |
| **E-Wallet** | `e_wallet_accounts` | Money in third-party wallets (Touch 'n Go, GrabPay, etc.) |

Each account is linked to a chart of accounts entry via `chart_id`. The chart settings define which charts are used for bank, cash, e-wallet, and cash-in-transit accounts.

### Money Ledgers

Each account type has its own ledger view showing all transactions affecting that account:

- **Cash Ledger** — All cash drawer movements (receipts in, payments out, transfers)
- **Bank Ledger** — All bank account movements (deposits, withdrawals, transfers, bank journals)
- **E-Wallet Ledger** — All e-wallet movements

The ledger format uses Debit/Credit columns (not Money In/Money Out) to match the general ledger format.

### Transfer Flow (Two-Step Deposit)

Cash deposits to a bank use a two-step process through a transit account:

```
Step 1: Cash Transfer     →  Cash Drawer  →  Cash in Transit
Step 2: Bank Transfer     →  Cash in Transit  →  Bank Account
```

This mirrors how real-world deposits work: the cashier hands over cash (cash transfer), then the bank credits the account (bank transfer). The transit account tracks money that has left the drawer but hasn't yet appeared in the bank.

### Document Lifecycle

All transactional documents follow the standard lifecycle:

```
Draft → Approved/Posted → (Optional) Cancelled
```

Posted documents create ledger entries. Cancelled documents reverse them.

## Pages

### Bank Accounts

| | |
|---|---|
| **Route** | `/banks` |
| **Route Name** | `bank.banks.index` |
| **Controller** | `Bank\BankController` |
| **Permissions** | read, add, update, remove |

Full CRUD for bank accounts. Each bank account is linked to a chart entry.

**Key Fields**: `name`, `account_number`, `bank_name`, `chart_id`, `kind` (bank/cash/e-wallet/crypto)

---

### Cash Accounts

| | |
|---|---|
| **Route** | `/cash-accounts` |
| **Route Name** | `bank.cash-accounts.index` |
| **Controller** | `Bank\CashAccountController` |
| **Permissions** | read |

Full CRUD for cash accounts (drawer, petty cash). Linked to a chart entry and optionally a stock location.

---

### E-Wallet Accounts

| | |
|---|---|
| **Route** | `/e-wallet-accounts` |
| **Route Name** | `bank.e-wallet-accounts.index` |
| **Controller** | `Bank\EWalletAccountController` |
| **Permissions** | read |

Full CRUD for e-wallet accounts. Each account is linked to an e-wallet provider.

### E-Wallet Providers

| | |
|---|---|
| **Route** | `/e-wallet-providers` |
| **Route Name** | `bank.e-wallet-providers.index` |
| **Controller** | `Bank\EWalletProviderController` |
| **Permissions** | read, add, update, remove |

Manages e-wallet provider definitions (e.g., Touch 'n Go, Boost, GrabPay). Providers are not hardcoded — new ones can be added as needed.

---

### Cash Ledger / Bank Ledger / E-Wallet Ledger

| | |
|---|---|
| **Routes** | `/cash-ledger`, `/bank-ledger`, `/e-wallet-ledger` |
| **Controllers** | `CashLedgerController`, `BankLedgerController`, `EWalletLedgerController` |
| **Permissions** | read |

Read-only ledger views showing all transactions for each account type. Format matches the general ledger: Debit/Credit columns, no running balance across mixed accounts.

---

### Cash Transfers

| | |
|---|---|
| **Route** | `/cash-transfers` |
| **Route Name** | `bank.cash-transfers.index` |
| **Controller** | `Bank\CashTransferController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Step 1 of the deposit flow: moves cash from the drawer to cash-in-transit.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /cash-transfers` | All cash transfers |
| Create | `create()` | `GET /cash-transfers/create` | New cash transfer form |
| Store | `store()` | `POST /cash-transfers` | Save new transfer |
| Edit | `edit()` | `GET /cash-transfers/{id}/edit` | Edit draft |
| Update | `update()` | `PUT /cash-transfers/{id}` | Save changes |
| Approve | `approve()` | `PATCH /cash-transfers/{id}/approve` | Post the transfer |
| Cancel | `cancel()` | `PATCH /cash-transfers/{id}/cancel` | Cancel posted transfer |
| Delete | `destroy()` | `DELETE /cash-transfers/{id}` | Delete draft |
| View | `show()` | `GET /cash-transfers/{id}` | View details |

---

### Bank Transfers

| | |
|---|---|
| **Route** | `/bank-transfers` |
| **Route Name** | `bank.bank-transfers.index` |
| **Controller** | `Bank\BankTransferController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Step 2 of the deposit flow: moves cash-in-transit to the bank account. Supports attachment upload (e.g., bank deposit slip).

**Operations**: Same as cash transfers, plus `downloadAttachment()` for the deposit slip.

---

### Bank Journals

| | |
|---|---|
| **Route** | `/bank-journals` |
| **Route Name** | `bank.bank-journals.index` |
| **Controller** | `Bank\BankJournalController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Manual adjustments to bank accounts. Used for opening balances, bank fees, interest, direct debits/credits, and other bank-initiated transactions.

**Operations**: Full lifecycle (create, edit, update, approve, cancel, restore, destroy, view)

---

### Receipts

| | |
|---|---|
| **Route** | `/receipts` |
| **Route Name** | `bank.receipts.index` |
| **Controller** | `Bank\ReceiptController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Official receipts for money received from customers. Receipts can be linked to outstanding sales invoices for payment allocation.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /receipts` | All draft/approved receipts |
| Create | `create()` | `GET /receipts/create` | New receipt form |
| Store | `store()` | `POST /receipts` | Save new receipt |
| Edit | `edit()` | `GET /receipts/{id}/edit` | Edit draft |
| Update | `update()` | `PUT /receipts/{id}` | Save changes |
| Approve | `approve()` | `PATCH /receipts/{id}/approve` | Post the receipt |
| Batch Approve | `batchApprove()` | `POST /receipts/batch-approve` | Approve multiple |
| Batch Cancel | `batchCancel()` | `POST /receipts/batch-cancel` | Cancel multiple |
| Invoice Options | `invoiceOptions()` | `GET /receipts/invoices` | AJAX: available invoices for allocation |
| View | `show()` | `GET /receipts/{id}` | View receipt details |
| Delete | `destroy()` | `DELETE /receipts/{id}` | Delete draft |

**Related Pages**: Cancelled Receipts (read-only), Receipts History (read-only with PDF/Excel export)

---

### Payment Vouchers

| | |
|---|---|
| **Route** | `/payment-vouchers` |
| **Route Name** | `bank.payment-vouchers.index` |
| **Controller** | `Bank\PaymentVoucherController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Payment vouchers for money paid to suppliers. Can be linked to outstanding purchase invoices for payment allocation.

**Operations**: Same pattern as receipts (create, edit, approve, batch approve/cancel, invoice options, view, destroy)

**Related Pages**: Cancelled Payment Vouchers (read-only), Payment Vouchers History (read-only with export)

---

### Customer Refunds

| | |
|---|---|
| **Route** | `/customer-refunds` |
| **Route Name** | `bank.customer-refunds.index` |
| **Controller** | `Bank\CustomerRefundController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Refunds issued to customers. Can be linked to sales invoices that are being refunded.

**Operations**: Same pattern as receipts (create, edit, approve, batch approve/cancel, invoice options, view, PDF)

**Related Pages**: Cancelled Customer Refunds (read-only), Customer Refunds History (read-only with export)

---

### Supplier Refunds

| | |
|---|---|
| **Route** | `/supplier-refunds` |
| **Route Name** | `bank.supplier-refunds.index` |
| **Controller** | `Bank\SupplierRefundController` |
| **Permissions** | read, add, update, remove, approve, cancel |

Refunds received from suppliers. Can be linked to purchase invoices.

**Operations**: Same pattern as customer refunds

**Related Pages**: Cancelled Supplier Refunds (read-only), Supplier Refunds History (read-only with export)

## Database Tables

| Table | Purpose |
|---|---|
| `banks` | Bank account definitions (name, account number, chart_id, kind) |
| `cash_accounts` | Cash account definitions (name, chart_id, stock_location_id) |
| `e_wallet_accounts` | E-wallet account definitions (name, chart_id, provider_id) |
| `e_wallet_providers` | E-wallet provider definitions (name, chart_id, is_active) |
| `transfers` | Cash and bank transfer records (source, destination, amount, status) |
| `bank_journals` | Bank journal entry headers |
| `receipts` | Receipt headers (document_number, company_id, date, status) |
| `receipt_lines` | Receipt line items (invoice allocation) |
| `receipt_charts` | Receipt posting lines (debit/credit chart mappings) |
| `payment_vouchers` | Payment voucher headers |
| `payment_voucher_lines` | Payment voucher line items |
| `payment_voucher_charts` | Payment voucher posting lines |
| `customer_refunds` | Customer refund headers |
| `customer_refund_lines` | Customer refund line items |
| `customer_refund_charts` | Customer refund posting lines |
| `supplier_refunds` | Supplier refund headers |
| `supplier_refund_lines` | Supplier refund line items |
| `supplier_refund_charts` | Supplier refund posting lines |

## Related Modules

- **Chart of Accounts** — All documents post against charts; chart settings define bank/cash/e-wallet/transit accounts
- **Finance** — Ledger entries from receipts, vouchers, and transfers appear in the general ledger
- **CRM** — Receipts and refunds are linked to companies (customers/suppliers)
- **Sales** — Receipts allocate against sales invoices; customer refunds reduce AR
- **Purchases** — Payment vouchers allocate against purchase invoices; supplier refunds reduce AP
