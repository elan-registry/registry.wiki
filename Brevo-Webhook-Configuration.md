# Brevo Webhook Configuration

> **DRAFT** — configuration is verified on test.elanregistry.org. Production
> registration status needs verification.
>
> **Last Updated**: 2026-10-19 | **Applies to**: v2.30.2+ (bounce & delivery-status detection)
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

**Last Updated**: 2026-10-19
**Applies to Versions**: v2.30.2+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Test configuration is verified. Production registration status needs verification.

**Previous**: [External Integrations and Infrastructure](External-Integrations-and-Infrastructure) | **Home**: [Home](Home) | **Next**: [Key User Flows](Key-User-Flows)
