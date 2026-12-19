# API Endpoint Reference: ResourceHub

Base URL: `https://esthernagawa.pythonanywhere.com/api`
All paths end with a trailing slash. All except the public auth ones need `Authorization: Bearer <token>`.

**Tags**
- **NEW**: needed by the new front-end code. Build it.
- **CHANGE**: an existing feature whose behaviour or fields must change.
- **CHECK**: the front end calls it. Confirm it exists and works.

The backend code has not been reviewed, so CHECK items may or may not already exist.

---

## 1. Files to update

### Front end

| File | What to update |
|---|---|
| `index.html` | Idle sign-out, transfers, requests, incidents, multi-item dispatch, QR, extra fields, status labels, maintenance, verification, receipts |
| `auth.html` | Clear old data at login, show why the user was signed out |
| `apis.md` | This file |

### Backend (assumes Django; file names may differ in your project)

| File | What to update |
|---|---|
| `models.py` | New fields and models (section 2) |
| `migrations/` | Run `makemigrations` and `migrate` |
| `serializers.py` | Expose new fields; make protected fields read-only |
| `views.py` | New actions and rules |
| `urls.py` | New routes |
| `permissions.py` | Role and facility checks |
| `settings.py` | Short token lifetime, token revocation, media storage for uploads |
| `management/commands/check_transfers.py` (new) | Daily overdue-transfer alerts |

---

## 2. Data model changes

| Model | Fields |
|---|---|
| Movement | `status`, `item_type`, `item_id`, `qty`, `batch_ref`, `request`, `return_confirmed`, `signed_receipt`, who and when for each action |
| Asset, Component, Consumable, Accessory | `in_transit`, `custom_fields` (JSON) |
| Asset | `verified`, `verified_by_name`, `verified_at`; statuses `Lost`, `Stolen`, `Missing`, `Written-off` |
| TransferRequest (new) | `requesting_facility`, `source_facility`, `item`, `qty`, `reason`, `status`, `remarks` |
| Incident (new) | `asset`, `type`, `date`, `police_reference`, `description`, `status`, `remarks` |
| ActivityLog (new) | `actor`, `role`, `action`, `target`, `detail`, `timestamp` |
| RoleDefinition (new) | `name`, `scope`, `department`, `responsibilities` |
| MaintenanceTask, MaintenanceRequest | `asset_id` (link to Asset), `asset` (name) |

Set existing movements to `status = "completed"` in the migration.

---

## 3. Transfers

| Tag | Endpoint | Body / notes |
|---|---|---|
| CHANGE | `GET /movements/`, `GET /movements/:id/` | Return `status`, `return_confirmed`, `qty`, `batch_ref`, asset and facility IDs and names |
| CHANGE | `POST /movements/` | `item_type`, `item_id`, `asset`, `asset_name`, `qty`, `batch_ref`, `request`, `from_facility`, `to_facility`, `reason`, `transferred_by`, `date`, `notes`, `assigned_name`, `department`, `assigned_tel` |
| NEW | `POST /movements/:id/receive/` | `serial`, `condition`, `assigned_name`, `remarks` |
| NEW | `POST /movements/:id/dispute/` | `remarks` |
| NEW | `POST /movements/:id/reject/` | `remarks` |
| NEW | `POST /movements/:id/cancel/` | `remarks` |
| NEW | `POST /movements/:id/confirm-return/` | `remarks` |
| NEW | `POST /movements/:id/resolve/` | `outcome` (`received` or `rejected`), `remarks` |
| NEW | `POST /movements/:id/signed-receipt/` | Multipart, field `file` (image or PDF) |

**Statuses:** `in_transit`, `received`, `disputed`, `rejected`, `cancelled`, `completed` (old records).

**Rules**
- A new movement is `in_transit`. Ownership and stock do not change yet.
- Set `from_facility` from the item's server record, not from the request body.
- Ownership and stock change only on receipt, or on a dispute resolved as `received`.
- For partial quantities, reserve the quantity at the sender, then move it on receipt.
- An item (or reserved quantity) in transit cannot be dispatched again.
- The dispatcher cannot receive the same transfer.
- On receipt, reject a serial or engraving number that does not match.
- On cancel, or confirmed return, release the item at the sender.
- A Stores Person needs an approved `request`, unless `reason` is `Emergency Transfer`.

---

## 4. Transfer requests

| Tag | Endpoint | Body / notes |
|---|---|---|
| NEW | `GET /transfer-requests/` | Return `id`, `item`, `qty`, `reason`, `status`, both facility IDs, `requesting_facility_name`, `source_facility_name` |
| NEW | `POST /transfer-requests/` | `source_facility`, `item`, `qty`, `reason`; `requesting_facility` from Admins only |
| NEW | `POST /transfer-requests/:id/approve/` | `remarks` |
| NEW | `POST /transfer-requests/:id/decline/` | `remarks` |

Statuses: `pending`, `approved`, `declined`, `dispatched`. Set `dispatched` when a movement uses the request. A multi-item batch can share one request.

---

## 5. Lost and stolen

| Tag | Endpoint | Body / notes |
|---|---|---|
| NEW | `GET /incidents/` | Return `asset_name` and all incident fields |
| NEW | `POST /incidents/` | `asset`, `type`, `date`, `police_reference`, `description` |
| NEW | `POST /incidents/:id/approve/` | `remarks`; sets the asset status to the incident type |
| NEW | `POST /incidents/:id/decline/` | `remarks` |
| NEW | `POST /incidents/:id/write-off/` | `remarks`; Admin only |
| NEW | `POST /incidents/:id/recover/` | `remarks`; restores the asset |

