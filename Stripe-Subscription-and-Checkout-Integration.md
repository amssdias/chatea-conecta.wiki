# Stripe Subscription & Checkout Integration

## Overview

This project uses **Stripe Checkout** to sell a **Pro subscription**.  
The backend treats **Stripe webhooks as the source of truth** for payment and subscription state (not the success page redirect alone).


## Main Flow

1. User clicks **Go Pro**.
2. Backend creates a Stripe Checkout Session for subscription mode.
3. User is redirected to Stripe Checkout.
4. Stripe redirects user back to:
    - success page, or
    - cancel page.
5. Stripe sends webhook events to the webhook endpoint.
6. Backend processes webhook events, updates local subscription state, and sends billing emails when needed.
7. Idempotency checks prevent duplicate processing if Stripe retries events.


## Important Files

### Checkout + Redirect

- `apps/subscriptions/views/checkout.py`  
    Starts checkout and renders success/cancel pages.
- `apps/subscriptions/services/create_pro_subscription.py`  
    Builds success/cancel URLs and creates the Stripe Checkout Session.
- `apps/integrations/stripe/checkout.py`  
    Stripe API call to create subscription checkout session.
    

### Webhook Endpoint + Dispatch

- `apps/subscriptions/views/webhooks.py`  
    Thin webhook endpoint (`POST`, `csrf_exempt`, signature verification).
- `apps/integrations/stripe/webhooks.py`  
    Stripe webhook signature validation and event construction.
- `apps/subscriptions/services/webhook_handlers.py`  
    Central dispatcher + webhook idempotency handling.
- `apps/subscriptions/webhook_handlers/registry.py`  
    Event-type → handler mapping.
    

### Event Handlers

- `apps/subscriptions/webhook_handlers/checkout.py`
- `apps/subscriptions/webhook_handlers/invoices.py`
- `apps/subscriptions/webhook_handlers/subscriptions.py`
    

### Subscription State + Email

- `apps/subscriptions/services/user_subscription.py`  
    Local subscription updates (active, past_due, canceled, sync from Stripe).
- `apps/subscriptions/emails.py`  
    Billing email functions.
    

### Idempotency Storage

- `apps/subscriptions/models/stripe_webhook_event.py`  
    Stores processed webhook event IDs + status.
- `apps/subscriptions/migrations/0002_stripewebhookevent_stripeinvoicenotification.py`  
    Migration for webhook/idempotency models.
    

## Stripe Checkout

- Checkout session is created in subscription mode with the Pro price ID.
- User linkage uses:
    - `client_reference_id` = local `user.id`
    - `metadata.user_id` = local `user.id`
- If a Stripe customer already exists locally, it is passed when creating checkout.
- Success and cancel pages are UI feedback pages; provisioning is finalized through webhook processing.


## Webhooks

### Endpoint

- Route: `subscriptions/payments/stripe/webhook/`
- Behavior:
    - accepts `POST` only
    - reads raw `request.body`
    - reads `HTTP_STRIPE_SIGNATURE` 
    - validates signature
    - dispatches by event type
    - returns `200` for handled/ignored events, `400` for invalid payload/signature

### Events handled

- **`checkout.session.completed`**  
    Sent after checkout completion.  
    Project verifies it is a subscription checkout and paid status, then links/activates local subscription.
- **`invoice.paid`**  
    Sent when invoice payment succeeds (initial + renewals).  
    Project marks subscription active and sends payment success email (idempotent per invoice ID).
- **`invoice.payment_failed`**  
    Sent when invoice payment fails.  
    Project marks subscription as `past_due` and sends payment-failed email (idempotent per invoice ID).
- **`customer.subscription.updated`**  
    Sent when subscription status/flags change.  
    Project syncs status (`active`, `trialing`, `past_due`, etc.) and `cancel_at_period_end`/period end fields.
- **`customer.subscription.deleted`**  
    Sent when subscription actually ends/cancels.  
    Project revokes Pro access and sends subscription-ended email.
    

## Subscription Status Rules

- `active` / `trialing` → Pro access can remain active.
- `past_due` → payment issue; do not necessarily revoke immediately.
- `unpaid` / `canceled` (and ended/deleted state) → revoke Pro access.
- `cancel_at_period_end=True` → keep Pro until period end; do not revoke immediately.


## Billing Emails

- **Payment successful** email (from `invoice.paid`) with invoice link if available (`hosted_invoice_url` fallback `invoice_pdf`).
- **Payment failed** email (from `invoice.payment_failed`).
- **Subscription ended/canceled** email (from `customer.subscription.deleted`).
- Optional future enhancement: cancellation-scheduled email when `cancel_at_period_end=True`.
    


## Idempotency

- Stripe retries webhook deliveries; duplicate events are expected.
- Project stores webhook event IDs and skips duplicates.
- Invoice email notifications are also deduplicated by invoice ID + email type.
- This prevents duplicate state updates and duplicate emails.
    

## Environment Variables / Settings

Required settings used in this project:

- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`
- `STRIPE_PRO_MONTHLY_PRICE_ID`
- `STRIPE_API_VERSION` (configured constant in settings)
    

(There are also `STRIPE_SUCCESS_URL` / `STRIPE_CANCEL_URL` settings present, but checkout flow currently builds URLs dynamically from request context.)