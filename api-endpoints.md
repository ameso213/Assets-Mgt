# Backend updates for ResourceHub

Base URL: `https://esthernagawa.pythonanywhere.com/api`
All paths end with a trailing slash. All except the public auth ones need `Authorization: Bearer <token>`.

**Tags**
- **NEW**: the front end calls it. Build it.
- **CHANGE**: it exists, but behaviour or fields must change.
- **CHECK**: the front end calls it. Confirm it exists and works.
- **DONE?**: you said this is finished. Confirm it against the front end.

This replaces the earlier `apis.md`. Two things changed from that version:
1. A Stores Person does **not** need an approved request to dispatch. Facilities are sometimes sent assets without asking.
2. Roles live at `/api/roles/`, not `/role-definitions/`.

---

## Files to update

### Front end

| File | What changed |
|---|---|
| `index.html` | 10-minute idle sign-out with one message, transfers, requests, incidents, service requests, multi-item dispatch, QR, extra fields, status labels, maintenance, verification, receipts, notification settings, working CSV, Excel and PDF exports, backups, facility users no longer see "All Facilities", responsive layout |
| `auth.html` | Clears old data at login, shows "signed out after 10 minutes of inactivity" once for 5 seconds, then redirects cleanly |
| `apis.md` | This file |

### Backend (assumes Django; file names may differ in your project)

| File | What to update |
|---|---|
| `models.py` | New fields and models (section 3) |
| `migrations/` | Run `makemigrations` and `migrate` |
| `serializers.py` | Expose new fields; make protected fields read-only |
| `views.py` | New actions and rules (transfers, incidents, service requests, verify, backup, test email) |
| `urls.py` | New routes |
| `permissions.py` | Role and facility checks |
| `settings.py` | Short token lifetime, token revocation, media storage for uploads, email settings (`EMAIL_HOST` and the others) |
| `management/commands/check_transfers.py` (new) | Daily overdue-transfer alerts |
| `management/commands/run_backup.py` (new) | Daily backup when `autoBackup` is on |

---

## 1. Quick checklist (what to build first)

1. Transfers (two-step), statuses, receive, dispute, reject, cancel, return, signed receipt (section 4)
2. Transfer requests, optional (section 5)
3. Lost and stolen incidents (section 6)
4. Asset verification, custom fields, in-transit blocking (section 7)
5. Service requests (section 8)
6. Settings: notifications, test email, email sending, backups (section 9)
7. Roles, profile `responsibilities`, users `role`, shared departments, error messages (section 10)
8. Activity log, alerts and the daily job (section 11)

---

## 2. Rules the server must enforce

- Scope every read and write to the user's facility, unless they are an Administrator or System Manager.
- Never trust a facility ID or user name sent by the browser. Use the signed-in user.
- Hide other facilities' records. The browser hides them too, but only the server is secure.
- Return errors as JSON: `{"detail": "readable message"}`. The front end shows this text to the user.
- Support `?page_size=9999` on `/assets/`, `/movements/` and similar lists. Exports and alerts use it.

---

## 3. Data model changes

| Model | Fields |
|---|---|
| Movement | `status`, `item_type`, `item_id`, `qty`, `batch_ref`, `request` (optional), `return_confirmed`, `signed_receipt`, who and when for each action |
| Asset, Component, Consumable, Accessory | `in_transit`, `custom_fields` (JSON), `created_at`, `facility_name` |
| Asset | `verified`, `verified_by_name`, `verified_at`, `warranty_expiry`; statuses `Lost`, `Stolen`, `Missing`, `Written-off` |
| TransferRequest (new) | `requesting_facility`, `source_facility`, `item`, `qty`, `reason`, `status`, `remarks` |
| Incident (new) | `asset`, `type`, `date`, `police_reference`, `description`, `status`, `remarks` |
| ServiceRequest (new) | see section 8 |
| ActivityLog (new) | `actor`, `role`, `action`, `target`, `detail`, `timestamp` |
| Role (new or confirmed) | `name`, `scope`, `department`, `responsibilities` |
| MaintenanceTask, MaintenanceRequest | `asset_id` (link to Asset), `asset` (name) |
| Settings | `autoBackup`, `emailNotifications`, `maintenanceDue`, `newAssetAdded`, `FacilityMovement`, `alertEmail` |
| Department, Location | `facility` may be empty (a shared record) |

