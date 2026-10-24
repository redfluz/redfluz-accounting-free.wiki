# System Module

The System module manages the application's core configuration: user accounts, roles, and global settings. It is the administrative backbone of the entire application.

## Sidebar Location

**SYSTEM** folder with two groupings:
- **ACCESS CONTROL**: Role, User
- **CONFIGURATION**: Setting

## Pages

### Roles

| | |
|---|---|
| **Route** | `/roles` |
| **Route Name** | `system.roles.index` |
| **Controller** | `System\RoleController` |
| **Permissions** | read, add, update, remove |

Manages user roles. Each role defines what pages and actions a user can access.

**Default Roles** (seeded):
- **Super Admin** — Full access to everything
- **Manager** — Broad access with approval capabilities
- **Editor** — Can create and edit records
- **User** — Basic read and limited write access
- **Finance** — Focused on financial records and approvals

**CRUD Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /roles` | Shows all roles with permission summary |
| Create | `create()` | `GET /roles/create` | Role creation form |
| Store | `store()` | `POST /roles` | Save new role |
| View | `show()` | `GET /roles/{role}` | View role details and permissions |
| Edit | `edit()` | `GET /roles/{role}/edit` | Edit role form |
| Update | `update()` | `PUT /roles/{role}` | Save role changes |
| Delete | `destroy()` | `DELETE /roles/{role}` | Delete role (with safety checks) |

**Database Table**: `roles`

---

### Users

| | |
|---|---|
| **Route** | `/users` |
| **Route Name** | `system.users.index` |
| **Controller** | `System\UserController` |
| **Permissions** | read, add, update, remove |

Manages user accounts. Each user is assigned a role that determines their access level.

**CRUD Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| List | `index()` | `GET /users` | Shows all users with their roles |
| Create | `create()` | `GET /users/create` | User creation form |
| Store | `store()` | `POST /users` | Save new user |
| Edit | `edit()` | `GET /users/{user}/edit` | Edit user form |
| Update | `update()` | `PUT /users/{user}` | Save user changes |
| Delete | `destroy()` | `DELETE /users/{user}` | Delete user |

**Key Fields**:
- `name` — User's full name
- `email` — Login email (unique)
- `password` — Hashed password
- `role_id` — Foreign key to `roles` table

**Database Table**: `users`

---

### Settings

| | |
|---|---|
| **Route** | `/settings` |
| **Route Name** | `system.settings.index` |
| **Controller** | `System\SystemSettingController` |
| **Permissions** | read, update |

Global application settings. This is a singleton configuration page (not a CRUD list).

**Operations**:
| Action | Method | Route | Description |
|---|---|---|---|
| View/Edit | `index()` | `GET /settings` | Shows all settings in a form |
| Update | `update()` | `PUT /settings` | Save all settings |

**Key Settings**:
| Setting | Description |
|---|---|
| `company_name` | Business name shown across the application |
| `company_address` | Business address for documents |
| `currency_id` | Default currency (foreign key to `currencies` table) |
| `date_format` | Date display format (short = `d/m/Y`, long = `d/m/Y H:i:s`) |
| `financial_year_start` | Start month of the financial year |
| `tax_enabled` | Whether tax calculations are active |

**Database Table**: `settings`

## Database Tables

| Table | Purpose |
|---|---|
| `roles` | User role definitions |
| `users` | User accounts with role assignments |
| `settings` | Key-value application configuration |

## Related Modules

- **Menu Management** — Roles created here are used by the permission system to control sidebar access
- **Chart of Accounts** — Settings include the default currency used across all financial records
- **Finance** — Settings control tax and date format behaviour
