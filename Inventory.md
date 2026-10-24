# Inventory Module

The Inventory module manages the product catalogue: products, brands, product categories, and product types. It tracks stock movements through the product ledger system.

## Sidebar Location

**INVENTORY** folder with one grouping:
- **GROUP_PRODUCTS**: Brands, Products, Product Categories, Product Types

## Core Concepts

### Product Hierarchy

```
Brand (optional)
  └── Product
        ├── Category (e.g., "Electronics", "Furniture")
        └── Type (e.g., "Laptop", "Desk") — belongs to a Category
```

- **Brand** — Manufacturer or brand name (e.g., "Apple", "IKEA")
- **Product** — The actual item being bought/sold. Has a base price, cost, and optional tax/discount defaults.
- **Product Category** — High-level grouping (e.g., "Electronics")
- **Product Type** — Sub-classification within a category (e.g., "Laptops" under "Electronics")

### Stock Movements (Product Ledger)

Stock movements are tracked in the `product_ledgers` table. Every stock-in and stock-out creates a product ledger entry:

| Direction | Sources |
|---|---|
| **IN** | Purchase receipts (GRN), Sales returns |
| **OUT** | Sales invoices (delivery), Purchase returns |

Each entry records: product, quantity, direction (in/out), source document, stock location, and company.

### Stock Locations

Stock is tracked per location. In the free version, one stock location is available. Locations can be of type:
- **Warehouse** — A storage facility
- **Branch** — A retail or office branch

## Pages

### Products

| | |
|---|---|
| **Route** | `/products` |
| **Route Name** | `inventory.products.index` |
| **Controller** | `Inventory\ProductController` |
| **Permissions** | read, add, update, remove |

The main product catalogue. Each product can have attachments (images, spec sheets).

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /products` | All products with search and filters |
| Create | `create()` | `GET /products/create` | New product form |
| Store | `store()` | `POST /products` | Save new product |
| View | `show()` | `GET /products/{id}` | Product details with stock movements |
| Edit | `edit()` | `GET /products/{id}/edit` | Edit product form |
| Update | `update()` | `PUT /products/{id}` | Save changes |
| Delete | `destroy()` | `DELETE /products/{id}` | Delete product |
| Download Attachment | `downloadAttachment()` | `GET /products/{id}/attachments/{attachment}` | Download product attachment |

**Key Fields**:
| Field | Description |
|---|---|
| `name` | Product name |
| `sku` | Stock keeping unit (unique identifier) |
| `barcode` | Barcode value |
| `base_price` | Selling price |
| `cost_price` | Cost price (used for COGS calculation) |
| `brand_id` | FK to brands |
| `category_id` | FK to product categories |
| `type_id` | FK to product types |
| `supplier_id` | Default supplier (FK to companies) |
| `default_tax_id` | Default tax rate |
| `default_discount_id` | Default discount |
| `description` | Product description |

---

### Product Categories

| | |
|---|---|
| **Route** | `/product-categories` |
| **Route Name** | `inventory.product-categories.index` |
| **Controller** | `Inventory\ProductCategoryController` |
| **Permissions** | read, add, update, remove |

High-level product groupings. Categories can have multiple product types.

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Key Fields**: `name`, `description`

---

### Product Types

| | |
|---|---|
| **Route** | `/product-types` |
| **Route Name** | `inventory.product-types.index` |
| **Controller** | `Inventory\ProductTypeController` |
| **Permissions** | read, add, update, remove |

Sub-classifications within a category. Each type belongs to one category.

**Operations**: Full CRUD (index, create, store, edit, update, destroy)

**Key Fields**: `name`, `product_category_id`, `description`

---

### Brands

| | |
|---|---|
| **Route** | `/brands` |
| **Route Name** | `inventory.brands.index` |
| **Controller** | `Inventory\BrandController` |
| **Permissions** | read, add, update, remove |

Manufacturer or brand definitions. Products optionally reference a brand.

**Operations**: Full CRUD (index, create, store, show, edit, update, destroy)

**Key Fields**: `name`, `description`

## Database Tables

| Table | Purpose |
|---|---|
| `products` | Product catalogue (name, SKU, barcode, prices, relationships) |
| `product_categories` | High-level product groupings |
| `product_types` | Sub-classifications within categories |
| `brands` | Brand/manufacturer definitions |
| `product_ledgers` | Stock movement records (in/out, quantity, source, location) |
| `stock_locations` | Warehouse/branch definitions |
| `product_attachments` | File attachments for products |
| `goods_receipt_attachments` | File attachments for goods receipts |

## Related Modules

- **Purchases** — Goods receipts create stock-in movements; purchase returns create stock-out
- **Sales** — Sales invoices create stock-out movements (via `deductInventory`); sales returns create stock-in
- **Chart of Accounts** — Stock movements post against inventory, COGS, shortage, and surplus charts
- **CRM** — Products reference a default supplier (company)
