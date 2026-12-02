# API Endpoint Reference

This file documents the recommended backend endpoints for the Resource Management system.

## Dashboard
- `GET /api/dashboard`

## Authentication
- `POST /api/auth/login`
- `POST /api/auth/register`
- `POST /api/auth/verify`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`

Password login must succeed for an active account with a valid password even when its email is not verified. Email verification must not be a prerequisite for issuing login tokens; accounts without a password still need to set one through the invitation or password-setup flow.

## Inventory
- `GET /api/inventory?subtype=assets`

## Categories
- `GET /api/categories/` — List top-level categories.
- `GET /api/categories/:categoryId/subcategories/` — List subcategories belonging to a category.
- `POST /api/categories/:categoryId/subcategories/` — Create a subcategory with a `{ "name": "..." }` body.
- `PUT /api/categories/:categoryId/subcategories/:id/` — Update a subcategory, using a `{ "name": "..." }` body.
- `DELETE /api/categories/:categoryId/subcategories/:id/` — Delete a subcategory.
- `GET /api/categories/:categoryId/subtypes/` — List device types belonging to a category.
- `POST /api/categories/:categoryId/subtypes/` — Create a device type under a category. Include its parent subcategory ID in the `subcategory` field.
- `PUT /api/categories/:categoryId/subtypes/:id/` and `DELETE /api/categories/:categoryId/subtypes/:id/` — Update or delete a device type.

Role definitions currently have no backend CRUD endpoint and are stored in the browser only. The `/api/invitations/` and `/api/users/:id/` endpoints receive role assignments, but server persistence and permission enforcement must be verified in the backend.

The invitation form sends the administrator-assigned initial password as `password` in `POST /api/invitations/`. The backend must hash it before storage and must never return or log the plaintext value. Invitation emails should provide a login URL; users can also open the login page directly.

## Assets
- `GET /api/assets?category={category}&subtype={subtype}&page={page}`
- `POST /api/assets`
- `PUT /api/assets/:id`
- `DELETE /api/assets/:id`

## Accessories
- `GET /api/accessories?category={category}&page={page}`

## Components
- `GET /api/components?category={category}&page={page}`

## Consumables
- `GET /api/consumables?category={category}&page={page}`

## Verification
- `GET /api/verify?page={page}`
- `POST /api/verify`

## Facilities
- `GET /api/Facilities`

## Role permissions
- Administrators and System Managers can manage system-wide facilities, users, settings, inventory, maintenance, and dispatch.
- Facility In-Charges can view and manage their assigned facility's inventory, departments, users, tracking, and maintenance. They may invite Department In-Charges, Stores Persons, and Viewers into their own facility, and export data within that facility scope. They can view shared reference settings but cannot change system-wide configuration or manage facility records.
- Department In-Charges can view facility-scoped records and submit maintenance requests. They cannot manage inventory, users, departments, facilities, or shared settings.
- Stores Persons can add, edit, and import facility-scoped inventory, update tracking, and dispatch assets from their assigned facility to another facility. They cannot delete inventory or manage users, departments, facilities, maintenance schedules, or shared settings.
- Viewers have read-only access to their assigned facility, except that they may submit maintenance requests.
- Facility users can save personal notification preferences in their browser. This preference storage is not a shared account setting.

## Facility-scoped access
- Administrators and System Managers (including General System Manager) may access system-wide data.
- For every other role, derive the permitted facility from the authenticated user's server-side profile, which must expose a facility ID as `facility_id` or `facility.id`. Scope asset, component, consumable, accessory, movement, maintenance, alert, user-directory, dashboard, and analysis reads to that facility.
- Enforce this scope on the server for collection, detail, export, and write endpoints. Treat a client-supplied `facility` query parameter as a filter only; never use it to grant access. Reject requests for another facility and force newly created records to the authenticated user's permitted facility.
- Return facility identifiers on scoped inventory, movement, maintenance, alert, user, invitation, and department records so the frontend can apply its display-level scope as a defense in depth.
- Only Administrators/System Managers may invite system-level roles or choose any facility. A General Facility In-Charge may invite only Department In-Charge, Stores Person, or Viewer users into their own assigned facility; enforce inviter role, allowed invitee roles, and facility assignment server-side.
- Stores Person/Stores Personnel may dispatch assets only from their assigned facility and must choose a different facility as the destination. They must not dispatch assets belonging to another source facility or transfer an asset back to their own facility. Enforce source ownership and destination validity on the server.
- For dispatch-capable Stores Personnel, `GET /api/Facilities/?purpose=dispatch` used to populate destination choices must be authorized and return only facility identifiers/names needed for dispatch. It does not grant access to facility records or the Facilities management section.

The frontend adds `?facility=<assigned facility id>` to facility-owned reads, filters returned records before rendering, and fails closed when a scoped user has no assigned facility. Server-side authorization is required; client-side filtering alone is not an access-control boundary.

## Alerts
- `GET /api/alerts/?page_size=100` — Return alerts for the authenticated user as a list or paginated `results` list. Each alert should include an `id`, title/message, creation time, severity/type, and read/resolved state.
- `POST /api/alerts/` — Create an alert for its intended recipient(s). The backend must create alert records when configured events occur; polling the endpoint cannot create alerts by itself.
- `POST /api/alerts/mark_all_read/` — Mark the authenticated user's alerts as read.
- `PATCH /api/alerts/:id/` — Update an alert, including `{ "resolved": true }`.

The frontend checks for new alerts on startup, when the notification menu opens, when the tab becomes visible, and every 30 seconds while the app is open. Desktop notifications require the user to enable browser permission from the notification menu. Email delivery and generating alerts for events must be implemented by the backend.

## Settings
- `GET /api/settings/categories`
- `GET /api/settings/device-types`
- `GET /api/settings/users`
- `GET /api/settings/suppliers`
- `PUT /api/settings/:section`

## Invitations
- `POST /api/invitations/` — Create a pending invitation, generate a secure activation link, and email it to the address in the `email` field. The backend must send through a verified, server-configured sender address (never a client-supplied `From` value) and return `email_sent: true` only when the mail provider accepts the message.
- `POST /api/invitations/:id/resend/` — Resend the invitation link to the email address associated with the invitation and return the email delivery-acceptance status.
- Invitees must activate the account and set a password from the secure link before signing in. The backend must store the login identifier consistently with the login endpoint (the frontend submits the email as `username`).

## Account Settings
- `GET /api/account-settings`
- `PUT /api/account-settings`

## Profile
- `GET /api/profile`
- `PUT /api/profile`

## Security
- `GET /api/security`
- `PUT /api/security`

## Maintenance
- `GET /api/maintenance/overview`
- `GET /api/maintenance/scheduled`
- `GET /api/maintenance/history`
- `GET /api/maintenance/requests`
- `POST /api/maintenance/requests`

## Analysis
- `GET /api/analysis/overview`
- `GET /api/analysis/utilization`
- `GET /api/analysis/depreciation`
- `GET /api/analysis/reports`
