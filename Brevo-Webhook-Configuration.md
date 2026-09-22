# Brevo Webhook Configuration

> **DRAFT** — configured and verified on test.elanregistry.org. Production webhook
> registration is deferred to v2.30.6 (issue #2088).
>
> **Last Updated**: 2026-09-22 | **Applies to**: v2.30.2+ (bounce & delivery-status detection)
>
> Part of the [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) documentation.
>
> For verified transport/payload behavior (auth header, `$_SERVER` key, batching,
> source IPs, latency), see
> [EMAIL_SYSTEM.md § Brevo Webhooks — Verified Behaviour (#1871)](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md#brevo-webhooks--verified-behaviour-1871).
> This page covers only how to configure the webhook in Brevo's dashboard — one
> config per environment (test, prod).

## Where

Brevo dashboard → **Plugins & Integrations → Webhooks**. Two tabs exist —
**Outbound webhook** and **Inbound webhook**. Registry uses **Outbound**
(Brevo → our endpoint); **Inbound** is a Pro-gated feature we don't use.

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

- **URL**: the receiving endpoint, e.g.
  `https://test.elanregistry.org/spike-1871/capture.php?k=<token>`. Production
  config should point at the real bounce-detection endpoint (#1887), not the
  spike capture script.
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
- **Events**: every event under Transactional email is enabled by default
  when the category is picked:

  | Event | Registry relevance |
  | --- | --- |
  | Hard bounced | Yes — permanent delivery failure, drives bounce handling |
  | Soft bounced | Yes — temporary failure |
  | Blocked | Yes — suppression-list hit (see the account-level suppression list note below) |
  | Complaint | Yes — recipient marked as spam |
  | Delivered | Yes — confirms successful delivery |
  | Opened / Unique opened / First opening | Low value — unreliable due to Apple Mail Privacy Protection / Gmail image-proxy prefetching (see EMAIL_SYSTEM.md) |
  | Clicked | Not currently used |
  | Sent / Loaded by proxy / Unsubscribed / Error / Invalid / Deferred | Not currently used, but harmless to leave on |

  There is no per-event opt-out step in the wizard beyond the toggle switches
  shown per row — leaving all Transactional email events on is simplest and
  matches what the spike captured against.

- Click **Activate webhook** to finish.

![Step 3 — Actions, Transactional email events with all toggles on](images/brevo-webhook/step3-actions-events.png)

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
- Name them so they're distinguishable in the webhook list (Brevo shows name
  + URL, no environment tag).
- Brevo's plan supports up to 40 outbound webhooks (marketing + transactional
  combined) — two is nowhere near the limit.

## Related

- Suppression list: Brevo also maintains an account-level transactional
  suppression list (`GET /v3/smtp/blockedContacts`) independent of the
  webhook — addresses that hard-bounced or complained *before* any webhook
  existed live there and won't re-fire a `Blocked` event on next send unless
  re-added. See issue #1888 for reading it into the Registry.
- **AbstractCronJob guarding** (#2090): All cron jobs — including the
  verification email send batch job (`send_verification_batch`) registered in
  v2.30.3 — are gated by the site-wide verification switch, not just webhook
  consumers. The webhook itself is not gated; only what consumes its events is.
- [EMAIL_SYSTEM.md](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md) —
  payload shapes, source IP ranges, and everything observed about how events
  actually arrive.

---

**Last Updated**: 2026-09-22
**Applies to Versions**: v2.30.2+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed against test.elanregistry.org; production webhook registration deferred to v2.30.6 (#2088)

**Previous**: [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) | **Home**: [Home](Home) | **Next**: [Key User Flows](Key-User-Flows)
