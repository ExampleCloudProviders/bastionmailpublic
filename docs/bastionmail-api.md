# Bastionmail Partner API

**Bastionmail Security, Inc.** · Version 1.8 · Updated 14 October 2026

REST API for partners, distributors and marketplaces to automate the catalog, customers, resellers, subscriptions, add-ons and mailboxes of Bastionmail.

The Partner API lets you sell and manage Bastionmail from your own platform: read the catalog and your partner prices, create customers, place orders, change quantities and editions, suspend, resume and cancel subscriptions, attach add-ons and assign protection to mailboxes.

All endpoints are JSON over HTTPS. Every request is authenticated with an OAuth 2.0 access token.

| Environment | Base URL |
| --- | --- |
| Production | `https://api.bastionmail.example/partner/v1` |
| Sandbox | `https://sandbox-api.bastionmail.example/partner/v1` |

## Contents

1. Getting started
2. Authentication
3. Catalog and pricing
4. Customers
5. Resellers
6. Subscriptions
7. Scheduled changes
8. Add-ons
9. Mailboxes and console access
10. Order validation and policies
11. Webhooks
12. Statements

## 1. Getting started

_Environments, conventions, pagination, idempotency and errors._

### Sandbox

Every registered partner receives sandbox credentials from the Partner Portal (Settings → API clients). The sandbox mirrors production: orders are provisioned against simulated mail tenants and no charges are created.

### Conventions

- Requests and responses are JSON, UTF-8. Dates are ISO 8601 in UTC.
- Identifiers are opaque strings prefixed by type: `cus_`, `rsl_`, `sub_`, `add_`, `mbx_`, `chg_`.
- Lists are paginated with `limit` (max 200) and `cursor`; the response holds `next_cursor`.
- Send an `Idempotency-Key` header on every POST. Retries with the same key return the original result for 24 hours.
- Rate limit: 600 requests per minute per client. Exceeding it returns `429` with a `Retry-After` header.

### Errors

Errors use HTTP status codes and a JSON body with a machine-readable `code`.

```json
{
  "error": {
    "code": "quantity_below_minimum",
    "message": "Email Protection requires at least 5 mailboxes.",
    "field": "quantity"
  }
}
```

| Status | Meaning |
| --- | --- |
| 400 | Validation failed; see `code` and `field` |
| 401 | Missing or expired access token |
| 403 | The client lacks the scope or the resource belongs to another partner |
| 404 | Resource not found |
| 409 | Conflict with the current state (for example cancelling a cancelled subscription) |
| 422 | Business rule violated (see Order validation and policies) |
| 429 | Rate limit exceeded |

## 2. Authentication

_OAuth 2.0 client credentials, scopes and credential check._

The Partner API uses the OAuth 2.0 client credentials grant. Create an API client in the Partner Portal to get a `client_id` and `client_secret`; sandbox and production clients are separate.

### Get an access token

`POST /oauth/token`

Exchange the client credentials for an access token valid for 3,600 seconds. Request only the scopes you need.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| grant_type | string | yes | `client_credentials` |
| client_id | string | yes | API client ID |
| client_secret | string | yes | API client secret |
| scope | string | no | Space-separated scopes; default is all scopes of the client |

**Example request**

```json
{
  "grant_type": "client_credentials",
  "client_id": "YOUR_CLIENT_ID",
  "client_secret": "YOUR_CLIENT_SECRET",
  "scope": "catalog.read customers.write subscriptions.write"
}
```

**Example response**

