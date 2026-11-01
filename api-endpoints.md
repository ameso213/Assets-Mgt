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

## Inventory
- `GET /api/inventory?subtype=assets`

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

## Facility-scoped access
- Administrators and System Managers (including General System Manager) may access system-wide data.
- For every other role, derive the permitted facility from the authenticated user's server-side profile, which must expose a facility ID as `facility_id` or `facility.id`. Scope asset, component, consumable, accessory, movement, maintenance, alert, user-directory, dashboard, and analysis reads to that facility.
- Enforce this scope on the server for collection, detail, export, and write endpoints. Treat a client-supplied `facility` query parameter as a filter only; never use it to grant access. Reject requests for another facility and force newly created records to the authenticated user's permitted facility.
- Return facility identifiers on scoped inventory, movement, maintenance, alert, and user records so the frontend can apply its display-level scope as a defense in depth.
- Only Administrators/System Managers may invite system-level roles or choose any facility. A General Facility In-Charge may invite non-administrator users only into their own assigned facility; enforce inviter role, allowed invitee roles, and facility assignment server-side.
- Stores Person/Stores Personnel may dispatch assets only when the asset's current source facility matches their assigned facility. They may choose another facility as the destination, but must not dispatch assets from or to their own facility as a cross-facility transfer. Enforce source ownership and destination validity on the server.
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
- `POST /api/invitations/` — Create an invitation, generate a secure activation link, and email it to the address in the `email` field.
- `POST /api/invitations/:id/resend/` — Resend the invitation link to the email address associated with the invitation.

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
