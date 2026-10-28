# Brevo Webhook Configuration

> **Last Updated**: 2026-10-28 | **Applies to**: v2.30.2+ (bounce & delivery-status detection)
>
> Part of the [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) documentation.
>
> For verified transport/payload behavior (auth header, `$_SERVER` key, batching,
> source IPs, latency), see
> [EMAIL_SYSTEM.md § Brevo Webhooks — Verified Behaviour (#1871)](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md#brevo-webhooks--verified-behaviour-1871).
> This page covers only how to configure the webhook in Brevo's dashboard — one
> config per environment (test, prod).

## Where

In the Brevo dashboard, open **Plugins & Integrations → Webhooks**. The page has
two tabs: **Outbound webhook** and **Inbound webhook**. Registry uses
**Outbound** (Brevo → our endpoint). **Inbound** requires a Pro plan and is not
used by the Registry.

Click **Add webhook** → choose **Outbound webhook** → **Continue**. This
starts a 3-step wizard: **Create outbound webhook → Endpoint → Actions**.

![Webhooks tab under Plugins & Integrations](images/brevo-webhook/webhooks-tab.png)

## Step 1 — Create outbound webhook

- **Name**: identify the environment in the name, e.g. `1871 spike - test env`.
  Brevo has no separate environment field — the name is the only way to tell
  test and prod webhooks apart in the list view. Use a real name like
  `Registry bounce webhook - test` / `- prod`, not the spike's placeholder.

![Step 1 — Create outbound webhook, name field](images/brevo-webhook/step1-create-outbound-webhook.png)

## Step 2 — Endpoint

- **URL**: the webhook receiver (#1887) on that environment:
  `https://test.elanregistry.org/app/api/webhooks/brevo.php` for test, and
  `https://elanregistry.org/app/api/webhooks/brevo.php` for production.
- **Authentication method**: **Token**. This is the only option we use —
  Brevo has no HMAC/signing option (see EMAIL_SYSTEM.md).
- **Token**: a secret string Brevo sends back on every call. Generate a long
  random value per environment (test and prod must use different tokens).
  Brevo transmits it as `Authorization: Bearer <token>` — confirmed arriving
  intact as `$_SERVER['HTTP_AUTHORIZATION']` on our host (A2/LiteSpeed +
  Cloudflare), no `.htaccess` change needed.
- **Add object**: optional extra custom headers (arrive as `HTTP_X_MAILIN_*`
  if the object name starts `X-Mailin-`). Not used in the spike.

![Step 2 — Endpoint, URL and token fields (token value and URL query string redacted)](images/brevo-webhook/step2-endpoint.png)

## Step 3 — Actions (event selection)

- **Event category**: select **Transactional email** — the category the
  Registry's verification/notification mail falls under. (Other categories in
  the picker — Marketing email, Marketing sms, Transactional sms, WhatsApp,
  Loyalty, Push, Cohort, Deals, Meetings, Conversations, Website, Phone,
  Coupon — are all irrelevant to this integration.)
- **Events**: when you pick the category, Brevo turns on every event under
  Transactional email. Turn on only the 7 delivery events below, and turn the
  others off with the toggle in each row. The receiver accepts only delivery
  events (#2359). These are the same 7 events that the registration script
  subscribes to (`CREATE_EVENTS` in
  [brevo-register-webhook.php](https://github.com/elan-registry/registry/blob/main/scripts/spike-1888/brevo-register-webhook.php)).

  | Event | Script name | Setting |
  | --- | --- | --- |
  | Delivered | `delivered` | On — confirms delivery |
  | Soft bounced | `softBounce` | On — temporary failure |
  | Hard bounced | `hardBounce` | On — permanent failure, drives bounce handling |
  | Blocked | `blocked` | On — suppression-list hit (see the suppression list note below) |
  | Invalid | `invalid` | On — address not valid |
  | Complaint | `spam` | On — recipient marked the mail as spam |
  | Unsubscribed | `unsubscribed` | On |
  | Opened / Unique opened / First opening | — | Off — each open writes one `logs` row, and opens are unreliable (Apple Mail Privacy Protection, Gmail image proxy; see EMAIL_SYSTEM.md) |
  | Clicked | — | Off |
  | Sent / Loaded by proxy / Error / Deferred | — | Off — not used |

- Click **Activate webhook** to finish.

The screenshot below is from the spike, with all toggles on. Do not copy its
event settings.

![Step 3 — Actions, Transactional email events (spike screenshot, all toggles on)](images/brevo-webhook/step3-actions-events.png)

## Testing a configured webhook

Each event row has a **⋮** (kebab) menu with **Send test request**:

![Send test request option in an event row's kebab menu](images/brevo-webhook/send-test-request-menu.png)

This goes through a *different* backend than live events — confirmed in the spike to
use `User-Agent: Brevo/1.0` (lowercase `bearer`, not `Bearer`), 2020-era
sample payloads with fields (`template_id`, `X-Mailin-custom`) that don't
appear on live traffic. **Use it only to confirm the URL is reachable and the
token round-trips — never as a payload reference for endpoint development.**
Build against real captured payloads instead (`scripts/spike-1871/` in the
Registry repo, or the field tables in EMAIL_SYSTEM.md).

## Per-environment setup

Brevo is a single account shared across environments — there's no built-in
test/prod separation, so:

- Create **two separate outbound webhooks**, one per environment, each with
  its own endpoint URL and its own token.
- Name them so they're distinguishable in the webhook list (Brevo shows the name
  and the URL, no environment tag).
- Brevo's plan supports up to 40 outbound webhooks (marketing + transactional
  combined) — two is nowhere near the limit.

## Production webhook

Register the production webhook with the script
`scripts/spike-1888/brevo-register-webhook.php`, not with the dashboard
wizard. Production uses this webhook from v2.30.10 (2026-10-28).

- Use `--create --allow-prod`. With `--allow-prod`, the script accepts only
  the exact URL `https://elanregistry.org/app/api/webhooks/brevo.php`. It
  refuses any other host, path, query or scheme, and it refuses test URLs.
- Without `--allow-prod`, `--create` accepts only a URL that starts with
  `https://test.`.
- `--create` does not look for an existing webhook. Delete the old one
  first, or Brevo sends each event two times.

For the full procedure (token, `.env`, list, delete, create, and the event
check), see
[DEPLOYMENT.md, "To register the production webhook"](https://github.com/elan-registry/registry/blob/main/docs/development/DEPLOYMENT.md#migration-that-keys-email-events-by-user-2358).
For the script options, see
[scripts/README.md](https://github.com/elan-registry/registry/blob/main/scripts/README.md#spike-1888brevo-register-webhookphp).

## Related

- Suppression list: Brevo maintains an account-level transactional suppression
  list (`GET /v3/smtp/blockedContacts`) independently of the webhook. Contacts
  on this list do not generate a `Blocked` event on a later send unless an
  operator adds them again. See issue #1888 for Registry integration details.
- **Verification switch scope** (#2090, #2359): the site-wide verification
  switch stops only the verification send batch (`send_verification_batch`).
  The webhook, the reconciliation job, the suppression sync and the retention
  prune write delivery events and flags while the switch is off. To stop all
  event writes in an incident, see
  [EMAIL_SYSTEM.md § Stop Event Writes in an Incident](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md#stop-event-writes-in-an-incident).
- [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md) —
  payload shapes, source IP ranges, and everything observed about how events
  actually arrive.

---

**Last Updated**: 2026-10-28
**Applies to Versions**: v2.30.2+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Test and production configuration are verified (production webhook registered 2026-10-28).

**Previous**: [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) | **Home**: [Home](Home) | **Next**: [Key User Flows](Key-User-Flows)
