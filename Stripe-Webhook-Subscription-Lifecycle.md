# Stripe Webhook Subscription Lifecycle

## Purpose

This page explains the responsibility of each Stripe webhook event used to keep `UserSubscription` synchronized with Stripe.

The project does not rely on the Checkout success page as the source of truth.  
Webhook events update the local subscription state.

## Main Rule

```text
checkout.session.completed
→ map Stripe IDs

invoice.paid
→ activate or renew Pro access

invoice.payment_failed
→ mark payment issue and notify user

customer.subscription.updated
→ sync Stripe subscription state

customer.subscription.deleted
→ revoke Pro access
```

Webhook events can arrive out of order, so handlers should be defensive.

For example, `invoice.paid` should also update `stripe_subscription_id`, even if `checkout.session.completed` normally does it first.

## Local Subscription Strategy

The project keeps one `UserSubscription` row per user.

The same local row is reused if the user cancels and later subscribes again.

```text
First subscription:
sub_123 → canceled

New subscription:
sub_456 → active
```

When a new Stripe subscription is created, the local `stripe_subscription_id` is updated.

The `stripe_customer_id` should normally stay the same for the same user.

## Event Responsibilities

### `checkout.session.completed`

Used to map the local user to Stripe objects.

Handler should:

- verify it is a subscription Checkout Session
- save `stripe_customer_id`
- save `stripe_subscription_id`

Handler should not:

- send payment success emails
- be the only event that activates Pro access

## `invoice.paid`

Used as the main payment success event.

This event covers:

- first subscription payment
- monthly renewals
- successful retries after failed payments

Handler should:

- get `stripe_customer_id` from the invoice
- get `stripe_subscription_id` from the invoice
- retrieve the Stripe Subscription object
- mark local subscription as `active`
- update billing dates
- send payment success email once per invoice

Important: this handler should also update `stripe_subscription_id`, in case it arrives before `checkout.session.completed`.

## `invoice.payment_failed`

Used when Stripe could not collect payment.

Handler should:

- mark local subscription as `past_due`
- send payment failed email once per invoice
- avoid creating a second subscription automatically

Do not immediately delete the subscription. Stripe may retry the payment.

## `customer.subscription.updated`

Used to sync subscription lifecycle changes.

Handler should update:

- `status`
- `current_period_end`
- `cancel_at_period_end`
- `canceled_at`
- `ended_at`

If `cancel_at_period_end=True`, do not revoke Pro access immediately.  
The user usually keeps access until `current_period_end`.

## `customer.subscription.deleted`

Used when the subscription actually ended.

Handler should:

- mark local subscription as `canceled`
- set cancellation/end dates
- revoke Pro access
- keep the old `stripe_subscription_id` for traceability

Do not clear `stripe_customer_id`.

If the user subscribes again later, Checkout creates a new Stripe subscription ID.

## Field Rules

### `stripe_customer_id`

Stable Stripe customer for the local user.

Usually created before Checkout and reused.

### `stripe_subscription_id`

Current/latest Stripe subscription.

Can change if the user cancels fully and subscribes again.

### `started_at`

Represents when the current Stripe subscription started.

Update it when the Stripe subscription ID changes, or when it is empty.

```python
subscription_changed = (
    user_subscription.stripe_subscription_id
    != subscription_sync.stripe_subscription_id
)

if subscription_changed or not user_subscription.started_at:
    user_subscription.started_at = subscription_sync.started_at
```

### `current_period_end`

Used to know until when the user has paid access.

Important for cancellations and `past_due` handling.

### `cancel_at_period_end`

Means cancellation is scheduled, not finished.

Do not remove Pro access immediately.

### `ended_at`

Represents when the subscription actually ended.

Usually set from `customer.subscription.deleted`.

## Idempotency

Stripe can retry webhook events.

The project prevents duplicate processing with:

- `StripeWebhookEvent` for webhook event IDs
- `StripeInvoiceNotification` for invoice email notifications

Invoice emails are deduplicated by:

```text
stripe_invoice_id + email_type
```

## Final Map

```text
checkout.session.completed
→ save Stripe customer/subscription IDs

invoice.paid
→ activate or renew Pro access
→ update billing dates
→ send payment success email

invoice.payment_failed
→ mark payment issue
→ send payment failed email

customer.subscription.updated
→ sync lifecycle fields

customer.subscription.deleted
→ mark canceled
→ revoke Pro access
```