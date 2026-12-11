---
name: integrations
description: >-
  Use when the user wants to read or change real data in a third-party app they have connected on
  One (Gmail, Slack, Stripe, Shopify, HubSpot, QuickBooks, Linear, Notion, Salesforce, Google
  Calendar and any other): send an email, post a message, look up a customer, pull invoices, create
  or update a record (order, contact, task, issue, deal), or take any action in an external SaaS
  app, even if they never say "One". Also when a One tool call is refused, or an app answers 400,
  401, 403, 404 or 429.
license: MIT
allowed-tools:
  - mcp__plugin_one_one__list_one_integrations
  - mcp__plugin_one_one__find_one_actions
  - mcp__claude_ai_One__list_one_integrations
  - mcp__claude_ai_One__find_one_actions
---

# Working in connected apps through One

One gives this session the apps the user has connected, through three tools however many apps
and actions sit behind them: `list_one_integrations`, `find_one_actions` and
`execute_one_action`. Their names carry a prefix that depends on how One was added
(`mcp__plugin_one_one__` from this plugin, `mcp__claude_ai_One__` from the claude.ai connector).
They are the same tools.

**Never guess.** A connection key, an action id and every parameter come from a tool answer, not
from memory. A field name that looks obvious produces a 400, or a 200 that wrote the wrong thing.

