# CRM Module

The CRM (Customer Relationship Management) module manages business relationships: companies (customers and suppliers), their contacts, addresses, and file attachments. It also provides outstanding balance tracking for both suppliers and customers.

## Sidebar Location

**CRM** folder with three groupings:
- **PARTIES**: Companies, Contacts
- **ACTIVITIES**: Files
- **OUTSTANDING**: Supplier Outstanding, Customer Outstanding

## Core Concepts

### Companies

Companies serve dual roles in the system:
- **Customers** — Companies that buy from you (appear on sales invoices, receipts, quotations)
- **Suppliers** — Companies that sell to you (appear on purchase orders, purchase invoices, payment vouchers)

A single company can be both a customer and a supplier. The `is_customer` and `is_supplier` boolean flags determine the role.

### Contacts

Contacts are individual people associated with a company. They appear as the point of contact on documents.

### Outstanding Tracking

The outstanding pages show unpaid balances:
- **Supplier Outstanding** — How much you owe suppliers (from approved purchase invoices minus payments)
- **Customer Outstanding** — How much customers owe you (from approved sales invoices minus receipts)

## Pages

### Companies

| | |
|---|---|
| **Route** | `/companies` |
| **Route Name** | `crm.companies.index` |
| **Controller** | `Crm\CompanyController` |
| **Permissions** | read, add, update, remove |

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /companies` | All companies with search |
| Create | `create()` | `GET /companies/create` | New company form |
| Store | `store()` | `POST /companies` | Save new company |
| View | `show()` | `GET /companies/{id}` | Company details with contacts, addresses, outstanding |
| Edit | `edit()` | `GET /companies/{id}/edit` | Edit company form |
| Update | `update()` | `PUT /companies/{id}` | Save changes |
| Delete | `destroy()` | `DELETE /companies/{id}` | Delete company |

**Key Fields**:
| Field | Description |
|---|---|
| `name` | Company name |
| `registration_no` | Business registration number |
| `tax_no` | Tax identification number |
| `phone` | Phone number |
| `email` | Email address |
| `is_customer` | Whether this company is a customer |
| `is_supplier` | Whether this company is a supplier |
| `address` | Street address |
| `postcode` | Postal code |
| `city` | City |
| `state` | State |
| `country` | Country |

---

### Contacts

| | |
|---|---|
| **Route** | `/contacts` |
| **Route Name** | `crm.contacts.index` |
| **Controller** | `Crm\ContactController` |
| **Permissions** | read, add, update, remove |

Individual people linked to companies. Used as the contact person on documents.

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Key Fields**:
| Field | Description |
|---|---|
| `name` | Contact person's name |
| `company_id` | FK to companies |
| `email` | Email address |
| `phone` | Phone number |
| `designation` | Job title/role |

---

### Company Addresses

| | |
|---|---|
| **Route** | `/company-addresses` |
| **Route Name** | `crm.company-addresses.index` |
| **Controller** | `Crm\CompanyAddressController` |
| **Permissions** | read, add, update, remove |

Multiple addresses per company. Can be created globally (list view) or scoped to a specific company.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /company-addresses` | All addresses |
| Create (global) | `create()` | `GET /company-addresses/create` | New address form |
| Store (global) | `store()` | `POST /company-addresses` | Save new address |
| Create (scoped) | `create()` | `GET /companies/{id}/addresses/create` | New address for specific company |
| Store (scoped) | `store()` | `POST /companies/{id}/addresses` | Save address for specific company |
| Edit | `edit()` | `GET /company-addresses/{id}/edit` | Edit address |
| Update | `update()` | `PUT /company-addresses/{id}` | Save changes |
| Delete | `destroy()` | `DELETE /company-addresses/{id}` | Delete address |

---

### Company Files

| | |
|---|---|
| **Route** | `/company-files` |
| **Route Name** | `crm.company-files.index` |
| **Controller** | `Crm\CompanyFileController` |
| **Permissions** | read, add, update, remove |

File attachments associated with companies (contracts, agreements, documents).

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /company-files` | All company files |
| Create | `create()` | `GET /company-files/create` | Upload new file |
| Store | `store()` | `POST /company-files` | Save file record |
| View | `show()` | `GET /company-files/{id}` | File details |
| Edit | `edit()` | `GET /company-files/{id}/edit` | Edit file metadata |
| Update | `update()` | `PUT /company-files/{id}` | Save changes |
| Delete | `destroy()` | `DELETE /company-files/{id}` | Delete file |
| Download | `downloadAttachment()` | `GET /company-files/{id}/attachment` | Download the file |

---

### Supplier Outstanding

| | |
|---|---|
| **Route** | `/supplier-outstanding` |
| **Route Name** | `purchase.supplier-outstanding.index` |
| **Controller** | `Purchase\SupplierOutstandingController` |
| **Permissions** | read |

Shows all unpaid supplier balances. Sourced from approved purchase invoices minus payments made (payment vouchers, supplier refunds).

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /supplier-outstanding` | All outstanding supplier balances |
| Export PDF | `exportPdf()` | `GET /supplier-outstanding/export-pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /supplier-outstanding/export-excel` | Download as Excel |

---

### Customer Outstanding

| | |
|---|---|
| **Route** | `/customer-outstanding` |
| **Route Name** | `sales.customer-outstanding.index` |
| **Controller** | `Sales\CustomerOutstandingController` |
| **Permissions** | read |

Shows all unpaid customer balances. Sourced from approved sales invoices minus payments received (receipts, customer refunds).

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /customer-outstanding` | All outstanding customer balances |
| Export PDF | `exportPdf()` | `GET /customer-outstanding/export-pdf` | Download as PDF |
| Export Excel | `exportExcel()` | `GET /customer-outstanding/export-excel` | Download as Excel |

## Database Tables

| Table | Purpose |
|---|---|
| `companies` | Company records (name, registration, contact info, is_customer, is_supplier) |
| `contacts` | Individual contacts linked to companies |
| `company_addresses` | Multiple addresses per company |
| `company_files` | File attachments for companies |
| `ar_ledgers` | Accounts receivable tracking per company/contact/currency |
| `ap_ledgers` | Accounts payable tracking per company/contact/currency |

## Related Modules

- **Sales** — Sales documents reference companies as customers and contacts as the person
- **Purchases** — Purchase documents reference companies as suppliers
- **Bank** — Receipts and payment vouchers are linked to companies
- **Inventory** — Products reference a default supplier company