Set existing movements to `status = "completed"` in the migration. Run `makemigrations` and `migrate`.

---

## 4. Transfers

| Tag | Endpoint | Body / notes |
|---|---|---|
| CHANGE | `GET /movements/`, `GET /movements/:id/` | Return `status`, `return_confirmed`, `qty`, `batch_ref`, asset and facility IDs and names |
| CHANGE | `POST /movements/` | `item_type`, `item_id`, `asset`, `asset_name`, `qty`, `batch_ref`, `request` (optional), `from_facility`, `to_facility`, `reason`, `transferred_by`, `date`, `notes`, `assigned_name`, `department`, `assigned_tel` |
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
- **A dispatch does not need a transfer request.** Accept `request` as optional. Do not reject a dispatch without one.
- Set `from_facility` from the item's server record, not from the request body.
- Ownership and stock change only on receipt, or on a dispute resolved as `received`.
- For partial quantities, reserve the quantity at the sender, then move it on receipt.
- An item (or reserved quantity) in transit cannot be dispatched again.
- The dispatcher cannot receive the same transfer.
- On receipt, reject a serial or engraving number that does not match.
- On cancel, or confirmed return, release the item at the sender.

---

## 5. Transfer requests (optional for dispatch)

| Tag | Endpoint | Body / notes |
|---|---|---|
| NEW | `GET /transfer-requests/` | `id`, `item`, `qty`, `reason`, `status`, both facility IDs, `requesting_facility_name`, `source_facility_name`, `created_at` |
| NEW | `POST /transfer-requests/` | `source_facility`, `item`, `qty`, `reason`; `requesting_facility` from Admins only |
| NEW | `POST /transfer-requests/:id/approve/` | `remarks` |
| NEW | `POST /transfer-requests/:id/decline/` | `remarks` |

Statuses: `pending`, `approved`, `declined`, `dispatched`. Set `dispatched` when a movement links to the request. A batch can share one request.

---

## 6. Lost and stolen

| Tag | Endpoint | Body / notes |
|---|---|---|
| NEW | `GET /incidents/` | all fields and `asset_name` |
| NEW | `POST /incidents/` | `asset`, `type`, `date`, `police_reference`, `description` |
| NEW | `POST /incidents/:id/approve/` | `remarks`; sets the asset status to the incident type |
| NEW | `POST /incidents/:id/decline/` | `remarks` |
| NEW | `POST /incidents/:id/write-off/` | `remarks`; Admin only |
| NEW | `POST /incidents/:id/recover/` | `remarks`; restores the asset |

Police reference is required for `Stolen`.

---

## 7. Inventory and verification

`{type}` = `assets`, `components`, `consumables`, `accessories`

| Tag | Endpoint | Notes |
|---|---|---|
| CHANGE | `GET /{type}/`, `GET /{type}/:id/` | Return `in_transit`, `custom_fields`, `created_at`, `facility_name`, `warranty_expiry` |
| CHANGE | `POST /{type}/` | Accept `custom_fields`, `subcategory`, `device_type` |
| CHANGE | `PUT /{type}/:id/` | Block facility changes and edits to in-transit items; block setting or clearing lost statuses |
| CHECK | `DELETE /{type}/:id/` | Block while in transit |
| NEW | `POST /assets/:id/verify/` | `outcome` (`found` or `not_found`), `remarks`; the server records user and time |
| CHECK | `GET /assets/?verified=`, `?serial=`, `?subtype=` | Used by Verify Assets and filters |

---

## 8. Service requests (new)

For help or approval: delete a user, change access, reset a password, add or change a department or location, fix a record, report a transfer problem.

| Tag | Endpoint | Body / notes |
|---|---|---|
| NEW | `GET /service-requests/` | See fields below |
| NEW | `POST /service-requests/` | `type`, `subject`, `related`, `priority`, `description` |
| NEW | `POST /service-requests/:id/approve/` | `remarks` |
| NEW | `POST /service-requests/:id/reject/` | `remarks` (required) |
| NEW | `POST /service-requests/:id/escalate/` | `remarks`; In-Charge sends it to Admin |
| NEW | `POST /service-requests/:id/complete/` | `remarks` |
| NEW | `POST /service-requests/:id/cancel/` | `remarks`; the requester only |

