---
name: convirza-call-analytics
description: Report on Convirza call activity — volume, outcomes, missed-call recovery and marketing attribution. Use when someone asks about calls, call history, missed or abandoned calls, call recordings or transcripts, which ad source or campaign drove calls, or wants a call report for a date range. Do not use for agent scoring or call quality reviews.
---

# Convirza call analytics

Turn raw Convirza call records into a report someone can act on. Every number in the answer must come from a tool call — never estimate, extrapolate or carry a figure over from an earlier turn.

## Workflow

1. **Fix the window and the scope.** Convert whatever the user said ("this month", "last week") into explicit ISO 8601 UTC `start_date` / `end_date` values and state the window you used in your answer. If they named a team, location or division, pass its name as `group` to `list_calls` (and a named campaign as `campaign`); the tool resolves both and errors with the close matches if a name is unknown or ambiguous. Other tools still need the `org_unit_id` from `list_groups` with `view` "tree".
2. **Pick the right entry tool** for the question:
    - call volume, outcomes, a call log → `list_calls`
    - one specific call → `list_calls` with `call_id`
    - missed or unanswered calls in a date range → `list_calls` with `disposition` = "NO ANSWER" (add BUSY,FAILED to widen)
    - calls the AI flagged as lost opportunities (no date filter) → `get_opportunity_recovery`
    - which campaign drove calls → `list_calls` (each row carries `campaign_name`; filter with `campaign_id`)
    - which web visit, UTM source or gclid drove a call → `get_attribution_engine` (website DNI calls only, no date filter)
    - text conversations rather than voice → `list_sms_conversations`
3. **Mind the range.** `list_calls` has no maximum range; a long range just means more pages, so use `total` for counts rather than paging through everything. Both date params default to the last 7 days when omitted.
4. **Pull detail only where it earns its place.** Add `include=summary,transcription,tags` on `list_calls` with `call_id` when the user asks what was said. Set `include_recording` to `true` only when the user wants to listen to the call; the link expires after 7 days — say so when you hand one over. Caller numbers come back masked; set `include_caller` to `true` only when the user asks who called or wants to call back.
5. **Report, don't dump.** Lead with a one-line headline (totals and the answered rate), reproduce the tool's markdown table in full, then add the breakdown that answers the actual question — by disposition, by campaign, or by repeat caller.
6. **Close with the next step.** Name the one or two follow-ups that matter, e.g. drilling into a specific call, or blocking a repeat nuisance caller.

## Tools

| Goal | Tool | Notes |
| --- | --- | --- |
| Call list / volume | `list_calls` | No max range; filter by `org_unit_id`, `campaign_id`, `provisioned_route_id`, `caller_id`, `phone_number`, `ring_to`, `disposition`, `external_id` |
| One call in full | `list_calls` with `call_id` | `include` = custom_sources, tags, comments, indicators, summary, transcription, transcription_details, extended_caller, dni_data, scorecard; `include_recording` = `true` (only with `call_id`) only when the user wants to listen; `include_caller` = `true` only when the user asks who called |
| AI-flagged lost opportunities | `get_opportunity_recovery` | Filter with `insight_ids`, `org_unit_id`; no date filter |
| Website (DNI) attribution | `get_attribution_engine` | DNI-tracked calls only; UTM, gclid, referrer per call; filter with `org_unit_id`, sort with `sort_by`; no date filter |
| SMS threads | `list_sms_conversations` | `type` = allOpen, assignedToYou, unassigned, close |
| Resolve names to IDs | `search`, `list_campaigns`, `list_groups` | Not needed for `list_calls`: pass `group` / `campaign` by name |
| Score a recording | `upload_call` | mp3 or wav via `recording_url` or an attached `recording_file`; needs `call_date`, `org_unit_id`, `caller_id`, `ring_to`. No `call_id` comes back — poll `list_calls` with the returned `external_id`, then `list_calls` with that `call_id` and `include` = "scorecard,indicators,transcription". For a local file the tool cannot receive, omit both: the user drops it into the upload box (or opens the returned "upload_url") and sees the score there. When call details are known but no URL or file was given, first ask the user: paste a recording URL, or upload the file in the upload box? |

Everything except `upload_call` is read-only. `upload_call` adds a call — confirm the group and phone numbers with the user first. When it returns `conversation_analytics_enabled: false`, tell the user the call will not be transcribed or scored; do not promise a score.

## Output requirements

- Table rows come from the tool response verbatim — never paraphrase or re-order silently.
- Dates as `July 24, 2026 at 2:32 PM`, never ISO strings.
- Durations as `3m 42s`, never raw seconds.
- Status icons: ✅ Answered · 🔕 No Answer · 📵 Busy · ❌ Failed · 📴 Hangup.
- When `total` exceeds what was returned, say so: `*Showing 1–25 of 47.*`

## When to decline or ask first

- **Ask** which group or campaign when the account has several and the request is ambiguous — a wrong `org_unit_id` produces a confidently wrong report.
- **Decline** to guess a caller's identity, intent or creditworthiness from call metadata.
- **Decline** to produce a per-person productivity ranking from raw call counts; point at the `convirza-agent-quality` skill, which uses the scored data built for that purpose.
- **Stop and report** a 401 (session expired — the user must reconnect) or a 403 (the account lacks the required role; `get_agent_performance` needs Admin, Standard or Read Only).
- **Retry once** on a 503 (a brief outage on Convirza's side; the session is still valid). If it fails again, tell the user to try again shortly — do not ask them to reconnect.

See `references/call-fields.md` for disposition values, `include` datasets and date rules.

## Common issues

| Issue | What to do |
| --- | --- |
| 401 Unauthorized | The session expired. Ask the user to reconnect the Convirza connector, then retry once |
| No calls come back | Dates default to the last 7 days. Widen the window, say so, and check the `org_unit_id` is the group the user meant |
| A recording link does not play | Recording URLs expire 7 days after the call; there is nothing to recover |
| Counts differ from the Convirza app | The app shows local time; this query used UTC. State the UTC window so a boundary-day difference is visible |
| Attribution or recovery ignores the dates asked | `get_attribution_engine` and `get_opportunity_recovery` have no date filter. Say so rather than implying a window |
