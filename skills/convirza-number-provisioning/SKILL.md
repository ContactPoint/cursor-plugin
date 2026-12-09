---
name: convirza-number-provisioning
description: Provision and route Convirza tracking phone numbers, including first-time setup for new customers. Use when someone is getting started ("how do I create a tracking number", "I have three billboards and need numbers"), or wants to find, add, release or audit a phone number, set up or change call forwarding and call flows, configure geographic routing, or set up Dynamic Number Insertion for website call tracking. Involves adding real numbers from a carrier and changing where live calls ring.
---

# Convirza number provisioning and routing

Adding a number takes a real number from the carrier into the account and changes what happens to real inbound calls. Every write in this skill is confirmed with the user before it is issued, and every ID is looked up rather than guessed.

## Workflow — first-time setup (new customer)

New customers describe their marketing, not our objects: "I have three billboards in Salt Lake City", "how do I get a tracking number?", "set up my account". They do not know the words campaign, route or org unit. Lead them.

1. **Answer "how do I…?" by offering to do it.** One or two sentences on what it involves, then "Want me to set it up now?" Do not hand back portal click-paths for something these tools can do.
2. **Ask a short set of questions, all in one message** (skip any the user already answered):
    - What are you promoting, and where does each ad run? (each billboard, mailer, radio spot or web page that needs its own number)
    - Which city or area code should the numbers be local to?
    - Where should calls ring? (a main line, or a different line per location)
    - Do you group your marketing into campaigns today, and do you run Google Ads or other online ads?