Police reference is required for `Stolen`.

---

## 6. Inventory and verification

`{type}` = `assets`, `components`, `consumables`, `accessories`

| Tag | Endpoint | Notes |
|---|---|---|
| CHANGE | `GET /{type}/`, `GET /{type}/:id/` | Return `in_transit`, `custom_fields` |
| CHANGE | `POST /{type}/` | Accept `custom_fields`, `subcategory`, `device_type` |
| CHANGE | `PUT /{type}/:id/` | Block facility changes and edits to in-transit items; block setting or clearing lost statuses |
| CHECK | `DELETE /{type}/:id/` | Block while in transit |
| NEW | `POST /assets/:id/verify/` | `outcome` (`found` or `not_found`), `remarks`; server records user and time |
| CHECK | `GET /assets/?verified=true` or `false`, `?serial=` | Used by Verify Assets |

---

## 7. Maintenance

| Tag | Endpoint |
|---|---|
| CHANGE | `GET`, `POST /maintenance/scheduled/`; `PUT`, `DELETE /maintenance/scheduled/:id/` |
| CHANGE | `GET`, `POST /maintenance/requests/`; `PUT`, `PATCH`, `DELETE /maintenance/requests/:id/` |
| CHECK | `GET /maintenance/history/` |

Accept and return `asset_id` and `asset`.

---

## 8. Activity log and roles

| Tag | Endpoint | Body / notes |
|---|---|---|
| NEW | `GET /activity-log/` | `actor`, `role`, `action`, `target`, `detail`, `timestamp` |
| NEW | `POST /activity-log/` | `action`, `target`, `detail`; server sets user and time |
| NEW | `GET /role-definitions/` | `{ "roles": [...] }` |
| NEW | `PUT /role-definitions/` | `{ "roles": [...] }`; Admin and System Manager only |

Role definitions describe responsibilities. They do not replace server permission checks.

---

## 9. Authentication and session

| Tag | Endpoint |
|---|---|
| CHECK | `POST /auth/login/`, `/auth/verify/`, `/auth/forgot-password/`, `/auth/reset-password/`, `/auth/change-password/` |
| CHECK | `POST /auth/refresh/` (listed in `auth.html`, not yet called) |
| NEW (recommended) | `POST /auth/logout/` to revoke the refresh token. The front-end code does not call it yet. |

- Active accounts with a valid password can sign in without email verification.
- Use a short access token lifetime. The 15-minute idle timer is browser-only.

---

## 10. Other existing endpoints (CHECK)

| Area | Endpoints |
|---|---|
| Dashboard | `GET /dashboard/` |
| Analysis | `GET /analysis/overview/`, `/analysis/utilization/`, `/analysis/depreciation/` |
| Facilities | `GET`, `POST /Facilities/`; `GET`, `PUT`, `DELETE /Facilities/:id/` |
| Destinations | `GET /Facilities/?purpose=dispatch` (**CHANGE**: also allow In-Charges; return ID and name only) |
| Users | `GET /users/`; `PUT`, `DELETE /users/:id/` |
| Invitations | `GET`, `POST /invitations/`; `DELETE /invitations/:id/`; `POST /invitations/:id/resend/` |
| Profile | `GET`, `PATCH /profile/` |
| Alerts | `GET /alerts/`; `PATCH /alerts/:id/`; `POST /alerts/mark_all_read/` |
| Categories | `GET`, `POST /categories/`; `PUT`, `DELETE /categories/:id/` |
| Sub categories | `GET`, `POST /categories/:id/subcategories/`; `PUT`, `DELETE .../:subId/` |
| Device types | `GET`, `POST /categories/:id/subtypes/`; `PUT`, `DELETE .../:typeId/` |
| Shared lists | `GET`, `POST`, `PUT`, `DELETE` on `/custom-fields/`, `/status-labels/`, `/asset-models/`, `/manufacturers/`, `/suppliers/`, `/departments/`, `/locations/`, `/companies/`, `/depreciation-methods/` |
| Settings | `GET`, `PUT /settings/general/`, `/settings/notifications/`; `GET /settings/backup-status/` |

---

## 11. Permissions (enforce on the server)

| Action | Allowed |
|---|---|
| Dispatch, cancel | Sending Stores Person, Admin, System Manager |
| Receive, reject, dispute, confirm return | Stores Person or In-Charge at the relevant facility, Admin, System Manager |
| Resolve dispute, write off, recover | Admin, System Manager |
| Create transfer request | Stores Person, Facility In-Charge, Admin, System Manager |
| Approve or decline request | Source Facility In-Charge, Admin, System Manager |
| Report incident | Users who can see the asset |
| Approve or decline incident | Facility In-Charge, Admin, System Manager |

- Scope every read and write to the user's facility unless they are Admin or System Manager. This includes transfer requests, incidents and the activity log.
- Never trust a facility ID or user name sent by the browser.
- Only Admin and System Manager manage facilities and system-wide settings. Facility In-Charges may manage their own departments and invite Department In-Charges, Stores Persons and Viewers.
- Hash invitation passwords. Never return or log them.

---

## 12. Alerts and scheduled job

- Create alerts on dispatch, dispute, rejection, new request and new incident.
- `check_transfers` runs daily: after 3 days in transit alert the receiver; after 7 days alert the sender and Admin. Do not create duplicates.

---

## 13. Build order

1. Models and migrations.
2. Transfers and facility-change blocking.
3. Requests, incidents and verification.
4. Activity log, roles, uploads and alerts.
5. Test on a copy, then deploy the backend **before** the new front end.