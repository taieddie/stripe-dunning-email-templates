# Stripe Dunning Email Templates

Copy-paste failed payment and declined credit card email templates for SaaS founders running on Stripe Billing, plus a structured Stripe webhook reference for involuntary churn recovery.

Want to automate these sequences with idempotent webhook delivery, custom Reply-To domains, and 1-click Stripe Hosted Invoice update links? Check out [RenewalRescue](https://renewalrescue.com) or test the live interactive customizer on [Stripe Failed Payment Email Templates](https://renewalrescue.com/stripe-failed-payment-email-templates).

## 5-Stage Dunning Sequence

| Stage | Trigger | File | Copy-Paste Subject Line |
| :--- | :--- | :--- | :--- |
| Day 0 | First soft decline | [`templates/day-0-soft-decline.md`](templates/day-0-soft-decline.md) | `Action needed: your {{merchant_name}} renewal did not go through` |
| Day 1 | Hard decline (`expired_card`) | [`templates/day-1-expired-card.md`](templates/day-1-expired-card.md) | `Update your card on file for {{merchant_name}} ({{amount}})` |
| Day 3 | Second retry window | [`templates/day-3-reminder.md`](templates/day-3-reminder.md) | `Quick reminder: update payment method for {{merchant_name}}` |
| Day 7 | Grace period warning | [`templates/day-7-grace-period.md`](templates/day-7-grace-period.md) | `Keep your {{merchant_name}} workspace active - update billing` |
| Day 14 | Final retry before pause | [`templates/day-14-final-notice.md`](templates/day-14-final-notice.md) | `Final reminder: {{merchant_name}} subscription payment failed` |

## Stripe Webhook Reference

See [`reference/stripe-webhook-events.json`](reference/stripe-webhook-events.json) for key `invoice.payment_failed` decline codes (soft declines vs hard declines) and idempotency keys to avoid sending duplicate emails during Stripe webhook retries.

## Related Guides

- [Failed Payment Email Templates & Subject Lines](https://renewalrescue.com/stripe-failed-payment-email-templates)
- [Credit Card Declined Email Template](https://renewalrescue.com/credit-card-declined-email-template)
- [Stripe Failed Payment Recovery Guide](https://renewalrescue.com/stripe-failed-payment-recovery)
- [Stripe Involuntary Churn Guide](https://renewalrescue.com/stripe-involuntary-churn)

## License

MIT License.