**Fields returned:** `id`, `type`, `subject`, `related`, `priority`, `description`, `status`, `requested_by_name`, `requested_by_email`, `requested_by_role`, `facility_name`, `created_at`, `responded_at`, `remarks`, `reviewed_by_name`, `history` (list of `{action, by, role, at, remarks}`).

**Types:** `user_deletion`, `user_access`, `password_reset`, `department`, `location`, `inventory_fix`, `transfer_issue`, `other`.
**Priority:** `Low`, `Medium`, `High`, `Urgent`.
**Statuses:** `open`, `escalated`, `approved`, `rejected`, `completed`, `cancelled`.

**Rules**
- Requests from a user go to their Facility In-Charge. Requests from a Facility In-Charge go to the Administrators.
- A Facility In-Charge can approve or reject `open` requests from non-leads at their own facility, or escalate them.
- Administrators and System Managers can approve or reject `open` and `escalated` requests.
- Nobody reviews their own request. The requester can cancel it while it is `open`.
- Approving only records the decision. The reviewer then makes the change and marks the request `complete`.
- Users see their own requests. In-Charges also see requests from their facility. Admins see all.
- Add every step to `history`.

---

## 9. Settings, notifications, email and backups

| Tag | Endpoint | Notes |
|---|---|---|
| CHECK | `GET`, `PUT /settings/general/` | Add `autoBackup` (boolean) to the saved fields |
| CHECK | `GET`, `PUT /settings/notifications/` | `emailNotifications`, `maintenanceDue`, `newAssetAdded`, `FacilityMovement`, `alertEmail` |
| NEW | `POST /settings/notifications/test/` | Body `{"email": "..."}`. Send a test email and return `200`. Return `{"detail": "..."}` with an error code if it cannot send. |
| CHECK | `GET /settings/backup-status/` | Return `lastBackupAt`, `sizeBytes`, `autoBackup` |
| NEW | `POST /settings/backup/` | Run a backup now. Return `200` when finished, or `{"detail": "..."}` on failure |

**Email sending (the front end cannot send email; the server must)**
- Configure Django email (`EMAIL_HOST`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `DEFAULT_FROM_EMAIL`).
- When `emailNotifications` is on and `alertEmail` is set, email that address for:
  - `maintenanceDue`: a scheduled task passes its date.
  - `newAssetAdded`: a new asset is registered.
  - `FacilityMovement`: a transfer is sent, received, disputed or rejected.
- Do not send duplicates.

**Auto backup:** if `autoBackup` is on, run a daily database backup (a scheduled job). Update the status that `backup-status` returns.

---

## 10. Roles, users, profile, departments

| Tag | Endpoint | Notes |
|---|---|---|
| DONE? | `GET`, `POST /roles/`; `PUT`, `DELETE /roles/:id/` | Fields `name`, `scope`, `department`, `responsibilities` |
| DONE? | `GET /users/` | Return each user's `role` (name) |
| DONE? | `GET /profile/` | Return `role`, `facility`, `facility_name`, and `responsibilities` (list of keys) |
| DONE? | `GET /departments/` | Include departments with no facility; do not hide them from facility users |
| DONE? | `POST /invitations/` | Accept the role by name; return readable errors, such as "A user with this email already exists." |
| CHANGE | `GET /profile/` | `role` must be the role name as text. Do not give Stores Persons or In-Charges `is_staff` or `is_superuser`. |
| CHANGE | `POST /locations/`, `PUT /locations/:id/` | Facility In-Charges may add and edit locations in their own facility. A location with no facility is shared and read-only for them. |

**Responsibility keys the front end checks:** `view_records`, `manage_department_users`, `manage_departments`, `manage_inventory`, `manage_stock`, `manage_tracking`, `dispatch_assets`, `manage_maintenance`, `submit_maintenance_requests`, `request_user_deletion`, `approve_user_deletion`.

Responsibilities do not replace server permission checks. Check them on every request.

