# TAILORPRO 360 — Backend API specification

**API version:** `v1`  
**Base path:** `/api/v1`  
**Primary protocol:** HTTPS REST with JSON  
**Database:** Supabase PostgreSQL  
**Authentication:** Supabase Auth access tokens  
**Timezone:** Asia/Kolkata  
**Currency:** INR (₹)  
**Default language:** Hindi (`hi-IN`)

This specification defines the application-facing API for TAILORPRO 360. Supabase Auth remains the identity provider. Tenant-owned application data is accessed through the versioned API and controlled database functions rather than through unrestricted client-side table access.

## 1. API architecture

### 1.1 Request flow

```text
Client PWA
  -> API gateway / Edge Function
  -> authentication and tenant context
  -> permission check
  -> request validation
  -> database transaction or query
  -> audit event where required
  -> typed JSON response
```

Read-heavy, simple resources may use Supabase PostgREST with the same RLS policies. All operations that create financial records, issue stock, finalize invoices, transition production quantities, invite members, or process offline mutations must use a transactional Edge Function endpoint.

### 1.2 Base URL and environments

| Environment | Base URL pattern |
|---|---|
| Local | `http://localhost:54321/functions/v1/api/v1` or local web proxy |
| Staging | `https://<staging-domain>/api/v1` |
| Production | `https://<production-domain>/api/v1` |

The public Supabase URL and publishable key may be used by the browser. The service-role key is never sent to clients and is used only inside trusted server-side functions.

### 1.3 Content types

Requests containing a body use:

```http
Content-Type: application/json
Accept: application/json
```

File uploads use a separate signed-upload flow. The API receives the resulting storage path or upload token and never accepts arbitrary public URLs for business documents.

### 1.4 Authentication header

```http
Authorization: Bearer <supabase-access-token>
X-Business-Id: <active-business-uuid>
X-Request-Id: <client-generated-uuid>
Accept-Language: hi-IN
```

`X-Business-Id` is required for tenant-scoped requests. The API verifies that the authenticated user is an active member of that business. It never trusts the header as proof of access.

`X-Request-Id` is optional for ordinary reads and required for financial, stock, membership, and offline mutation requests. If absent, the server generates one and returns it in the response.

## 2. Common conventions

### 2.1 Identifiers and timestamps

- All resource identifiers are UUIDs unless the endpoint explicitly returns a human-readable code.
- Human-readable identifiers include `business_code`, `customer_code`, `order_number`, `job_number`, `batch_number`, `invoice_number`, `receipt_number`, and `employee_code`.
- Timestamps are ISO 8601 UTC strings, for example `2026-12-17T06:10:00Z`.
- Date-only fields use `YYYY-MM-DD` and are interpreted in the business timezone.
- The API returns `timezone: "Asia/Kolkata"` in business context responses.

### 2.2 Money

Money is returned as a decimal string to avoid JavaScript floating-point ambiguity.

```json
{
  "amount": "1250.00",
  "currency": "INR"
}
```

For compact list responses, fields may use the suffix `_amount` and remain decimal strings, such as `balance_amount: "850.00"`.

### 2.3 Pagination

Collection endpoints support cursor pagination:

```http
GET /api/v1/customers?limit=25&after=eyJjcmVhdGVkX2F0Ijoi..."
```

Parameters:

| Parameter | Type | Default | Rules |
|---|---:|---:|---|
| `limit` | integer | 25 | Range `1–100` |
| `after` | string | — | Opaque cursor from the previous response |
| `q` | string | — | Resource-specific search text |
| `sort` | string | resource default | Only documented fields are allowed |
| `direction` | enum | `desc` | `asc` or `desc` |

Response shape:

```json
{
  "data": [],
  "meta": {
    "limit": 25,
    "has_more": true,
    "next_cursor": "opaque-cursor",
    "timezone": "Asia/Kolkata"
  }
}
```

The API does not accept raw SQL, arbitrary order expressions, or unbounded list requests.

### 2.4 Response envelope

Single resource:

```json
{
  "data": {},
  "meta": {
    "request_id": "2a80a2c3-95cf-4a1e-81f8-c38d3d9f2f98"
  }
}
```

Collection:

```json
{
  "data": [],
  "meta": {
    "limit": 25,
    "has_more": false,
    "next_cursor": null,
    "request_id": "2a80a2c3-95cf-4a1e-81f8-c38d3d9f2f98"
  }
}
```

### 2.5 Error envelope

