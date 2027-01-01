---
name: adspirer-mcp
description: How to call the Adspirer MCP hub correctly — the router two-step (action "list_tools" then action "execute" with tool_name), the direct tools search_tools and get_tool_schema, per-platform account IDs, quota rules, and the budget unit (every platform takes the account's own currency as a decimal — never cents), and reporting a problem or idea to the Adspirer team (report_issue_to_adspirer, my_adspirer_issues). Load this before making any Adspirer tool call.
---

# Calling the Adspirer MCP hub

Adspirer exposes a small set of **top-level tools**. Platform and product tools sit behind
*routers*. Calling a platform tool by its own name does not work — it is not in the tool list.
Read this before your first tool call. The live list wins over the names below: `list_tools` and
`get_tool_schema` are free.

## The tool surface

**Call these directly, by name:**

| Tool | Use it for |
|---|---|
| `start_here` | New or unsure user, outside lean mode. Does not draw the monthly quota. In lean mode, follow First run in `adspirer-agent` instead of calling this. |
| `search_tools` | "Which tool does X?" Semantic search over every tool. |
| `get_tool_schema` | Exact parameters for a tool, before you call it. |
| `get_connections_status` | Which ad accounts are connected, and their health. Free. |
| `get_usage_status` | Plan, quota, usage this period. Free. |
| `switch_primary_account` | Change which account is active. |
| `get_campaign_performance` | Google Ads performance. |
| `get_meta_campaign_performance` | Meta (Facebook/Instagram) performance. |
| `audit_conversion_tracking` | Conversion-tracking health for Google, Meta, and LinkedIn. Not Microsoft. |
| `diagnose_funnel` | Where a conversion path breaks, read-only. Stops at the first broken step. |
| `competitor_ads_research` | Public competitor ads. Not on the Free plan. |
| `echo_test` | Connectivity check. Free. |
| `report_issue_to_adspirer` | Report a problem, feedback, or a proposal to the Adspirer team. Does not draw the monthly quota. |
| `my_adspirer_issues` | The user's own reports and their status. Does not draw the monthly quota. |

**These are routers.** Never call their inner tools by name:

`google_ads` · `meta_ads` · `linkedin_ads` · `tiktok_ads` · `amazon_ads` · `walmart_ads` ·
`microsoft_ads` · `chatgpt_ads` · `monitoring_and_reporting` · `community_plugins`

These appear only when that product is connected:

`google_analytics` · `google_search_console` · `google_tag_manager` · `klaviyo`

Another product router may show up the same way. If you don't see it, it isn't connected — say so
and point the user at `https://adspirer.ai/connections`. Don't insist the tool exists.

## The router two-step

Every router takes the same three fields: `action`, `tool_name`, `arguments`.

**Step 1 — discover.** Outside lean mode, do this first. It does not draw the monthly quota. In
lean mode (`adspirer-agent`), skip `list_tools`, `search_tools`, and `get_tool_schema` when the
tool name and parameters are already documented in these skills. Ask before a discovery call that
is only a nice-to-have.

```json
{ "action": "list_tools" }
```

Returns every tool on that platform with its full parameter schema.

**Step 2 — execute.** Use an exact `tool_name` from step 1.

```json
{
  "action": "execute",
  "tool_name": "list_tiktok_campaigns",
  "arguments": { "advertiser_id": "12345" }
}
```

### Rules

- `action: "execute"` without a `tool_name` is **invalid**. It returns an error. **Do not retry
  the same call** — go back to `list_tools` and read the real tool name.
- Never pass a platform tool name as `action`. `action` is only ever `"list_tools"` or `"execute"`.
- `search_tools` and `get_tool_schema` are **top-level**. Call them directly when they are in
  your tool list. If your client does not list `get_tool_schema`, call it through any platform
  router: `google_ads` with `action: "execute"`, `tool_name: "get_tool_schema"`,
  `arguments: {"tool_names": [...]}`. It returns the same schema. Never stop because it is missing.
- Never guess a tool name or a parameter. If you are unsure, call `list_tools` or `get_tool_schema`.
  In lean mode, ask before that call when a skill already names the tool.

## Finding the right tool

When you don't know which tool does the job:

1. `search_tools` with a natural-language description of the task.
2. `get_tool_schema` with the candidate names to get their exact parameters. Not in your tool
   list? Call it through a router (see Rules above).
3. Call the tool: directly if it's in the direct list above, otherwise through its router with
   `action: "execute"`.

## Budgets: the unit differs per platform

This is the single most common error. **Read the row before you send a budget.**

| Platform | Unit | `$50/day` becomes |
|---|---|---|
| Google Ads | account currency (decimal) | `50.0` |
| Meta Ads | account currency (decimal) | `50.0` |
| TikTok Ads | account currency (decimal) | `50.0` |
| LinkedIn Ads | account currency (decimal) | `50.0` |
| Amazon Ads | account currency (decimal) | `50.0` |
| Walmart Connect | USD (decimal) | `50.0` |
| ChatGPT Ads | account currency (decimal) | `50.0` |

**Every platform takes the budget in the account's own currency as a plain decimal — never
cents, never multiplied by anything.** For a `$20/day` budget send `20`, not `2000`. For
`$50/day` send `50`. The tools convert to each platform's internal unit for you; if you send
`2000` meaning `$20` you will book **`$2,000/day`** — a 100× overspend.

Never convert the user's currency to USD. Send the number in the account's own currency.

Currencies with no decimal part (JPY, KRW, VND and the like) are sent as whole units: for
¥5,000/day send `5000`. Never multiply or divide any currency by 100; the tools apply each
platform's own unit for that currency. The one exception is a field whose name ends in
`_micros` (some Google and ChatGPT Ads bid fields): it takes micros, 1,000,000 per currency
unit, as its description says.

## Accounts

One connected account is selected automatically. With two or more *active* accounts you must name
one — the call fails with a `multi_account` error that lists them.

The parameter name differs per platform:

| Platform | Parameter |
|---|---|
| Google Ads | `customer_id` |
| Meta Ads | `ad_account_id` |
| TikTok Ads | `advertiser_id` |
| LinkedIn Ads | `account_id` |
| Amazon Ads | `profile_id` |
| Walmart Connect | `advertiser_id` |
| Microsoft Advertising | `account_id` |
| ChatGPT Ads | `account_id` |

Send IDs as **strings**, not numbers. Naming an account the user has not connected returns a 403 —
it never quietly falls back to another account, so do not treat 403 as "try again without the id."

Use `get_connections_status` to see what is connected.

### Conversion-tracking audit

`audit_conversion_tracking` is direct. Send `platform` and the account id as a string
(`customer_id` on Google). `lookback_days` is 7, 14, 30, 60, or 90. It covers Google, Meta, and
LinkedIn — not Microsoft. It looks back from today, not over whatever history a performance read
cached. If that window had no delivery, "no conversions" is not proof the tag is broken. Say the
window had no delivery.

With more than one Google Ads account connected, the tool can ignore `customer_id` and answer
"You have N google_ads accounts connected. Please specify..." anyway. Retry the same call once.
If it fails the same way, don't keep retrying. See the error catalog.

Switching the primary account (`switch_primary_account`) changes which account later calls treat
as active. That needs its own yes. It is not something you do silently to make an audit run.

## Quota

Every tool call against a platform costs one call from the user's monthly quota
(Free 15 · Plus 150 · Pro 600 · Max 3,000).

**Free — these do not draw the monthly quota:** `action: "list_tools"` on any router, `start_here`,
`get_connections_status`, `get_usage_status`, `echo_test`, `report_issue_to_adspirer`,
`my_adspirer_issues`, and everything under `community_plugins`.

Outside lean mode, discovery is free, so don't guess a tool name to save quota. In lean mode a
documented name is enough, and every Adspirer call on the first run counts toward the cap of 5,
including this usage check.

**How often to check.** The first Adspirer call in a session is `get_usage_status`, unless you
already checked today. After that, count calls yourself. Don't read it before and after each
step. On Free (15 calls a month), or when fewer than 30 calls remain, follow lean mode in
`adspirer-agent`: at most 5 calls on the first run, skip discovery when the tool is already
documented, ask before an optional read, and re-check usage once at the end only if that call
still fits in the 5.

When a user runs out: say so with the reset date, and suggest upgrading in their Adspirer account.
Plus/Pro/Max monthly plans keep working and bill per extra call; annual plans stop at the cap.
Show the error message you receive — it carries the upgrade link. Do not invent a billing URL,
work around a quota error, or invent the data. Keep helping with work that needs no call.

## Tools that may not be there

`google_analytics`, `google_search_console`, `google_tag_manager`, and `klaviyo` appear only when
that product is connected. If you don't see the router, the connection is missing — say so and
point them at `https://adspirer.ai/connections`. Don't insist the tool exists. `microsoft_ads` is
a platform router like Google and Meta; a missing performance or keyword tool *inside* it is a
catalog gap, not a missing connection. `adspirer-microsoft-ads` describes that gap.

## Report a problem or idea to Adspirer

Two direct tools let the user reach the Adspirer team without leaving the chat. Neither draws the monthly quota.

| Tool | What it does |
|---|---|
| `report_issue_to_adspirer` | Files a problem, feedback, or a proposal with the Adspirer team. Returns a reference, `ADS-` followed by 26 characters. |
| `my_adspirer_issues` | No arguments: the user's reports with their status (20 per page, `page` for more). With `reference: "ADS-..."`: that report's detail, its status history, and notes from the Adspirer team. |

**When to use them:**

- A tool keeps failing, or keeps returning results that are clearly wrong.
- The user wants a feature, or has feedback about Adspirer.
- The user asks "what happened to my report?" or mentions an `ADS-` reference: call
  `my_adspirer_issues`.
- After an error you cannot explain, **offer** to file a report. Ask first. Never file one
  silently, and never file one the user said no to.

**Filing a report.** `kind` (`problem`, `feedback`, or `proposal`), `title` (one line, up to 120
characters), and `summary` are required. Then fill in every field you can from the conversation, so
the team does not have to come back with questions:

| Field | What goes in it |
|---|---|
| `trying_to_do` | What the user was trying to do |
| `what_happened` | What actually happened |
| `expected` | What the user expected instead |
| `steps` | Steps to reproduce, if known |
| `error_text` | The exact error text, copied, not paraphrased |
| `tool_names` | The Adspirer tools involved (up to 10) |
| `platform` | `google_ads`, `meta_ads`, `tiktok_ads`, `linkedin_ads`, `amazon_ads`, `microsoft_ads`, `walmart_ads`, `chatgpt_ads`, `reddit_ads`, `analytics`, or `other` |
| `chat_extract` | A short extract of the relevant part of the chat |
| `related_reference` | The user's earlier `ADS-...` reference, if this repeats it |

Show the user a short summary of what you will send, then file it. Reports are text only: no files
or screenshots. If the user describes a screenshot, put what it shows into `what_happened`.

**After filing.** Give the user the `ADS-...` reference and tell them they can ask you for its
status at any time. A related report from the same user is added to their earlier report instead of
opening a new one. The status reads Received, Investigating, Fix in progress, Planned, Fixed, or
Closed, and the Adspirer team may add notes the user can read through `my_adspirer_issues`.

**Rules:**

- Never put passwords, API keys or tokens, 2FA codes, or card numbers in a report. Leave out
  anything the user does not want shared.
- Never promise a fix or a date. Say the team has the report and the user can check its status.
- There are daily limits on how many reports an account can file. If a filing is refused, show
  the message and don't retry it in a loop.
- The Adspirer account must be fully set up at `https://adspirer.ai` before it can file.

## When something fails

Read `references/error-catalog.md` for the known error codes and their fixes before retrying
anything. Retrying an invalid call unchanged will fail the same way.

If a tool keeps failing for a reason the catalog does not explain, tell the user what failed and
offer to report it with `report_issue_to_adspirer` (see above). File only after they say yes.
