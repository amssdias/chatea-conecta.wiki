# Email Notifications – Pro Subscription

This page summarizes the emails currently used in the `003-user-pro` branch.

## How emails are sent

Custom Pro emails are defined in:

`apps/subscriptions/emails.py`

They are sent as HTML emails using:

- `EmailMultiAlternatives`
- `DEFAULT_FROM_EMAIL`
- HTML templates from `apps/subscriptions/templates/subscriptions/emails/`

Before sending, the user email is validated. If the user is missing, has no email, or has an invalid email, the email is not sent.

## Email flow

Stripe webhooks do not send invoice emails directly.

The flow is:

1. Stripe webhook is received.
2. Subscription status is updated.
3. A `StripeInvoiceNotification` record is created or reused.
4. After the database transaction commits, a Celery task sends the email.
5. The notification is marked as `sent`, `failed`, or `skipped`.

## Emails sent

| Email | Trigger | Conditions | Purpose |
|---|---|---|---|
| **Pro payment success** | Stripe `invoice.paid` webhook | The invoice belongs to a valid Stripe customer/subscription, the local subscription is marked as active, and the invoice notification is pending or failed. | Confirms that the Pro payment was processed and Pro access is active. Includes invoice link when available. |
| **Pro payment failed** | Stripe `invoice.payment_failed` webhook | The invoice belongs to a valid Stripe customer/subscription, the local subscription is updated with the failed payment status, and the invoice notification is pending or failed. | Warns the user that the Pro renewal payment failed and asks them to update payment details. Includes invoice link when available. |
| **Password reset email** | User submits the password reset form | Handled by Django auth password reset flow. | Sends the user a secure link to reset their Chatea Conecta password. |

## Email implemented but not currently triggered

| Email | Status | Purpose |
|---|---|---|
| **Pro subscription canceled** | The function exists in `apps/subscriptions/emails.py`, but no current flow calls it yet. | Intended to tell the user that their Pro subscription ended and their account is now on the free plan. |

## Notes

- Invoice emails are idempotent through `StripeInvoiceNotification`.
- Already sent notifications are not sent again.
- Failed or pending notifications can be retried.
- Unknown invoice email types are marked as `skipped`.