All errors use the same structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "कृपया आवश्यक फ़ील्ड ठीक करें।",
    "message_en": "Please correct the required fields.",
    "details": [
      {
        "field": "mobile",
        "code": "INVALID_FORMAT",
        "message": "मोबाइल नंबर सही प्रारूप में दर्ज करें।"
      }
    ],
    "request_id": "2a80a2c3-95cf-4a1e-81f8-c38d3d9f2f98",
    "retryable": false
  }
}
```

### 2.6 HTTP status codes

| Status | Use |
|---:|---|
| `200` | Successful read or update |
| `201` | Resource created |
| `202` | Accepted for asynchronous processing |
| `204` | Successful operation with no response body |
| `400` | Malformed request or invalid query |
| `401` | Missing or invalid access token |
| `403` | Authenticated user lacks business membership or permission |
| `404` | Resource is not visible in the current business context |
| `409` | Duplicate, state conflict, idempotency conflict, or version conflict |
| `422` | Valid JSON with business-rule or field validation failure |
| `429` | Rate limit exceeded |
| `500` | Unexpected server failure |
| `503` | Temporary dependency or database availability failure |

Standard error codes include:

`AUTH_REQUIRED`, `AUTH_INVALID`, `BUSINESS_CONTEXT_REQUIRED`, `BUSINESS_ACCESS_DENIED`, `PERMISSION_DENIED`, `VALIDATION_ERROR`, `RESOURCE_NOT_FOUND`, `DUPLICATE_RESOURCE`, `VERSION_CONFLICT`, `INVALID_STATE_TRANSITION`, `IDEMPOTENCY_REPLAY`, `INSUFFICIENT_STOCK`, `PAYMENT_NOT_ALLOWED_OFFLINE`, `RATE_LIMITED`, `DEPENDENCY_UNAVAILABLE`, and `INTERNAL_ERROR`.

## 3. Authentication and session endpoints

Supabase Auth owns password and session operations. These application endpoints provide the API-facing profile and business context.

### `GET /auth/me`

Returns the authenticated user, profile, memberships, active business, and effective permissions.

**Permission:** authenticated user.

**Response `200`:**

```json
{
  "data": {
    "user": {
      "id": "uuid",
      "email": "owner@example.com",
      "email_verified": true
    },
    "profile": {
      "id": "uuid",
      "full_name": "अजय कुमार",
      "mobile": "+919876543210",
      "preferred_language": "hi-IN"
    },
    "memberships": [
      {
        "business_id": "uuid",
        "business_name": "अजय टेलर्स",
        "role": { "id": "uuid", "code": "owner", "name_hi": "मालिक" },
        "status": "active",
        "is_default_business": true
      }
    ],
    "active_business_id": "uuid",
    "permissions": ["dashboard.read", "customers.read", "customers.create"]
  }
}
```

### `PATCH /profile`

Updates the authenticated user's profile.

**Permission:** authenticated user.

**Request:**

```json
{
  "full_name": "अजय कुमार",
  "mobile": "+919876543210",
  "preferred_language": "hi-IN",
  "avatar_path": "profiles/uuid/avatar.png"
}
```

### `GET /businesses`

Lists businesses where the user has an active membership.

### `GET /businesses/{businessId}`

Returns business settings visible to a member.

### `PATCH /businesses/{businessId}`

Updates business profile and operating settings.

**Permission:** `business.update`.

Allowed fields include `name`, owner contact, address, state, district, GSTIN, business type, operating mode, logo path, invoice settings, and notification settings. Ownership transfer is a separate protected workflow.

### `POST /businesses/{businessId}/logo-upload`

Creates a short-lived signed upload instruction.

**Permission:** `business.settings.update`.

**Request:**

```json
{
  "filename": "logo.png",
  "content_type": "image/png",
  "size_bytes": 245678
}
```

**Response:**

```json
{
  "data": {
    "upload_url": "https://signed-upload-url",
    "storage_path": "businesses/uuid/logo/logo.png",
    "expires_at": "2026-12-17T06:30:00Z"
  }
}
```

### `POST /businesses`

Creates a business during onboarding and creates the caller's owner membership atomically.

**Permission:** authenticated user without an initialized business, or an explicitly allowed create-business flow.

**Request:**

```json
{
  "name": "अजय टेलर्स",
  "owner_name": "अजय कुमार",
  "mobile": "+919876543210",
  "email": "owner@example.com",
  "address_line1": "12 मुख्य बाजार",
  "state": "Delhi",
  "district": "New Delhi",
  "pincode": "110001",
  "gstin": null,
  "business_type": "tailor_shop",
  "operating_mode": "both",
  "currency_code": "INR",
  "timezone": "Asia/Kolkata"
}
```

**Response:** `201` with business and owner membership.

### `POST /businesses/{businessId}/invitations`

Invites a user or employee to the business.

**Permission:** `members.manage`.

**Request:**

```json
{
  "email": "manager@example.com",
  "full_name": "सीमा देवी",
  "role_id": "uuid",
  "expires_in_days": 7
}
```

### `GET /businesses/{businessId}/members`

Lists memberships with role and status.

**Permission:** `members.read`.

### `PATCH /businesses/{businessId}/members/{memberId}`

Changes role or status.

**Permission:** `members.manage`.

The owner cannot be removed or demoted through this endpoint without a separate ownership-transfer operation.

### `DELETE /businesses/{businessId}/members/{memberId}`

Revokes membership. This is a soft revocation that preserves audit history.

**Permission:** `members.manage`.

### `GET /roles`

Returns available roles and their permission summaries for the active business.

### `GET /permissions`

Returns the permission catalog.

### `PUT /roles/{roleId}/permissions`

Replaces a configurable role's permission set.

**Permission:** `roles.manage`.

**Request:**

```json
{ "permission_keys": ["customers.read", "orders.read", "orders.update"] }
```

## 4. Dashboard, settings, and notifications

### `GET /dashboard/summary`

Returns operational summary cards from database-backed aggregates.

**Query parameters:**

- `from=YYYY-MM-DD`
- `to=YYYY-MM-DD`
- `mode=tailoring_shop|garment_factory|both`

**Permission:** `dashboard.read`.

**Response fields:** `total_orders`, `new_orders`, `pending_orders`, `in_production_orders`, `ready_orders`, `deliverable_orders`, `sales_amount`, `received_amount`, `outstanding_amount`, `expenses_amount`, `estimated_profit_amount`, `low_stock_count`, `worker_workload`.

### `GET /dashboard/charts/orders`

Returns daily order and status series for the requested date range.

### `GET /dashboard/charts/finance`

Returns sales, receipts, expenses, and outstanding series.

**Permission:** `dashboard.finance.read` or an equivalent report permission.

### `GET /notifications`

Lists notifications for the current profile.

Query parameters: `unread_only`, `type`, `limit`, `after`.

### `POST /notifications/{notificationId}/read`

Marks one notification read.

### `POST /notifications/read-all`

Marks all current-business notifications read.

### `GET /settings`

Returns business settings grouped by module.

### `PATCH /settings`

Updates settings allowed by the caller's permissions. Sensitive settings such as tax configuration, offline financial behavior, and role defaults require elevated permission.

## 5. Customer endpoints

### `GET /customers`

Lists customers.

**Query parameters:** `q`, `mobile`, `status`, `created_from`, `created_to`, `has_balance`, `limit`, `after`, `sort`, `direction`.

**Permission:** `customers.read`.

**List item:**

```json
{
  "id": "uuid",
  "customer_code": "CUS-000125",
  "full_name": "राहुल शर्मा",
  "mobile": "+919876543210",
  "email": null,
  "outstanding_amount": "850.00",
  "orders_count": 4,
  "last_order_date": "2026-12-15",
  "status": "active",
  "updated_at": "2026-12-17T05:30:00Z",
  "version": 3
}
```

### `POST /customers`

Creates a customer.

**Permission:** `customers.create`.

**Request:**

```json
{
  "full_name": "राहुल शर्मा",
  "mobile": "+919876543210",
  "alternate_mobile": null,
  "email": null,
  "address": {
    "line1": "21 नेहरू रोड",
    "line2": null,
    "state": "Delhi",
    "district": "New Delhi",
    "pincode": "110001"
  },
  "notes": "नियमित ग्राहक",
  "client_mutation_id": "uuid"
}
```

### `GET /customers/{customerId}`

Returns profile, balance summary, last measurements, recent orders, and contact details.

**Permission:** `customers.read`.

### `PATCH /customers/{customerId}`

Updates mutable customer fields.

**Headers:** `If-Match: <version>` recommended for online updates.

**Permission:** `customers.update`.

### `DELETE /customers/{customerId}`

Archives a customer if no legal, financial, or historical constraint prevents it. It never hard-deletes a customer referenced by an order.

**Permission:** `customers.delete`.

### `GET /customers/{customerId}/ledger`

Returns customer invoices, payments, adjustments, and running balance.

**Permission:** `customers.ledger.read` or `billing.read`.

### `GET /customers/{customerId}/orders`

Lists orders for one customer.

### `GET /customers/{customerId}/measurements`

Lists measurement profiles and versions.

## 6. Measurement endpoints

### `GET /measurement-templates`

Returns active garment measurement templates.

Query parameters: `gender_category`, `garment_category`, `include_fields`.

**Permission:** `measurements.read`.

### `POST /customers/{customerId}/measurement-profiles`

Creates a measurement profile.

**Request:**

```json
{
  "name": "शर्ट नाप",
  "gender_category": "male",
  "template_code": "shirt",
  "notes": "नियमित फिट"
}
```

**Permission:** `measurements.create`.

### `GET /measurement-profiles/{profileId}`

Returns the current measurement and version history.

### `PATCH /measurement-profiles/{profileId}`

Updates profile metadata, not an existing measurement version.

### `POST /measurement-profiles/{profileId}/versions`

Creates a new immutable measurement version.

**Request:**

```json
{
  "unit": "inch",
  "measurements": {
    "chest": 40,
    "waist": 36,
    "shoulder": 17,
    "sleeve_length": 24
  },
  "notes": "सर्दियों के कपड़े के लिए",
  "client_mutation_id": "uuid"
}
```

The server validates field names, data types, required values, and configured ranges.

### `GET /measurement-versions/{versionId}/print`

Returns a short-lived PDF URL or an asynchronous print job depending on deployment configuration.

### `GET /measurement-profiles/{profileId}/compare`

Query parameters: `from_version`, `to_version`.

Returns changed fields with old and new values.

## 7. Catalog and garment endpoints

### `GET /garment-categories`

Lists categories filtered by `mode` and `active`.

### `POST /garment-categories`

Creates a category.

**Permission:** `catalog.manage`.

### `PATCH /garment-categories/{categoryId}`

Updates or deactivates a category.

### `GET /products`

Lists products and services.

Query parameters: `q`, `category_id`, `product_type`, `active`, `limit`, `after`.

### `POST /products`

Creates a product or service.

**Request:**

```json
{
  "sku": "SHIRT-CUSTOM",
  "name": "कस्टम शर्ट",
  "category_id": "uuid",
  "product_type": "service",
  "unit": "piece",
  "default_stitching_charge": "450.00",
  "default_material_charge": "0.00",
  "tax_rate": "5.00"
}
```

**Permission:** `catalog.manage`.

### `PATCH /products/{productId}`

Updates product defaults or deactivates a product. Historical order lines retain their original description and pricing.

## 8. Order and job-card endpoints

### `GET /orders`

Lists orders.

**Query parameters:** `q`, `customer_id`, `status`, `order_type`, `priority`, `assigned_employee_id`, `promised_from`, `promised_to`, `overdue`, `limit`, `after`, `sort`, `direction`.

**Permission:** `orders.read`.

### `POST /orders`

Creates an order and its line items in one transaction.

**Permission:** `orders.create`.

**Request:**

```json
{
  "customer_id": "uuid",
  "order_type": "custom",
  "priority": "normal",
  "order_date": "2026-12-17",
  "promised_date": "2026-12-24",
  "notes": "कॉलर में बदलाव",
  "items": [
    {
      "product_id": "uuid",
      "description": "सफेद ऑफिस शर्ट",
      "quantity": 2,
      "fabric_description": "ग्राहक का कपड़ा",
      "design_notes": "फुल स्लीव, सामान्य फिट",
      "measurement_version_id": "uuid",
      "stitching_charge": "450.00",
      "material_charge": "0.00",
      "tax_rate": "5.00",
      "assigned_employee_id": "uuid"
    }
  ],
  "advance_payment": {
    "amount": "500.00",
    "method": "upi",
    "reference_number": "UPI12345"
  },
  "client_mutation_id": "uuid"
}
```

The server calculates line totals, tax, order totals, and balance. If an advance is included, the order and payment receipt are created atomically.

### `GET /orders/{orderId}`

Returns order header, items, customer summary, measurements, payments, invoices, job cards, and production summary according to permissions.

### `PATCH /orders/{orderId}`

Updates allowed draft or operational fields.

**Permission:** `orders.update`.

The endpoint requires `If-Match` or a `version` field. It rejects stale updates with `409 VERSION_CONFLICT`.

### `POST /orders/{orderId}/confirm`

Confirms a draft order and creates or activates its job cards.

**Permission:** `orders.confirm`.

### `POST /orders/{orderId}/status`

Changes order status.

**Request:**

```json
{
  "status": "ready",
  "note": "गुणवत्ता जाँच पूरी",
  "version": 4,
  "client_mutation_id": "uuid"
}
```

The server validates the permitted transition for the order type and current production state.

### `POST /orders/{orderId}/cancel`

Cancels an order with a reason. Existing payments and stock movements are not deleted; any refund or reversal is a separate transaction.

### `GET /orders/{orderId}/job-cards`

Lists job cards for the order.

### `POST /orders/{orderId}/job-cards`

Generates job cards for selected order items.

**Permission:** `job_cards.create`.

### `GET /job-cards/{jobCardId}`

Returns job-card data appropriate to the caller's role.

### `GET /job-cards/{jobCardId}/print`

Returns a signed PDF URL or print job status.

### `GET /job-cards/scan/{token}`

Resolves a QR token to a permitted job card. The token is opaque and the response is business-scoped.

### `PATCH /job-cards/{jobCardId}`

Updates assignment, status, or notes according to permission and current state.

## 9. Billing, invoices, and payments

### `GET /invoices`

Lists invoices.

Query parameters: `customer_id`, `order_id`, `status`, `issue_from`, `issue_to`, `limit`, `after`.

**Permission:** `billing.read`.

### `POST /orders/{orderId}/invoices`

Creates a draft or final invoice from the order.

**Request:**

```json
{
  "invoice_type": "final",
  "issue_date": "2026-12-17",
  "due_date": "2026-12-17",
  "tax_mode": "gst",
  "rounding_mode": "nearest_rupee",
  "client_mutation_id": "uuid"
}
```

### `GET /invoices/{invoiceId}`

Returns invoice details, tax breakup, payments, and balance.

### `POST /invoices/{invoiceId}/finalize`

Locks invoice numbering and totals. Finalization is transactional and idempotent.

**Permission:** `billing.finalize`.

### `GET /invoices/{invoiceId}/pdf`

Returns a short-lived signed URL for the printable PDF.

### `POST /orders/{orderId}/payments`

Records an advance, partial, or final payment.

**Permission:** `payments.create`.

**Request:**

```json
{
  "amount": "750.00",
  "payment_date": "2026-12-17",
  "method": "cash",
  "financial_account_id": "uuid",
  "reference_number": null,
  "notes": "आंशिक भुगतान",
  "client_mutation_id": "uuid"
}
```

The server rejects overpayment unless the business setting explicitly permits credit. The payment, receipt number, ledger posting, and order balance update occur in one transaction.

### `GET /payments`

Lists payments by date, customer, order, method, account, or status.

### `GET /payments/{paymentId}`

Returns receipt details.

### `POST /payments/{paymentId}/reverse`

Creates a reversal with reason and approval.

**Permission:** `payments.reverse`.

### `GET /receipts/{receiptId}/pdf`

Returns a signed receipt PDF URL.

## 10. Production endpoints

### `GET /production/stages`

Returns ordered production stages and business-specific configuration.

### `POST /production/batches`

Creates a production batch.

**Permission:** `production.batch.create`.

**Request:**

```json
{
  "order_id": "uuid",
  "product_id": "uuid",
  "planned_quantity": 100,
  "target_date": "2026-12-24",
  "priority": "high",
  "notes": "स्कूल यूनिफॉर्म बैच",
  "client_mutation_id": "uuid"
}
```

### `GET /production/batches`

Lists batches.

Query parameters: `status`, `order_id`, `stage`, `employee_id`, `target_from`, `target_to`, `delayed`, `limit`, `after`.

### `GET /production/batches/{batchId}`

Returns batch, stage summary, assignments, entries, quality results, and material status.

### `PATCH /production/batches/{batchId}`

Updates permitted planning fields before dispatch.

### `POST /production/batches/{batchId}/assignments`

Assigns workers or machines to a stage.

**Request:**

```json
{
  "stage_id": "uuid",
  "employee_ids": ["uuid"],
  "machine_id": "uuid",
  "target_quantity": 40,
  "assigned_date": "2026-12-18"
}
```

### `GET /production/batches/{batchId}/entries`

Lists production entries by stage, worker, machine, or date.

### `POST /production/batches/{batchId}/entries`

Records a stage update.

**Permission:** `production.entry.create`.

**Request:**

```json
{
  "stage_id": "uuid",
  "employee_id": "uuid",
  "machine_id": "uuid",
  "entry_date": "2026-12-17",
  "target_quantity": 40,
  "completed_quantity": 35,
  "rejected_quantity": 2,
  "rework_quantity": 3,
  "delay_reason": null,
  "notes": "दो पीस पुनः सिलाई के लिए",
  "client_mutation_id": "uuid"
}
```

The transaction validates stage order, available quantity, assignment, and duplicate mutation ID.

### `POST /production/batches/{batchId}/stage-transition`

Transitions a batch or quantity to the next stage.

**Request:**

```json
{
  "from_stage_id": "uuid",
  "to_stage_id": "uuid",
  "quantity": 35,
  "approved_by": "uuid",
  "note": "कटिंग पूरी",
  "client_mutation_id": "uuid"
}
```

### `POST /production/batches/{batchId}/quality-inspections`

Records a quality inspection.

**Request:**

```json
{
  "job_card_id": "uuid",
  "quantity_checked": 35,
  "quantity_passed": 32,
  "quantity_rejected": 3,
  "defect_code": "loose_stitch",
  "rework_required": true,
  "notes": "कंधे की सिलाई जाँचें"
}
```

### `POST /production/batches/{batchId}/delays`

Records a delay and expected recovery date.

### `GET /production/dashboard`

Returns WIP, stage quantities, daily targets, completion rates, rejection rates, overdue batches, and worker workload.

Query parameters: `from`, `to`, `stage_id`, `employee_id`.

## 11. Employee, attendance, and wage endpoints

### `GET /employees`

Lists employees with filters for role, employment type, active status, and skill.

### `POST /employees`

Creates an employee.

**Permission:** `employees.create`.

### `GET /employees/{employeeId}`

Returns employee profile, assignments, workload, and permitted wage summary.

### `PATCH /employees/{employeeId}`

Updates employee data or deactivates the employee.

### `GET /employees/{employeeId}/attendance`

Lists attendance records.

### `POST /employees/{employeeId}/attendance`

Records or corrects attendance.

**Permission:** `attendance.create` or `attendance.manage`.

### `GET /wages`

Lists wage and piece-rate entries.

### `POST /wages`

Creates a wage entry from approved production or manual adjustment.

**Permission:** `wages.create`.

### `POST /wages/{wageEntryId}/approve`

Approves a wage entry.

**Permission:** `wages.approve`.

### `POST /wages/{wageEntryId}/pay`

Records wage payment and linked financial transaction.

**Permission:** `wages.pay`.

## 12. Inventory and purchasing endpoints

### `GET /inventory/items`

Lists inventory items.

Query parameters: `q`, `category`, `low_stock`, `active`, `warehouse_location`, `limit`, `after`.

### `POST /inventory/items`

Creates an inventory item.

**Permission:** `inventory.manage`.

### `GET /inventory/items/{itemId}`

Returns item master data, on-hand quantity, reorder level, average cost, and recent movements.

### `PATCH /inventory/items/{itemId}`

Updates item metadata. It cannot alter historical transaction quantities.

### `GET /inventory/transactions`

Lists stock movements by item, source, type, and date.

### `POST /inventory/transactions/adjustments`

Creates an approved stock adjustment.

**Permission:** `inventory.adjust`.

**Request:**

```json
{
  "inventory_item_id": "uuid",
  "quantity": "-2.00",
  "unit_cost": "125.00",
  "reason_code": "physical_count",
  "notes": "साप्ताहिक गिनती में अंतर",
  "client_mutation_id": "uuid"
}
```

### `POST /production/batches/{batchId}/material-issues`

Issues materials to a production batch.

**Permission:** `inventory.issue`.

**Request:**

```json
{
  "items": [
    {
      "inventory_item_id": "uuid",
      "quantity": "25.00",
      "unit": "meter"
    }
  ],
  "issue_date": "2026-12-17",
  "notes": "बैच सामग्री",
  "client_mutation_id": "uuid"
}
```

The server checks available stock and writes all movement rows atomically. Insufficient stock returns `409 INSUFFICIENT_STOCK`.

### `GET /suppliers`

Lists suppliers.

### `POST /suppliers`

Creates a supplier.

### `GET /suppliers/{supplierId}`

Returns supplier profile, purchases, payments, and balance.

### `PATCH /suppliers/{supplierId}`

Updates supplier data.

### `GET /purchase-orders`

Lists purchase orders.

### `POST /purchase-orders`

Creates a purchase order with line items.

### `GET /purchase-orders/{purchaseOrderId}`

Returns purchase order and receipt status.

### `PATCH /purchase-orders/{purchaseOrderId}`

Updates a draft purchase order.

### `POST /purchase-orders/{purchaseOrderId}/approve`

Approves a purchase order.

### `POST /purchase-orders/{purchaseOrderId}/goods-receipts`

Records received items and creates inventory transactions.

**Request:**

```json
{
  "received_date": "2026-12-17",
  "items": [
    {
      "purchase_item_id": "uuid",
      "received_quantity": "50.00",
      "lot_number": "LOT-221",
      "unit_cost": "180.00"
    }
  ],
  "notes": "पूरा माल प्राप्त",
  "client_mutation_id": "uuid"
}
```

## 13. Finance and reporting endpoints

### `GET /financial-accounts`

Lists cash, bank, UPI, receivable, payable, income, and expense accounts.

### `POST /financial-accounts`

Creates an account.

**Permission:** `finance.accounts.manage`.

### `PATCH /financial-accounts/{accountId}`

Updates account metadata. Historical balances remain unchanged.

### `GET /expenses`

Lists expenses by date, category, account, supplier, and approval status.

### `POST /expenses`

Creates an expense.

**Permission:** `expenses.create`.

### `POST /expenses/{expenseId}/approve`

Approves an expense and posts it according to finance policy.

### `POST /expenses/{expenseId}/void`

Voids an expense with reason and compensating entry where required.

### `GET /ledger/entries`

Lists ledger entries for authorized finance users.

Query parameters: `from`, `to`, `account_id`, `source_type`, `limit`, `after`.

### `GET /reports/sales`

Returns sales by period, product, category, customer, and channel.

### `GET /reports/receivables`

Returns outstanding customer balances, aging buckets, and overdue accounts.

### `GET /reports/purchases`

Returns purchases, supplier totals, tax, and receipt status.

### `GET /reports/inventory`

Returns stock on hand, valuation, low-stock items, movement, and wastage.

### `GET /reports/production`

Returns planned versus completed quantities, rejection, rework, stage duration, and delays.

### `GET /reports/profit-loss`

Returns income, cost, expenses, and net result for an approved date range.

**Permission:** `reports.financial.read`.

### `POST /reports/exports`

Starts an asynchronous report export.

**Request:**

```json
{
  "report_type": "profit_loss",
  "format": "xlsx",
  "from": "2026-12-01",
  "to": "2026-12-17",
  "filters": {}
}
```

**Response:** `202` with `export_id`.

### `GET /reports/exports/{exportId}`

Returns export status and, when ready, a short-lived signed download URL.

## 14. Offline synchronization endpoints

### `POST /sync/mutations`

Submits one or more queued mutations. The server processes mutations in the order supplied, while preserving transaction boundaries per mutation.

**Permission:** authenticated active business member.

**Request:**

```json
{
  "device_id": "stable-device-uuid",
  "mutations": [
    {
      "client_mutation_id": "uuid",
      "business_id": "uuid",
      "entity_type": "customer",
      "entity_id": null,
      "operation": "create",
      "base_version": null,
      "payload": {
        "full_name": "राहुल शर्मा",
        "mobile": "+919876543210"
      },
      "created_at": "2026-12-17T05:00:00Z"
    }
  ]
}
```

**Response:**

```json
{
  "data": {
    "results": [
      {
        "client_mutation_id": "uuid",
        "status": "applied",
        "entity_type": "customer",
        "entity_id": "uuid",
        "server_version": 1,
        "server_record": {}
      }
    ],
    "conflicts": [],
    "failed": []
  }
}
```

Possible mutation result states: `applied`, `already_applied`, `conflict`, `rejected`, `failed_retryable`.

### `GET /sync/changes`

Returns changes since a cursor for refreshing local caches.

Query parameters:

- `cursor` — opaque sync cursor.
- `entity_types` — comma-separated allowlisted entity types.
- `limit` — maximum 500.

**Response:** records, tombstones, next cursor, and server time.

### `POST /sync/conflicts/{conflictId}/resolve`

Resolves a conflict after reviewing server and local versions.

**Request:**

```json
{
  "resolution": "keep_server",
  "merged_payload": null,
  "note": "सर्वर रिकॉर्ड सही है"
}
```

Allowed values: `keep_server`, `keep_local`, `merge`. `keep_local` and `merge` require the relevant update permission and create a new audited version.

## 15. AI and recommendation endpoints

These endpoints are introduced in Phase 5 and are disabled by default.

### `POST /ai/assistant/messages`

Sends a question to the business assistant.

**Request:**

```json
{
  "conversation_id": "uuid",
  "message": "इस सप्ताह कौन से ऑर्डर देर से चल रहे हैं?",
  "context": {
    "from": "2026-12-10",
    "to": "2026-12-17"
  }
}
```

The assistant receives only permission-filtered aggregates or records. It cannot execute arbitrary SQL or mutate business records.

### `GET /ai/recommendations`

Lists recommendations by type, status, date, and confidence.

### `POST /ai/recommendations/generate`

Starts recommendation generation for scheduling, demand, cost, productivity, or delayed orders.

**Response:** `202` with job identifier.

### `GET /ai/recommendations/{recommendationId}`

Returns recommendation, explanation, source period, source record references, assumptions, confidence, and approval state.

### `POST /ai/recommendations/{recommendationId}/approve`

Approves and, where defined, applies a recommendation.

**Permission:** `ai.recommendations.approve`.

### `POST /ai/recommendations/{recommendationId}/reject`

Rejects a recommendation with an optional reason.

## 16. Audit endpoints

### `GET /audit-logs`

Lists audit records visible to authorized administrators.

Query parameters: `actor_user_id`, `entity_type`, `entity_id`, `action`, `from`, `to`, `limit`, `after`.

Audit records are read-only. There is no public API to edit or delete them.

## 17. Idempotency and concurrency

### Idempotency

Create and transaction endpoints accept `client_mutation_id` in the request body or `Idempotency-Key` in the header. The server stores the key with business, endpoint, request hash, result status, and resource ID.

If the same key is retried with the same request hash, the server returns the original result. If the same key is reused with a different request hash, the server returns `409 IDEMPOTENCY_REPLAY`.

Idempotency is mandatory for:

- Business onboarding.
- Orders and advance payments.
- Invoices and finalization.
- Payments and reversals.
- Inventory transactions.
- Goods receipts.
- Production entries.
- Wage payments.
- Offline sync mutations.

### Optimistic concurrency

Mutable resources expose an integer `version`. Updates should send either:

```http
If-Match: 4
```

or:

```json
{ "version": 4 }
```

A stale update returns `409 VERSION_CONFLICT` with server and client version summaries. The server never silently overwrites a newer record.

## 18. Webhooks and asynchronous jobs

### Internal job status

Long operations return `202` and an operation resource:

```json
{
  "data": {
    "operation_id": "uuid",
    "status": "queued",
    "poll_url": "/api/v1/operations/uuid"
  }
}
```

### `GET /operations/{operationId}`

Returns `queued`, `running`, `completed`, `failed`, or `cancelled`, plus result or error details.

External webhooks are optional and must be disabled until a business configures a signed endpoint. When enabled:

- The payload includes `event_id`, `event_type`, `business_id`, `occurred_at`, and `data`.
- Requests include an HMAC signature.
- Events are retried with exponential backoff.
- Consumers must process `event_id` idempotently.
- No customer personal data is sent unless explicitly configured.

## 19. Security requirements for implementation

- Enforce authentication at the API gateway and again through Supabase RLS.
- Resolve the active business from a verified membership.
- Use allowlists for fields, filters, sort values, report types, and state transitions.
- Never interpolate user input into SQL.
- Run financial and stock mutations inside PostgreSQL transactions.
- Store private files under business-scoped paths and return short-lived signed URLs.
- Apply rate limits to login-related proxies, report exports, AI endpoints, QR scans, and upload creation.
- Redact tokens, passwords, payment secrets, and sensitive payloads from logs.
- Use audit logs for membership, role, permission, invoice, payment, stock, production, wage, and configuration changes.
- Return `404` for resources outside the current tenant where revealing existence would create an information leak.

## 20. API test contract

### Authentication tests

- Missing token returns `401 AUTH_REQUIRED`.
- Expired token returns `401 AUTH_INVALID`.
- Authenticated user without active membership returns `403 BUSINESS_ACCESS_DENIED`.
- A user with multiple businesses cannot access one without selecting and being authorized for it.

### Tenant isolation tests

- Every list endpoint excludes records from other businesses.
- Direct object lookup cannot retrieve another tenant's record.
- Report views and aggregate endpoints apply the same tenant filter.
- Signed file URLs cannot be generated for another business's path.

### Validation tests

- Required Hindi form fields map to stable English field paths in `details[].field`.
- Invalid GSTIN, mobile, email, date, amount, quantity, and status values are rejected.
- Decimal amounts reject negative values where not allowed.
- Date ranges reject `from > to`.

### Transaction tests

- Order creation with an advance either creates all records or none.
- Invoice finalization is idempotent.
- Payment receipt and account posting commit together.
- Goods receipt and stock transaction commit together.
- Material issue cannot produce a negative balance unless the configured policy permits it.
- Duplicate offline mutations return the original result and do not duplicate side effects.

### Permission tests

- UI restrictions are backed by server-side rejection.
- Read-only roles cannot mutate records through direct HTTP calls.
- Financial reports are unavailable to unauthorized operational roles.
- AI context excludes records outside the caller's permission scope.

### Contract tests

Every documented endpoint must have tests for:

- Valid request and response schema.
- Missing authentication.
- Missing business context.
- Permission denial.
- Invalid field.
- Not found in current tenant.
- Duplicate or stale version.
- Database failure handling.
- Hindi error message and stable English error code.

## 21. Versioning and compatibility

The first public contract is `/api/v1`. Additive response fields are allowed in a minor release. Removing fields, changing field types, changing state values, or changing calculation semantics requires a new major path such as `/api/v2` or an explicitly versioned media type.

Deprecated endpoints must return:

```http
Sunset: <RFC-3339 timestamp>
Deprecation: true
Link: </api/v2/...>; rel="successor-version"
```

Maintain a changelog containing migration requirements, permission changes, response changes, and offline-client compatibility notes.

## 22. Initial implementation order

1. API middleware for auth, business context, request IDs, error envelopes, and permission checks.
2. Identity, business, membership, roles, permissions, and audit endpoints.
3. Dashboard summary and notifications.
4. Customer, measurement, product, order, and job-card endpoints.
5. Billing and payments with transaction and idempotency controls.
6. Production, employees, and quality endpoints.
7. Inventory and purchasing endpoints.
8. Finance, reports, and asynchronous exports.
9. Offline sync and conflict resolution hardening.
10. AI assistant and explainable recommendation workflows.

No endpoint is considered released until it has a migration, RLS coverage, validation schema, permission mapping, error cases, audit behavior where required, automated tests, and a mobile-client integration path.