---
name: convirza-integrations
description: Wire Convirza into other systems — webhooks, event subscriptions and automated call action templates. Use when someone wants Convirza to notify an external endpoint about calls or messages, review or remove existing webhook and subscription configuration, or set up automated triggers and actions on calls. Also use when someone asks how to connect Google Analytics (GA4), Google Ads or Microsoft Ads — those are set up in the portal and this skill has the steps.
---

# Convirza integrations

These tools send Convirza data to systems outside the account. Getting an endpoint or an event filter wrong leaks data to the wrong place, so read the current state first and confirm every write.

## Two ways to send data out — pick the right one

| | Call webhook | Event subscription |
| --- | --- | --- |
| Set up with | Create the webhook in the Convirza portal, then `create_call_action_template` with `triggerName` "webhook" and `triggerValues` ["<webhook_id>"] | Create it in the Convirza portal: one entity type and its event types (add, update, delete) |
| Fires when | A call matches the template's rules | A record of that entity type (Calls, Users, Campaigns, Numbers…) is added, updated or deleted |
| Payload | Call data, plus optional DNI logs, indicator scores, IVR keypresses, data append and `static_parameters` | The event: `event_type`, `entity_id`, the entity data, `delivery_timestamp`, `idempotency_key` |
| Signed | **No.** Authenticate with HTTPS plus a shared token in `static_parameters` | **Yes** — `X-Webhook-Signature` is a hex HMAC-SHA256 of the raw body, keyed with the subscription's signing secret |
| On create | Nothing is sent | Convirza sends a test request first; creation fails unless the endpoint answers 2xx within 5 seconds |
| Failures | Retried, then an error email | 3 attempts in total; after the third failure the subscription is **disabled** and the billing Admin is emailed |

A webhook on its own does nothing: it only fires when a call action template points at it.

## Workflow

1. **Inventory before adding.** `list_webhooks` and `list_event_subscriptions` together. Duplicate delivery to the same endpoint is a common and confusing failure — show the user what is already configured before proposing anything new.
2. **New endpoints are set up by the user in the Convirza portal.** Tell them what to enter there (an HTTPS endpoint they own, the events they want, a name) and that it will send Convirza call and message data to that system. Never ask for or pass on credentials for the receiving system.
3. **Before any write here** (`delete_webhook`, `delete_event_subscription`), show exactly what will change and wait for an explicit yes.
4. **Webhooks are created and edited in the Convirza portal**, not through this connector. Say so once and point the user to the portal; here you can review them with `list_webhooks` (with an `id` for one webhook in full) and remove one with `delete_webhook`. Credential-looking static parameters and URL query strings come back hidden.
5. **Subscriptions** are also created in the Convirza portal; here you can list them and delete one (Admin).
6. **Call action templates** attach triggers and actions to call handling. `create_call_action_template` creates; **`update_call_action_template` is a full PUT** — its name says update and it replaces triggers and actions wholesale. Fetch and re-supply everything, or automation silently disappears.

## Tools

| Goal                            | Tool                                                                   | Write?                                            |
| ------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------- |
| Webhook inventory               | `list_webhooks`                                                        | read                                              |
| Create or change a webhook      | Convirza portal (not available in this connector)                      | —                                                 |
| Stop a webhook                  | `delete_webhook`                                                       | **destructive** (soft delete; future events stop) |
| Event subscriptions             | `list_event_subscriptions`                                             | read                                              |
| Subscribe                       | Convirza portal (not available in this connector)                      | —                                                 |
| Unsubscribe                     | `delete_event_subscription`                                            | write — Admin                                     |
| Call automation                 | `create_call_action_template`, `update_call_action_template` (**PUT**) | write                                             |
| API credentials for the far end | see the `convirza-account-administration` skill                        | —                                                 |

## Google Analytics (GA4) — set up in the portal

This connector cannot connect GA4 (or Google Ads / Microsoft Ads). Say so once, then walk the user through the portal so they do not have to work it out themselves:

1. **In Google Analytics** (Admin → Data streams → their website stream): copy the **Measurement ID** (looks like "G-XXXXXXXXXX"), then open **Measurement Protocol API secrets** → **Create** and copy the secret value.
2. **In the Convirza portal**, signed in to the group the calls belong to: **Integrations** → **Google Analytics** card → **Connect**.
3. Fill in **Measurement ID** and **API secret** (both required). The ID must be "G-" plus 10 letters or digits, or it is rejected.
4. Optional fields: **Minimum call duration (sec)** to skip short calls, **Custom dimension index / name** to send the call outcome as a GA4 dimension, and the **Send for calls** / **Send for tracking numbers** toggles. Turn on **Send for calls** if they want every call sent as an event.
5. Click **Connect**. The card shows Connected; to change values later open it again and use **Save Changes**, or **Disconnect** to stop sending.
6. **Verify**: there is no test button. Have them place a call to one of their tracking numbers, then check **Realtime** (or DebugView) in GA4 for the call event; `list_calls` for the same window shows the call Convirza recorded. GA4 can take a few minutes to show events, and marking the event as a **key event** in GA4 is done in Google Analytics, not Convirza.

Each group connects its own GA4 property, so a multi-location account repeats steps 2–5 in each location group that reports to a different property. Never ask the user to paste the API secret into chat — it goes only into the portal form.

Google Ads uses the same **Integrations** page (**Google Ads** card → sign in with Google → pick the ad account and map it to a group).

## Verifying an integration

There is no "send test event" tool. To confirm a webhook works, read it back with `list_webhooks` and its `id`, then have the user watch their own endpoint logs while a real call or message arrives — `list_calls` or `list_sms_conversations` for the same window shows what Convirza recorded, which is what the endpoint should have received. Say this plainly rather than implying a test fired.

## When to decline or ask first

- **Decline** to point a webhook at an endpoint the user did not give you explicitly, at a domain they do not control, or at a plain-HTTP URL without saying why that is unsafe.
- **Decline** to put a credential, API key or bearer token into a webhook URL as a query parameter — it will end up in logs at both ends.
- **Decline** to configure delivery of call recordings or transcripts to a third party without the user confirming they have the right to share that content; recordings can contain personal data spoken by callers who never consented to onward transfer.
- **Ask first** before every write, and before `update_call_action_template` show the user which existing fields you are re-supplying.
- **Stop and report** a 403 as a role limitation (subscriptions need Admin).
- **Decline billing requests.** Event subscriptions here are webhook-style notifications, not the customer's Convirza plan. Cancelling a plan, invoices and refunds are not handled by this connector — say so and point the user to Convirza support without calling any subscription tool.

## Common issues

| Issue | What to do |
| --- | --- |
| 401 Unauthorized | The session expired. Ask the user to reconnect the Convirza connector, then retry once |
| A call webhook receives nothing | No call action template triggers it, or no call has matched the rules yet. Check the template, then compare with `list_calls` for the same window |
| Creating a subscription in the portal fails with 400 | The endpoint did not answer 2xx within 5 seconds. Deploy it first, then retry once |
| A subscription stopped delivering | It was disabled after 3 failed attempts. There is no re-enable tool: fix the endpoint, then `delete_event_subscription` and create it again (this issues a new signing secret) |
| Triggers or actions vanished from a call action template | `update_call_action_template` is a full PUT. Fetch the template and re-supply every field |
