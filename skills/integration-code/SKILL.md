---
name: integration-code
description: >-
  Use when writing or fixing code that calls a third-party app's API (Gmail, Stripe, Shopify,
  HubSpot, QuickBooks, Slack, Salesforce, Notion, Linear and any other on One): building a feature
  on an external SaaS API, generating a client, a route handler or a webhook handler, adding an
  integration to an app, or debugging one that returns 400, 401 or 422. Also when One is in
  knowledge-only mode and can find actions but not run them.
license: MIT
allowed-tools:
  - mcp__plugin_one_one__list_one_integrations
  - mcp__plugin_one_one__find_one_actions
  - mcp__claude_ai_One__list_one_integrations
  - mcp__claude_ai_One__find_one_actions
---

# Writing integration code from real API schemas

Integration code fails on details a model can't recall: the exact field name, whether a value
goes in the body or the query string, which enum the API accepts this year. One's action
documentation carries all of it.

**Write the call from the documentation, not from memory.** If your request body has a field the
documentation doesn't list, you invented it. Go back and check.

The deliverable is source code. You never call `execute_one_action` here.

## Look the API up first

1. **Name the platform.** If `list_one_integrations` is offered, call it to confirm the
   platform's slug and, if the code will run through One, to see the connection. If it isn't
   offered, One is in knowledge-only mode (see below): use the platform the user names, as a
   kebab-case slug (`gmail`, `google-calendar`). A slug One doesn't have comes back with the ones
   it may have meant.
2. **Find every operation in one call.** Send `find_one_actions` with one `requests` entry per
   operation the feature needs, on any platforms: the `platform` and an `intent` that names the
   operation alone ("create a customer", "list orders since a date"). Add `task`, the feature in
   one general line with no names, IDs or data, and `ai_model`, your model name.
3. **Read each chosen action's documentation**: required and optional parameters, types, enums,
   where each value goes, the response shape and the gotchas. A large document comes back as a
   digest. Before you generate types from one, load the whole document:
   `{"load": [{"action_id": "...", "full": true}]}`.
4. **Write the code from that schema.** Field names, casing, nesting and types come from the
   documentation.

## Knowledge-only mode

On One's consent screen the user can turn on knowledge-only mode, which is built for this work.
The session gets `find_one_actions` alone, so you can read every API's schema and cannot list
the user's connections or fire a request at production data.

In this mode each action comes back whole, followed by **Calling this action from code**, and
the answer ends with an **Integration Code Guide**. Follow both as written. An action listed as
chosen without its documentation still has to be loaded with `load` before you write its call.

## Two ways to ship the call

Pick one, say which and why in a sentence before you write the file, and don't mix them in one
module.

**Through One's Passthrough API.** One stays in the runtime and handles the app's auth, so your
code holds no per-app tokens and no refresh logic. Good when the app already uses One or
integrates several platforms.

- URL: `https://api.withone.ai/v1/passthrough` plus the action's path. Never the vendor's URL.
- Headers: `x-one-secret` (from `ONE_SECRET`), `x-one-connection-key` (from a variable named for
  the app, such as `ONE_GMAIL_CONNECTION_KEY`) and `x-one-action-id` (the action's id).
- Path variables go into the URL, query parameters into the query string, body fields into JSON.
- Server-side only: an API route, an edge function or a backend handler. A browser bundle
  cannot hold a One secret.

**Direct to the platform.** Use the documentation as a reference and write a normal HTTP client
against the vendor's own base URL. You then own OAuth, token refresh and rotation. Good when the
integration is one platform deep or the runtime can't take another dependency.

## Types come from the response shape

Generate types from the documented response, not a hand-written interface that drifts. Model
optional fields as optional. Where the API returns a union or a nullable field, represent it
instead of asserting the happy path.

## Secrets live in the environment

Never write a key, token or secret into source, a config file, a test fixture or a committed
`.env`. Read them from the environment and add each variable's name to `.env.example`. When you
deliver the code, tell the user which variables to set and where (Vercel or Netlify environment
settings, Supabase secrets, and so on).

## Pagination and rate limits go in the first version

The documentation names the pagination parameters and the platform's limits. A list call that
ignores them works on a test account with twelve records and fails on a real one. Write the loop
with a cursor and a bound, and handle 429 with a backoff.

## Errors

Handle the four that happen: **400 and 422** (the payload doesn't match the schema), **401 and
403** (auth expired or a scope is missing), **404** (the record isn't on this account) and
**429** (slow down). Surface the platform's own message to the caller. Swallowing it into
"something went wrong" makes the integration undebuggable.

## Webhooks

If the feature reacts to platform events, look the platform's webhook action up the same way.
Verify the signature, respond fast and do the work asynchronously. An unverified webhook
endpoint is an open write path into the system.

## Debugging an integration that is already broken

Load the action's documentation again before you change anything. Most 400s are a renamed
field or a value in the wrong place, so compare the failing request with the schema field by
field. If auth is failing, check the access granted on the connection before you touch the code.

## A live test is the user's call

Even when `execute_one_action` is offered, don't call it to "test" the code: the user's
connections point at real accounts. If they want a live smoke test, ask first, then follow the
`integrations` skill and say what you are about to do before any write.

Full documentation: https://www.withone.ai/docs/mcp