**Who may do what**

| Action | Allowed |
|---|---|
| Dispatch, cancel | Sending Stores Person, Admin, System Manager |
| Receive, reject, dispute, confirm return | Stores Person or In-Charge at the relevant facility, Admin, System Manager |
| Resolve dispute, write off, recover | Admin, System Manager |
| Create transfer request | Stores Person, Facility In-Charge, Admin, System Manager |
| Approve or decline transfer request | Source Facility In-Charge, Admin, System Manager |
| Report incident | Users who can see the asset |
| Approve or decline incident | Facility In-Charge, Admin, System Manager |
| Manage facilities and system-wide settings | Admin, System Manager |
| Manage own departments and invite Department In-Charges, Stores Persons, Viewers | Facility In-Charge |

---

## 11. Activity log, alerts, scheduled job

| Tag | Endpoint | Notes |
|---|---|---|
| NEW | `GET /activity-log/` | `actor`, `role`, `action`, `target`, `detail`, `timestamp`; scoped to the user's facility |
| NEW | `POST /activity-log/` | `action`, `target`, `detail`; the server sets user and time |
| CHECK | `GET /alerts/`, `PATCH /alerts/:id/`, `POST /alerts/mark_all_read/` | The app also builds its own alerts, so this may stay empty |

- Create alerts on dispatch, dispute, rejection, new incident and new service request.
- Daily job (`check_transfers`): after 3 days in transit alert the receiver; after 7 days alert the sender and Admin. No duplicates.

---

## 12. Authentication and session

| Tag | Endpoint |
|---|---|
| CHECK | `POST /auth/login/`, `/auth/verify/`, `/auth/forgot-password/`, `/auth/reset-password/`, `/auth/change-password/` |
| CHECK | `POST /auth/refresh/` |
| NEW (recommended) | `POST /auth/logout/` to revoke the refresh token |

- The browser signs users out after **10 minutes** without activity. Use a short access token lifetime too, so the server enforces it.
- Return `401` for an expired or missing token. The front end then signs the user out and shows "Your session expired."
- The login endpoint is `esthernagawa.pythonanywhere.com/api/auth/login/`. If it times out, check that the PythonAnywhere app is running and, on a free account, that its expiry has been extended.

---

## 13. Other existing endpoints (CHECK)

| Area | Endpoints |
|---|---|
| Dashboard | `GET /dashboard/` |
| Analysis | `GET /analysis/overview/`, `/analysis/utilization/`, `/analysis/depreciation/` |
| Facilities | `GET`, `POST /Facilities/`; `GET`, `PUT`, `DELETE /Facilities/:id/` |
| Destinations | `GET /Facilities/?purpose=dispatch`: also allow In-Charges and Stores Persons; return ID and name only |
| Users | `PUT`, `DELETE /users/:id/` |
| Invitations | `GET /invitations/`; `DELETE /invitations/:id/`; `POST /invitations/:id/resend/` |
| Categories | `GET`, `POST /categories/`; `PUT`, `DELETE /categories/:id/` |
| Sub categories | `GET`, `POST /categories/:id/subcategories/`; `PUT`, `DELETE .../:subId/` |
| Device types | `GET`, `POST /categories/:id/subtypes/`; `PUT`, `DELETE .../:typeId/` |
| Shared lists | `GET`, `POST`, `PUT`, `DELETE` on `/custom-fields/`, `/status-labels/`, `/asset-models/`, `/manufacturers/`, `/suppliers/`, `/departments/`, `/locations/`, `/companies/`, `/depreciation-methods/` |
| Maintenance | `GET`, `POST /maintenance/scheduled/`; `PUT`, `DELETE .../:id/`; `GET`, `POST /maintenance/requests/`; `PUT`, `PATCH`, `DELETE .../:id/`; `GET /maintenance/history/`. Accept and return `asset_id` and `asset`. |

---

## 14. Build and deploy order

1. Models and migrations.
2. Transfers and facility-change blocking.
3. Requests, incidents, verification and service requests.
4. Settings, email sending and backups.
5. Activity log, alerts, uploads and the daily jobs.
6. Test on a copy, then deploy the backend **before** the new front end.