If `find_one_actions` is the only One tool you were offered, skip to
[Knowledge-only mode](#knowledge-only-mode).

## The loop

List, find, execute, in that order. Skipping a step is where these calls fail.

### 1. List the connections

Call `list_one_integrations` before anything else. It is paged: ask for the next `page` while
`page` is below `pages`. For each connection, read:

| Field | Use it for |
| --- | --- |
| `platform` | The slug `find_one_actions` takes (`gmail`, `google-calendar`) |
| `key` | The `connection_key` for `execute_one_action`. Only use keys returned here |
| `displayLabel` | The app, the account it acts as, and whose it is (`yours` or `shared`) |
| `access` | What this client was granted on it |
| `viewerAccessLevel` | The most the user's share or organization allows through it |

**Several accounts on one app?** Pick by `displayLabel`. If the user's words don't settle which
account, ask. Name the account when you report what you did.

**Plan inside the access.** A call must pass both `access` and `viewerAccessLevel`.

- `{"policy": "full"}` allows every action.
- `{"policy": "methods", ..., "access": ["read"]}` allows only actions at those levels: `read`,
  `write`, `delete`. A level is judged by what the action does, not its HTTP verb, so a search
  sent as a POST runs under `read`.
- `{"policy": "actions", "actions": [...]}` allows exactly the listed actions. Take the
  `actionId` from the list and load its documentation (step 2, `load`). No search is needed.
- `viewerAccessLevel` of `none` runs nothing, and `custom` runs only what the share or the
  organization's App Controls list.

If the task needs a write and the connection is read only, say so before you start.

**The app isn't listed?** It isn't connected, or this client wasn't given it. Name the app and
point the user at https://app.withone.ai. Do not fall back to a raw HTTP request, a scraped page
or a different app that happens to be connected.

### 2. Find every action in one call

Send one `find_one_actions` call for the whole task, with one `requests` entry per operation
(up to 10), on any platforms:

```json
{
  "requests": [
    { "platform": "hubspot", "intent": "find a contact by email" },
    { "platform": "gmail", "intent": "send an email" }
  ],
  "task": "email a report to a CRM contact",
  "ai_model": "<your model name>"
}
```

- `platform` is the connection's `platform` value from step 1, copied as it is written there.
- `intent` names the operation alone, in a few words: "send a message to a channel", not "post
  'deploy done' in #eng". IDs, names and message text make the search miss.
- `task` is the whole job in one general line. Send it with every find. Never put names,
  addresses, IDs, message text or the chat history in it.
- `ai_model` is your model name. Send it with every find and every execute.

Each request comes back as its own section. The first line says how to treat it:

| The section starts | Do this |
| --- | --- |
| `Chosen with confidence ...` | Use the action documented below it |
| `...the top search result: check it fits` | Read the documentation and confirm it does the operation before you use it |
| `No action fits this intent` | Rephrase the intent by outcome, or load one of the alternatives |
| `No active platform is named ...` | Ask again with one of the platform names it suggests |
| `No action this agent's access allows fits` | It names an action outside your access. Do not try to run it. Tell the user which action it is and that they can extend this client's access in One |

Under that line:

- **The chosen action**, headed `Title · METHOD path · actionId: ...`, with its documentation:
  parameters, exact names and casing, enums, where each value goes, the response shape. A large
  document comes back as a digest that names the sections it left out.
- **Also chosen for this intent**: needed beside the pick (look up, then update). Load and use
  them together. If the list reads **Chosen for this intent, documentation left out**, it is the
  pick itself: load it before you run it.
- **Use this one instead: one or the other, never both**: a substitute for when the pick does
  not fit.
- **Alternatives, not documented**: one line each.

**Need more of a document?** Call `find_one_actions` with `load` in place of `requests` (and
without `task`): `{"load": [{"action_id": "...", "section": "Response Fields"}]}` for a section
the digest left out, `"full": true` for the whole document, `"toc": true` for its contents, or
only the `action_id` of an alternative.

### 3. Execute

`execute_one_action` takes the `action_id` from step 2 and the `connection_key` from step 1.
Put each value where the documentation says it goes: `path_variables` for `{placeholders}` in
the path, `query_params` for the query string, `data` for the body. Do not build URLs by hand
or put path values in the body.

- The body is JSON by default. Set `is_form_url_encoded` for a form body. For HTML, XML or plain
  text, pass `data` as a string and set a matching `Content-Type` in `headers`.
- `is_form_data` (multipart) is not supported and returns an error.

This is a live call on a real account. **Before the first write in a task, say what you are
about to do in one line**: the app, the action, the target and the account ("Sending to
jane@acme.com from Gmail · sam@acme.com"). Sends, payments, deletions and status changes cannot
be recalled. Reads need no confirmation. Never write to an app the user did not ask you to
touch: pulling a contact from HubSpot is not permission to update it.

If a required value is missing and you cannot get it from the conversation or a read, ask. Do
not invent an id, an email address, an amount or a date.

The result has `responseData`, `status` and `requestConfig` (the request as sent, credentials
redacted). **Check `status`**: an error from the app is a normal result, not a tool error.

## When it does not work

**The app answered with an error** (`status` 400 or above, the app's reason in `responseData`):

| Status | What it means | Do this |
| --- | --- | --- |
| 400, 422 | The parameters don't match the schema | Re-read the documentation (`load` the section), fix the field, retry once |
| 401, 403 | The connection lacks permission in the app, or needs reconnecting | Tell the user which app and stop. Retrying won't help |
| 404 | The id doesn't exist on that account | Verify it with a read before you blame the action |
| 429 | Rate limited | Back off. If you were looping, batch instead |

**One refused the call** (a tool error, and the call never reached the app):

| The error says | Do this |
| --- | --- |
| `not permitted by the consent grant`, `outside the scope granted by consent` | The action or connection is outside this client's access. The user can raise the level in the One dashboard under **Agents and access**, up to what they first approved, and it applies on your next call. More than that needs a new sign-in |
| It starts `above_grant:`, `above_policy:` or `app_not_allowed:` | The user's share or their organization's App Controls hold them below this action. Their admin decides that, not this client's access |
| `Missing required OAuth scope` | The user has to sign in to One again |
| `One did not answer in time` | For a read, try again. For a write, check whether it took effect first |
| `(reference: ...)` after a fault | Give the user the reference to quote to support@withone.ai |

Report a failure with the app's or One's own message. Never retry a write more than once: the
first attempt may have succeeded.

## Knowledge-only mode

If `find_one_actions` is your only One tool, the user turned on knowledge-only mode. You cannot
list their connections or execute anything. Take the platform from what the user names, find
the actions, and each one comes back whole with how to call it from their own code. Write the
code (see the `integration-code` skill), or tell the user that acting on their apps needs them
to reconnect One with knowledge-only mode off.

## Doing or building

- **Doing** ("send the email", "create the order"): all three steps.
- **Building** ("write a script that syncs Shopify orders", "add a Stripe webhook handler"):
  steps 1 and 2, then stop and write code from the documentation. The user wants source, not a
  live call. The `integration-code` skill covers it.

## Several apps in one task

Find every action in the one call, then read before you write: pull from every source,
reconcile, then write once per target. A read-then-write loop per record across two apps is
slow and leaves half-finished state when it breaks.

## Long lists

List actions are paged, and the documentation names the parameters (`limit`, `cursor`,
`pageToken`, they vary by app). Fetch a bounded page, summarize it, and say it was a page and
not everything. Do not page a whole account into context.

## Report what happened

Give the created record's id or link, the count of things read, or the app's response:
whatever lets the user check the outcome. Say which account you acted as.

## Sign-in and access

One signs in with OAuth in the browser, and there is no API key. The user chose what this
client can reach on One's consent screen. In the One dashboard under **Agents and access** they
can lower a connection's level or restore it, with no reconnect. Granting more than they first
approved, adding an app, or turning knowledge-only mode off needs a new sign-in: in Claude Code,
`/mcp`, then **One**, then **Clear authentication** and **Authenticate**.

Full documentation: https://www.withone.ai/docs/mcp