```json
{
  "access_token": "YOUR_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "catalog.read customers.write subscriptions.write"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_client | Unknown client or wrong secret |

| Scope | Grants |
| --- | --- |
| `catalog.read` | Products, prices and price changes |
| `customers.write` | Customers and resellers |
| `subscriptions.write` | Subscriptions, add-ons and scheduled changes |
| `mailboxes.write` | Mailboxes and console sessions |
| `billing.read` | Monthly statements |
| `webhooks.write` | Webhook endpoints |

### Check credentials and read the partner profile

`GET /partner`

Use this call to validate credentials when they are first configured. It returns the partner account, its billing currency and its price list.

**Example response**

```json
{
  "id": "ptn_7Q2K",
  "name": "Acme Cloud Distribution",
  "type": "distributor",
  "currency": "USD",
  "price_list": "pl_distributor_2026",
  "region": "us",
  "status": "active"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_token | Token missing, expired or revoked |

## 3. Catalog and pricing

_Products, editions, add-ons, units, terms and partner prices._

The catalog lists every product you can sell, with its unit, terms, quantity limits, upgrade paths and your partner cost next to the suggested retail price (MSRP). Prices change at most once a month and are announced 30 days ahead through `GET /catalog/price-changes`.

### List products

`GET /catalog/products`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| type | query | string | no | `base` or `addon` |
| currency | query | string | no | `USD`, `EUR` or `GBP`; default is the partner currency |
| status | query | string | no | `active` (default) or `retired` |

**Example response**

```json
{
  "data": [
    {
      "sku": "BM-EP-ADV",
      "name": "Email Protection Advanced",
      "family": "Email Protection",
      "edition": "Advanced",
      "type": "base",
      "unit": "mailbox",
      "terms": [
        {
          "term": "P1M",
          "billing_frequency": [
            "monthly"
          ],
          "msrp": 4.5,
          "partner_cost": 3.15
        },
        {
          "term": "P1Y",
          "billing_frequency": [
            "monthly",
            "upfront"
          ],
          "msrp": 3.9,
          "partner_cost": 2.73
        },
        {
          "term": "P3Y",
          "billing_frequency": [
            "upfront"
          ],
          "msrp": 3.5,
          "partner_cost": 2.45
        }
      ],
      "currency": "USD",
      "min_quantity": 5,
      "max_quantity": 50000,
      "trial": {
        "available": true,
        "days": 30,
        "max_quantity": 100
      },
      "upgrade_to": [],
      "downgrade_to": [
        "BM-EP-STD"
      ],
      "compatible_addons": [
        "BM-ARC",
        "BM-SAT"
      ],
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Get a product

`GET /catalog/products/{sku}`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| sku | path | string | yes | Product code, for example `BM-ARC` |

**Example response**

```json
{
  "sku": "BM-ARC",
  "name": "Archiving",
  "type": "addon",
  "unit": "mailbox",
  "requires": [
    "BM-EP-STD",
    "BM-EP-ADV"
  ],
  "quantity_rule": "equal_to_base",
  "terms": [
    {
      "term": "P1M",
      "msrp": 1.6,
      "partner_cost": 1.12
    },
    {
      "term": "P1Y",
      "msrp": 1.35,
      "partner_cost": 0.95
    }
  ],
  "currency": "USD"
}
```

### List announced price changes

`GET /catalog/price-changes`

Price changes take effect on the first day of a month and are listed at least 30 days before.

**Example response**

```json
{
  "data": [
    {
      "sku": "BM-EP-STD",
      "term": "P1Y",
      "currency": "USD",
      "effective_from": "2027-01-01",
      "msrp": {
        "from": 2.4,
        "to": 2.5
      },
      "partner_cost": {
        "from": 1.68,
        "to": 1.75
      }
    }
  ]
}
```

| Term code | Meaning |
| --- | --- |
| `P1M` | Monthly term, renews every month |
| `P1Y` | One-year term |
| `P3Y` | Three-year term (Advanced only) |

## 4. Customers

_Create, look up, update and delete end customers._

A customer is the organisation that uses Bastionmail. Create it before the first order. Use `external_ref` to store your own account ID: it is unique per partner and can be used to check whether a customer already exists.

### List the customer fields

`GET /customers/fields`

Returns the fields a customer needs besides the company details, so your platform can collect them at checkout.

**Example response**

```json
{
  "data": [
    {
      "name": "primary_domain",
      "label": "Primary email domain",
      "type": "string",
      "required": true
    },
    {
      "name": "region",
      "label": "Data region",
      "type": "enum",
      "values": [
        "us",
        "eu",
        "uk"
      ],
      "required": true
    },
    {
      "name": "mail_platform",
      "label": "Mail platform",
      "type": "enum",
      "values": [
        "microsoft365",
        "google_workspace"
      ],
      "required": true
    }
  ]
}
```

### Create a customer

`POST /customers`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| external_ref | string | yes | Your account ID, unique per partner |
| company_name | string | yes | Legal name |
| primary_domain | string | yes | Primary email domain |
| region | string | yes | `us`, `eu` or `uk`; cannot be changed later |
| mail_platform | string | yes | `microsoft365` or `google_workspace` |
| admin_contact | object | yes | `first_name`, `last_name`, `email`, `phone` |
| address | object | yes | `line1`, `line2`, `city`, `postal_code`, `state`, `country` (ISO 3166-1 alpha-2) |
| reseller_id | string | no | Reseller that owns the customer (distributors only) |

**Example request**

```json
{
  "external_ref": "ACC-3000",
  "company_name": "Northwind Health LLC",
  "primary_domain": "northwindhealth.example",
  "region": "us",
  "mail_platform": "microsoft365",
  "admin_contact": {
    "first_name": "Avery",
    "last_name": "Cole",
    "email": "avery.cole@northwindhealth.example",
    "phone": "+1 512 555 0100"
  },
  "address": {
    "line1": "123 Main Street",
    "city": "Chicago",
    "postal_code": "60601",
    "state": "IL",
    "country": "US"
  }
}
```

**Example response**

```json
{
  "id": "cus_8HD2LQ",
  "external_ref": "ACC-3000",
  "status": "active",
  "created_at": "2026-10-02T09:14:00Z"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | external_ref_exists | A customer with this `external_ref` exists; its `id` is returned in the error |
| 409 | domain_claimed | The domain belongs to another customer |

### Find customers

`GET /customers`

Look up a customer by your reference or by domain to check whether it exists before creating it.

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| external_ref | query | string | no | Your account ID |
| domain | query | string | no | Primary email domain |
| reseller_id | query | string | no | Customers of one reseller |

**Example response**

```json
{
  "data": [
    {
      "id": "cus_8HD2LQ",
      "external_ref": "ACC-3000",
      "company_name": "Northwind Health LLC",
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Update a customer

`PATCH /customers/{id}`

Updates the company details, admin contact or address. `region` and `primary_domain` cannot be changed.

### Delete a customer

`DELETE /customers/{id}`

Deletes a customer with no active or suspended subscriptions. Data is purged after 30 days.

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | has_active_subscriptions | Cancel the subscriptions first |

## 5. Resellers

_Two-tier distribution: distributors create resellers and their customers._

Distributor accounts can create resellers and then create customers on behalf of a reseller with `reseller_id`. Each reseller can have its own price list. Resellers can sign in to the multi-tenant console to manage their customers.

### Create a reseller

`POST /resellers`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| external_ref | string | yes | Your account ID for the reseller |
| company_name | string | yes | Legal name |
| admin_contact | object | yes | First name, last name, email |
| price_list | string | no | Price list to apply; default is the distributor's reseller list |

**Example request**

```json
{
  "external_ref": "RES-4000",
  "company_name": "Calder IT Services",
  "admin_contact": {
    "first_name": "Morgan",
    "last_name": "Diaz",
    "email": "morgan@calderit.example"
  }
}
```

**Example response**

```json
{
  "id": "rsl_51KD",
  "external_ref": "RES-4000",
  "status": "active"
}
```

### Find resellers

`GET /resellers`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| external_ref | query | string | no | Your account ID for the reseller |

### Delete a reseller

`DELETE /resellers/{id}`

Only a reseller with no customers can be deleted.

## 6. Subscriptions

_Orders and the whole lifecycle: quantity, edition, suspend, resume, cancel, trial conversion._

A subscription is one product for one customer, with a quantity, a term and a billing frequency. Creating it places the order and provisions the service. Provisioning is asynchronous and usually completes in under 60 seconds: the subscription starts in `provisioning` and moves to `active`, and the `subscription.activated` webhook is sent.

| Status | Meaning |
| --- | --- |
| `provisioning` | Order accepted, service being set up |
| `active` | Service running and billed |
| `suspended` | Service paused by the partner; mail is not inspected; billing continues |
| `pending_cancellation` | Cancelled, active until the end of the term |
| `cancelled` | Service stopped |
| `failed` | Provisioning failed; see `failure_reason` |

### Create a subscription (place an order)

`POST /subscriptions`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| customer_id | string | yes | Customer ID |
| sku | string | yes | Base product SKU |
| quantity | integer | yes | Number of mailboxes or domains |
| term | string | yes | `P1M`, `P1Y` or `P3Y` |
| billing_frequency | string | yes | `monthly` or `upfront` |
| auto_renew | boolean | no | Default `true` |
| trial | boolean | no | Start a 30-day trial instead of a paid subscription |
| addons | array | no | Add-ons to provision with the order: `sku`, `quantity` |
| external_ref | string | no | Your subscription ID |
| dry_run | boolean | no | Validate the order without placing it (see Order validation) |

**Example request**

```json
{
  "customer_id": "cus_8HD2LQ",
  "sku": "BM-EP-ADV",
  "quantity": 120,
  "term": "P1Y",
  "billing_frequency": "monthly",
  "auto_renew": true,
  "addons": [
    {
      "sku": "BM-ARC",
      "quantity": 120
    }
  ],
  "external_ref": "15FB8D75-6EA1-4824-803A-4DB961D06184"
}
```

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "provisioning",
  "customer_id": "cus_8HD2LQ",
  "sku": "BM-EP-ADV",
  "quantity": 120,
  "term": "P1Y",
  "billing_frequency": "monthly",
  "start_date": "2026-10-02",
  "end_date": "2027-10-01",
  "auto_renew": true,
  "addons": [
    {
      "id": "add_77QP",
      "sku": "BM-ARC",
      "quantity": 120,
      "status": "provisioning"
    }
  ],
  "console_url": "https://console.bastionmail.example/t/cus_8HD2LQ"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | quantity_below_minimum | Quantity under the product minimum |
| 422 | subscription_exists | The customer already has an active subscription of this product family |
| 422 | trial_already_used | The customer used its trial |

### Get a subscription

`GET /subscriptions/{id}`

Returns the subscription with its add-ons, status and current term dates.

### List subscriptions

`GET /subscriptions`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| customer_id | query | string | no | Subscriptions of one customer |
| status | query | string | no | Filter by status |

### Update quantity or auto-renewal

`PATCH /subscriptions/{id}`

Increases apply immediately and are prorated. On `P1Y` and `P3Y` terms decreases are accepted only within 7 days of the start or renewal date; otherwise schedule them for renewal (see Scheduled changes).

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| quantity | integer | no | New quantity |
| auto_renew | boolean | no | Turn auto-renewal on or off |

**Example request**

```json
{
  "quantity": 150
}
```

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "active",
  "quantity": 150,
  "proration": {
    "amount": 82.33,
    "currency": "USD"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | decrease_not_allowed | Decrease outside the 7-day window on an annual or 3-year term |

### Upgrade or downgrade the edition

`POST /subscriptions/{id}/change-plan`

Upgrades (for example `BM-EP-STD` to `BM-EP-ADV`) apply immediately with proration. Downgrades are scheduled for the next renewal and returned as a scheduled change.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| target_sku | string | yes | SKU listed in `upgrade_to` or `downgrade_to` |
| quantity | integer | no | New quantity; default is the current one |

**Example request**

```json
{
  "target_sku": "BM-EP-ADV"
}
```

**Example response**

```json
{
  "id": "sub_3MZ81",
  "sku": "BM-EP-ADV",
  "status": "active",
  "effective": "immediate"
}
```

### Suspend a subscription

`POST /subscriptions/{id}/suspend`

Stops inspection for the customer, for example for non-payment. Billing continues while suspended.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reason | string | no | `non_payment`, `customer_request` or `other` |

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "suspended"
}
```

### Resume a subscription

`POST /subscriptions/{id}/resume`

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "active"
}
```

### Cancel a subscription

`POST /subscriptions/{id}/cancel`

`P1M` subscriptions stop at the end of the current month. `P1Y` and `P3Y` subscriptions cancelled within 7 days of the start or renewal date stop immediately with a full refund; otherwise they move to `pending_cancellation` until the end of the term. Add-ons are cancelled with the subscription.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reason | string | no | Free text |

**Example response**

```json
{
  "id": "sub_3MZ81",
  "status": "pending_cancellation",
  "effective_date": "2027-10-01",
  "refund": null
}
```

### Convert a trial to a paid subscription

`POST /subscriptions/{id}/convert-trial`

Converts a trial in progress to a paid subscription without interrupting the service. Term and billing frequency are required.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| term | string | yes | `P1M`, `P1Y` or `P3Y` |
| billing_frequency | string | yes | `monthly` or `upfront` |
| quantity | integer | no | Default is the trial quantity |

**Example response**

```json
{
  "id": "sub_9TR22",
  "status": "active",
  "trial": false,
  "term": "P1Y"
}
```

## 7. Scheduled changes

_Quantity, term and edition changes applied at renewal._

Changes that are not allowed mid-term (decreases and downgrades on annual and 3-year terms, term changes) can be scheduled for the next renewal. One scheduled change per subscription is allowed; it can be updated or deleted until the day before renewal.

### Schedule a change at renewal

`POST /subscriptions/{id}/scheduled-changes`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| quantity | integer | no | Quantity from the renewal date |
| term | string | no | New term |
| billing_frequency | string | no | New billing frequency |
| target_sku | string | no | Edition from the renewal date |

**Example request**

```json
{
  "quantity": 90,
  "term": "P1M"
}
```

**Example response**

```json
{
  "id": "chg_44MV",
  "subscription_id": "sub_3MZ81",
  "apply_on": "2027-10-02",
  "quantity": 90,
  "term": "P1M",
  "status": "scheduled"
}
```

### Update a scheduled change

`PUT /subscriptions/{id}/scheduled-changes/{change_id}`

### Delete a scheduled change

`DELETE /subscriptions/{id}/scheduled-changes/{change_id}`

## 8. Add-ons

_Attach, change and remove Archiving and Awareness Training._

Add-ons attach to an Email Protection subscription and share its term and renewal date. Their quantity cannot exceed the subscription quantity.

### Add an add-on

`POST /subscriptions/{id}/addons`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| sku | string | yes | `BM-ARC` or `BM-SAT` |
| quantity | integer | yes | At most the subscription quantity |

**Example request**

```json
{
  "sku": "BM-SAT",
  "quantity": 150
}
```

**Example response**

```json
{
  "id": "add_80XC",
  "sku": "BM-SAT",
  "quantity": 150,
  "status": "provisioning"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | addon_not_compatible | The add-on is not available for this edition |
| 422 | addon_quantity_exceeds_base | Quantity above the subscription quantity |

### Change add-on quantity

`PATCH /subscriptions/{id}/addons/{addon_id}`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| quantity | integer | yes | New quantity |

### Remove an add-on

`DELETE /subscriptions/{id}/addons/{addon_id}`

The add-on stops at the end of the current billing period.

## 9. Mailboxes and console access

_Assign protection to users, enable or disable them, and open the customer console._

Mailboxes are discovered from the customer's mail platform. By default every licensed mailbox is protected up to the subscription quantity; use these endpoints to choose which ones.

### List mailboxes

`GET /customers/{id}/mailboxes`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| status | query | string | no | `protected`, `unprotected` or `disabled` |
| search | query | string | no | Address or display name |

**Example response**

```json
{
  "data": [
    {
      "id": "mbx_1A2B",
      "address": "avery.cole@northwindhealth.example",
      "display_name": "Avery Cole",
      "status": "protected",
      "products": [
        "BM-EP-ADV",
        "BM-ARC"
      ]
    }
  ],
  "total": 148
}
```

### Protect a mailbox

`POST /customers/{id}/mailboxes/{mailbox_id}/protect`

Assigns a licence of the given product to the mailbox.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| sku | string | yes | Product to assign |

### Remove protection from a mailbox

`POST /customers/{id}/mailboxes/{mailbox_id}/unprotect`

### Disable a mailbox

`POST /customers/{id}/mailboxes/{mailbox_id}/disable`

Blocks the user from the quarantine portal. Use `/enable` to restore.

### Open the customer console

`POST /customers/{id}/console-sessions`

Returns a one-time sign-in link to the customer's management console, valid for 5 minutes.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| email | string | yes | Administrator signing in |

**Example response**

```json
{
  "url": "https://console.bastionmail.example/sso/one-time-link",
  "expires_at": "2026-10-02T09:20:00Z"
}
```

## 10. Order validation and policies

_Check an order before placing it, and the commercial rules the API enforces._

Send any order with `"dry_run": true` to check it against the rules below without placing it. The response lists every violation, so your storefront can stop an invalid order before checkout.

```json
{
  "valid": false,
  "violations": [
    {"code": "quantity_below_minimum", "field": "quantity", "message": "Email Protection requires at least 5 mailboxes."}
  ]
}
```

| Rule | Applies to | Error code |
| --- | --- | --- |
| Minimum 5 mailboxes | `BM-EP-STD`, `BM-EP-ADV` | `quantity_below_minimum` |
| Maximum 50,000 mailboxes per subscription | All mailbox products | `quantity_above_maximum` |
| One active subscription per product family and customer | Email Protection, DMARC Manager | `subscription_exists` |
| Quantity decrease only within 7 days of start or renewal | `P1Y`, `P3Y` terms | `decrease_not_allowed` |
| Cancellation with refund only within 7 days | `P1Y`, `P3Y` terms | returned as `refund: null` |
| Add-on quantity at most the base quantity | `BM-ARC`, `BM-SAT` | `addon_quantity_exceeds_base` |
| One trial per customer, up to 100 mailboxes | Email Protection | `trial_already_used` |
| `P3Y` term only for the Advanced edition | `BM-EP-ADV` | `term_not_available` |

## 11. Webhooks

_Lifecycle events pushed to your endpoint._

Register an HTTPS endpoint to receive events. Each delivery is signed with HMAC-SHA256 of the body in the `X-Bastion-Signature` header, using the endpoint secret. Failed deliveries are retried with exponential backoff for 24 hours.

### Register an endpoint

`POST /webhooks`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| url | string | yes | HTTPS URL |
| events | array | yes | Event types, or `*` |

| Event | Sent when |
| --- | --- |
| `subscription.activated` | Provisioning completed |
| `subscription.failed` | Provisioning failed |
| `subscription.updated` | Quantity, edition or auto-renewal changed |
| `subscription.suspended` / `subscription.resumed` | Status changed |
| `subscription.cancelled` | Service stopped |
| `subscription.renewed` | Term renewed |
| `scheduled_change.applied` | A scheduled change was applied at renewal |
| `trial.expiring` | A trial ends in 7 days |
| `customer.deleted` | Customer data purged |

```json
{
  "id": "evt_0F3K",
  "type": "subscription.activated",
  "created_at": "2026-10-02T09:15:02Z",
  "data": {"subscription_id": "sub_3MZ81", "customer_id": "cus_8HD2LQ", "external_ref": "15FB8D75-6EA1-4824-803A-4DB961D06184"}
}
```

## 12. Statements

_Monthly partner statement for reconciliation._

Bastionmail products are charged at a fixed price per unit for each billing period. The monthly statement lists every charge per customer and subscription, including prorations, so you can reconcile your own invoices.

### Get a monthly statement

`GET /billing/statements/{period}`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| period | path | string | yes | Month as `YYYY-MM` |
| customer_id | query | string | no | Lines of one customer |

**Example response**

```json
{
  "period": "2026-10",
  "currency": "USD",
  "status": "final",
  "lines": [
    {
      "customer_id": "cus_8HD2LQ",
      "subscription_id": "sub_3MZ81",
      "sku": "BM-EP-ADV",
      "description": "Email Protection Advanced, annual term, monthly billing",
      "quantity": 150,
      "unit_price": 2.73,
      "amount": 409.5,
      "type": "recurring"
    }
  ],
  "total": 409.5
}
```

---

© 2026 Bastionmail Security, Inc.. Partner API support: partners@bastionmail.example.
