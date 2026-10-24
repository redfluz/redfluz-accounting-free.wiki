# Menu Management Module

The Menu Management module controls the application's dynamic sidebar navigation. It manages a 3-level hierarchy of folders, page groupings, and pages — and assigns role-based permissions to each level.

## Sidebar Location

**MENU** folder with one grouping:
- **PERMISSIONS**: Folder Permission, Page Permission, Page Grouping Permission

## How the Navigation Hierarchy Works

```
Folder (Level 1)
  e.g., "SALES", "PURCHASES", "FINANCE"
  │
  ├── Page Grouping (Level 2) — optional sub-header
  │     e.g., "ORDER FULFILLMENT", "SALES INVOICING"
  │     │
  │     ├── Page (Level 3) — actual menu item
  │     │     e.g., "SALES ORDERS", "DELIVERY ORDERS"
  │     │
  │     └── Page ...
  │
  └── Page (ungrouped) — pages not in any grouping
```

- **Folders** are the top-level sidebar sections (System, Menu, Chart of Accounts, Finance, Bank, Inventory, CRM, Purchases, Sales).
- **Page Groupings** are non-clickable sub-headers within a folder (SAP/Oracle style). They organise related pages visually.
- **Pages** are the actual clickable menu items. Each page maps to a named route (e.g., `sales.sales-orders.index`).

The entire structure is seeded by `MenuSeeder` and can be customised through the permission pages.

## Pages

### Folder Permissions

| | |
|---|---|
| **Route** | `/folder-permissions` |
| **Route Name** | `menu.folder-permissions.index` |
| **Controller** | `Menu\FolderPermissionController` |
| **Permissions** | read, add, update, remove |

Controls which roles can see each folder in the sidebar. If a role does not have folder-level read access, none of its pages are visible regardless of page-level permissions.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /folder-permissions` | Matrix view: roles vs folders |
| Update | `update()` | `PATCH /folder-permissions/{id}` | Toggle a single role-folder permission |
| Bulk Update | `bulkUpdate()` | `POST /folder-permissions/bulk-update` | Update multiple permissions at once |

**Database Table**: `folder_permissions`
| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `role_id` | FK → roles | The role |
| `folder_id` | FK → folders | The folder |
| `can_read` | boolean | Whether the role can see this folder |

---

### Page Permissions

| | |
|---|---|
| **Route** | `/page-permissions` |
| **Route Name** | `menu.page-permissions.index` |
| **Controller** | `Menu\PagePermissionController` |
| **Permissions** | read, add, update, remove |

Controls what actions each role can perform on each page. This is the most granular permission level.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /page-permissions` | Matrix view: roles vs pages with action columns |
| Update | `update()` | `PATCH /page-permissions/{id}` | Toggle a single permission cell |
| Bulk Update | `bulkUpdate()` | `POST /page-permissions/bulk-update` | Update multiple permissions at once |

**Database Table**: `page_permissions`
| Column | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `role_id` | FK → roles | The role |
| `page_id` | FK → pages | The page |
| `can_read` | boolean | Can view the page |
| `can_add` | boolean | Can create new records |
| `can_update` | boolean | Can edit existing records |
| `can_remove` | boolean | Can delete records |
| `can_approve` | boolean | Can approve/post documents |
| `can_cancel` | boolean | Can cancel posted documents |

---

### Page Grouping Permissions

| | |
|---|---|
| **Route** | `/page-grouping-permissions` |
| **Route Name** | `menu.page-grouping-permissions.index` |
| **Controller** | `Menu\PageGroupingPermissionController` |
| **Permissions** | read, add, update, remove |

Controls which roles can see each page grouping sub-header. Since groupings are visual labels (not clickable), this permission only controls visibility of the sub-header and its child pages.

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /page-grouping-permissions` | Matrix view: roles vs groupings |
| Update | `update()` | `PATCH /page-grouping-permissions/{id}` | Toggle a single role-grouping permission |
| Bulk Update | `bulkUpdate()` | `POST /page-grouping-permissions/bulk-update` | Update multiple permissions at once |

**Database Table**: `page_grouping_permissions`

## Database Tables

| Table | Purpose |
|---|---|
| `folders` | Top-level sidebar sections (name, icon) |
| `pages` | Menu items (name, route_name, icon, folder_id, page_grouping_id) |
| `page_groupings` | Sub-header labels within folders (name, icon, folder_id) |
| `folder_permissions` | Role ↔ folder read access |
| `page_permissions` | Role ↔ page action access (read/add/update/remove/approve/cancel) |
| `page_grouping_permissions` | Role ↔ grouping read access |

## Permission Resolution

When a user loads the sidebar, the system checks permissions in this order:

1. **Folder permission** — Can the user's role see this folder? (`can_read` on `folder_permissions`)
2. **Page grouping permission** — Can the user's role see this sub-header? (`can_read` on `page_grouping_permissions`)
3. **Page permission** — Can the user's role see this page? (`can_read` on `page_permissions`)

All three must pass for a page to appear. Action buttons (Edit, Delete, Approve, Cancel) are shown based on the individual `can_*` columns on `page_permissions`.

## Stale Page Pruning

The `MenuSeeder` automatically prunes pages whose routes no longer exist in the route table. This prevents dead links in the sidebar when code is updated.

## Related Modules

- **System** — Roles are created in the System module; Menu Management assigns permissions to those roles
- **All Modules** — Every module's sidebar visibility is controlled by this module