3. **Translate the answers into a plan and show it as a table** before any write: one campaign for the initiative (e.g. "Fall Billboards 2026"), one tracking number per placement, a route name per placement ("Billboard – I-15 North"), the ad source by name (billboards are "Offline / Outdoor", mailers "Offline / Direct Mail", radio "Offline / Radio"), the area code and the forward-to number. Say that each number is a real carrier number added to their account.
4. **City → area code.** `find_available_numbers` has no city filter. Search the city's area code with `npa` (Salt Lake City → `npa` "801") and tell the user which code you searched. Do not use `match` "801*" for this: carrier results match those digits anywhere in the number. No results → try the city's other area code (801 → 385), then offer toll-free (`npa` "888"); never switch codes silently.
5. **Execute the approved plan in order:** `create_campaign` (in the named group, or the user's own) → per placement `find_available_numbers` → `reserve_phone_number` → `create_tracking_number` with the campaign. Approval of a plan that names every number and destination covers those writes; anything that changes after approval (a number was taken, a different area code) goes back to the user first. Each write runs once.
6. **Google Ads and other online ads.** This connector cannot connect a Google Ads account or import PPC campaigns. If they run Google Ads, say so plainly and point them to the Convirza portal (Integrations → Google Ads) for the connection; for GA4, give the portal steps from the convirza-integrations skill. What you can do here: add a campaign and a tracking number with the Google / Paid ad source, then website call tracking on that number (`create_dni_setting` needs an active route first) so callers from their ads see it.
7. **Close with a summary table** (placement, number, rings to, campaign) and next steps: calls show up in `list_calls`; offer to add teammates (`convirza-account-administration`) or website call tracking.

Account creation, plans and billing are not handled here — if they are signed in, the account already exists. Send plan or billing questions to Convirza support.

## Workflow — launching a new tracking number

1. **Pick the org unit.** If the user named no group, skip this: `create_tracking_number` uses their own group when `org_unit_id` is left out. If they named one, pass its name as `group` (or its `org_unit_id`) and confirm the group with the user by name. A named campaign goes in as `campaign` (its exact name), looked up in that group.
2. **Check the campaign, only if the user named one.** Usually skip: pass its name as `campaign` to `create_tracking_number` and a missing campaign comes back as an error with the close matches. Call `list_campaigns` only when the user is unsure it exists. With no campaign named, a default campaign is used. If the campaign the user named is missing, offer `create_campaign` (see the `convirza-insights-and-campaigns` skill) before provisioning, so the first call is attributed correctly.
3. **Search inventory.** `find_available_numbers` with `npa` for an area code ("801") or a toll-free prefix ("888"), or `state` + `rc` (rate center, e.g. "UT" + "SALT LAKE"). Use `match` only to find a specific digit pattern: for carrier numbers it matches the digits anywhere, even with a trailing `*`. `match` cannot be combined with the others. Present the candidates as a table and let the user pick.
4. **Confirm, then add.** Restate the exact number, the org unit and the intended destination, and wait for an explicit yes. Then call `reserve_phone_number` **once** with `phone_numbers: [{ number, source }]`, copying both values from the search result. This adds a real number from the carrier; usage follows the account's current Convirza plan, managed in the Convirza portal — send plan or usage questions there. Never retry on an apparent timeout without first checking `list_phone_numbers` (added numbers land there as reserved). Each added row returns `number_id`.
5. **Attach routing.** `create_tracking_number` with `provisioned_route_name`, `group` or `org_unit_id` (only when the user named a group), `campaign` or `campaign_id` (only when they named a campaign), `ad_source` (the ad source name, e.g. "Google / Paid"; `ad_source_id` also works if known), `routing_configuration` (`{ routing_type: "simple", config: { ringto: "<10 digits>" } }` for plain forwarding) and `phone_numbers: [{ phone_number, phone_number_id }]` for the number just added (`phone_number_id` = the `number_id` returned by `reserve_phone_number`; the route cannot be created without a number). Without a route a provisioned number has no behaviour.
6. **Explain.** The create result is the new route; describe from it, in plain words, what a caller dialling that number will now experience. Do not read it back.

## Workflow — auditing what exists

1. `list_tracking_numbers` — every routing configuration and its status.
2. `list_phone_numbers` with `status` "in_use" and with the default `status` "reserved" — the number inventory.
3. Reconcile the three and flag: routes with no forwarding destination (`routing_configuration.config.destination` in read responses), inactive routes still holding a number, and provisioned numbers attached to no route.
4. `list_tracking_numbers` with an `id` for detail on anything suspicious. Recommend fixes; change nothing without approval.

## Workflow — geographic routing

A **geo location** holds the geographic rule; **location routes** inside it point at destinations. Read the existing setup with `list_geo_locations` and `list_geo_routes` before adding to it, then `create_geo_location` followed by `create_geo_route` — each confirmed separately.

## Workflow — website call tracking (DNI)

`list_dni_settings` first, always. `update_dni_setting` is a **full replacement (PUT)** — read the current values and merge them yourself, or you will silently blank fields. DNI changes what real visitors see on a live website, so confirm before writing.

## Tools

| Goal | Tool | Write? |
| --- | --- | --- |
| Find available numbers | `find_available_numbers` | read (carrier inventory) |
| Number inventory | `list_phone_numbers` (`status` "reserved" or "in_use") | read |
| Add a tracking number | `reserve_phone_number` | **write — real carrier number** |
| Release a number | `release_phone_number` | **destructive** |
| List / read routing | `list_tracking_numbers` (with `id` for one route) | read |
| Create routing | `create_tracking_number` | write |
| Change routing | `update_tracking_number` (send only the fields to change) | write |
| Delete routing | `delete_tracking_number` | **destructive** — any routing type; the number stays in the account as reserved |
| Move a number to another campaign | `update_tracking_number` with `destination_campaign_id` + `source_campaign_id` | **destructive** — moves the number to another campaign (and group, if different); pool and DNI numbers refused |
| Geo rules | `list_geo_locations`, `create_geo_location`, `update_geo_location`, `delete_geo_location` | mixed |
| Geo destinations | `list_geo_routes`, `create_geo_route`, `update_geo_route`, `delete_geo_route` | mixed |
| Website tracking | `list_dni_settings` (`view` "snippet": read-only code to paste into the site), `create_dni_setting`, `update_dni_setting` (**PUT — full replace**), `delete_dni_setting` | mixed |
| Call flow audio | `list_media_prompts`, `delete_media_prompt` | mixed |

Writes require Admin or Standard role.

## When to decline or ask first

- **Always confirm before adding a number.** State the number, the org unit and that this takes a real number from the carrier into the account.
- **Always confirm before deleting a route or releasing a number.** Live calls stop arriving; a released number generally cannot be recovered.
- **Read before any PUT.** `update_dni_setting` and `update_call_action_template` overwrite every field. Fetch current values first and show the user the diff.
- **Decline** to point a tracking number at a destination the user has not explicitly given you — never infer a forwarding number from a call record.
- **Decline** to add numbers in bulk, or in volume across many area codes, without a stated business purpose and an explicit per-batch confirmation.
- **Call each write exactly once.** A success response means it happened; verify with the matching `list_*` tool and the record's `id` instead of retrying.

See `references/routing-model.md` for how numbers, routes, campaigns and org units fit together.

## Common issues

| Issue | What to do |
| --- | --- |
| 401 Unauthorized | The session expired. Ask the user to reconnect the Convirza connector, then retry once |
| 403 on a write | The connected user's role is Read Only. Writes need Admin or Standard; say which, don't try another tool |
| `reserve_phone_number` seemed to time out | Check `list_phone_numbers` (added numbers land there as reserved) before any retry |
| A move (`update_tracking_number` with `destination_campaign_id`) is refused | Pool and DNI numbers cannot be moved |
| DNI fields went blank after an update | `update_dni_setting` is a full PUT. Re-read the setting and re-supply every field |
