<p>
  <a href="https://www.withone.ai/products/mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/withoneai/claude-plugin/main/assets/banner-dark.svg">
      <img src="https://raw.githubusercontent.com/withoneai/claude-plugin/main/assets/banner-light.svg" alt="One. Your apps, in Claude Code and Cowork." width="100%">
    </picture>
  </a>
</p>

<h3 align="center">One for Claude Code and Cowork</h3>

<p align="center">
  <a href="https://www.withone.ai/docs/install/claude-code"><strong>Claude Code guide</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.withone.ai/docs/install/claude-cowork"><strong>Cowork guide</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.withone.ai/docs/mcp"><strong>MCP docs</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.withone.ai"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://app.withone.ai"><strong>Dashboard</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="./CHANGELOG.md"><strong>Changelog</strong></a>
</p>

<p align="center">
  <a href="https://www.withone.ai/knowledge"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.withone.ai%2Fopen%2Fcount%2Fplatforms&color=447D5D&labelColor=132A21&style=flat-square" alt="platforms"></a>
  &nbsp;
  <a href="https://www.withone.ai/knowledge"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.withone.ai%2Fopen%2Fcount%2Ftools&label=verified%20tools&color=447D5D&labelColor=132A21&style=flat-square" alt="verified tools"></a>
  &nbsp;
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-447D5D?labelColor=132A21&style=flat-square" alt="License MIT"></a>
</p>

This plugin gives Claude the apps you have connected on [One](https://www.withone.ai). It adds One's [remote MCP server](https://www.withone.ai/products/mcp) and two skills that teach Claude to use it well. You sign in once in the browser and choose what Claude can reach. There is nothing to install on your machine and no API key to&nbsp;paste.

The server has three tools, however many apps and actions sit behind them. One keeps each app's OAuth token or API key and adds it on its side, which means Claude never sees&nbsp;one.

## Install

You need a [One account](https://app.withone.ai). Connect your apps there before or after you install the&nbsp;plugin.

**Claude&nbsp;Code**

Run these inside Claude Code, version 2.1.196 or&nbsp;later.

```text
/plugin marketplace add withoneai/claude-plugin
/plugin install one@one
```

Then run `/mcp`, pick `plugin:one:one` and choose **Authenticate**. From a shell, `claude mcp login plugin:one:one` does the&nbsp;same.

**Claude&nbsp;Cowork**

In Claude, open **Customize**, then **Plugins**. In Cowork, open the **Cowork** tab first. Click **Add**, then **Add marketplace**, choose to add from a repository and enter&nbsp;this.

```text
withoneai/claude-plugin
```

Find **One** in that marketplace and click **Add**. Sign in to One when Claude asks. The skills then appear under **+**, **Plugins**,&nbsp;**One**.

**Sign in and set&nbsp;access**

Your browser opens One's consent screen. Pick the account and environment, then give access to all connections or tick specific ones and set a level for each. [Choose what Claude can reach](#choose-what-claude-can-reach) explains the&nbsp;levels.

**Then ask&nbsp;Claude**

> Get my last 5 emails from&nbsp;Gmail

> Post the release notes to #general in&nbsp;Slack

> Create a Linear issue for this bug and link the pull&nbsp;request

> Write a Next.js route that creates a HubSpot&nbsp;contact

Claude lists your connections, finds the action each step needs with its documentation, and runs it. It asks you to approve `execute_one_action`, the one tool that makes a live&nbsp;call.

## What is in the plugin

The plugin has two parts. One's remote MCP server gives Claude three tools over every app you have connected. Two skills, `/one:integrations` and `/one:integration-code`, teach Claude how to use&nbsp;them.

### The three tools

| Tool | What it&nbsp;does | Annotations |
|------|--------------|-------------|
| `list_one_integrations` | Lists your connections, each with its connection key, the account it acts as and the access it&nbsp;allows | Read-only |
| `find_one_actions` | Finds the action for every operation a task needs, across apps, in one call, with its&nbsp;documentation | Read-only |
| `execute_one_action` | Runs an action on a connected&nbsp;app | Destructive,&nbsp;open-world |

`execute_one_action` is the only tool that can change anything, and Claude Code asks before it runs. The two skills pre-approve the two read-only tools and nothing&nbsp;else.

Inside Claude Code the tool names start with `mcp__plugin_one_one__`, for example `mcp__plugin_one_one__execute_one_action`. Use that prefix in permission rules and&nbsp;hooks.

### The two skills

You do not have to name a skill or a tool. Ask for what you want and Claude picks the skill&nbsp;up.

- **Integrations** teaches the order that keeps calls from failing. Claude reads what each connection allows before it plans, picks the right account when you have several on one app, finds every action a task needs in one call, and says what it is about to do before the first write. It also knows an error from the app from a refusal by One, and what to do about&nbsp;each.
- **Integration code** is for building. Claude looks up the real schema of every API a feature touches and writes the call from that, with types from the response shape and secrets read from the environment. It pairs with knowledge only mode, where Claude can read every API's documentation and cannot run&nbsp;anything.

## Choose what Claude can reach

The consent screen decides what Claude gets. Give access to all connections, or tick specific ones and set a level for&nbsp;each.

| Level | What Claude can&nbsp;run |
|-------|---------------------|
| **Full&nbsp;access** | Every action on the connection, including&nbsp;deletes |
| **Read &&nbsp;write** | Actions that read or change data, but no&nbsp;deletes |
| **Read&nbsp;only** | Actions that only read&nbsp;data |
| **Custom** | Only the actions you&nbsp;tick |

A level is judged by what each action does, not by its HTTP method. One classifies every action as read, write or delete, which means a search sent as a POST runs under Read&nbsp;only.

One enforces the grant on every call. An action outside it is never offered to Claude, and a call that names one anyway is refused before it reaches the&nbsp;app.

**Knowledge only mode** lets Claude read API documentation and nothing else. It is built for code generation. Claude gets `find_one_actions` alone, and each document comes back whole with how to call the action from your own code. Turn it on from the consent&nbsp;screen.

**To change or revoke access**, open Agents and access in the [One dashboard](https://app.withone.ai/access) and click Manage access on Claude's card. Change a connection's level or remove it, and the change applies on Claude's next call, with no reconnect. An edit can narrow or restore what you first granted. To grant more, sign in again and approve&nbsp;it.

<p>
  <img src="https://raw.githubusercontent.com/withoneai/claude-plugin/main/assets/access-levels.jpg" alt="Manage access in the One dashboard, headed What can Claude Code reach, with the level menu open for Gmail. Full access, Read and write, Read only, Custom actions and No access." width="100%">
</p>

## See what Claude did

Every call is recorded against the agent that made it. Open Claude in Agents and access to see each action it ran, whether that action reads or writes, and how many calls One&nbsp;blocked.

<p>
  <img src="https://raw.githubusercontent.com/withoneai/claude-plugin/main/assets/agent-actions.jpg" alt="The Actions tab for Claude Code in the One dashboard. Each action with its app, method, access, calls, errors and blocked calls." width="100%">
</p>

## How it works

The plugin's `.mcp.json` points Claude at One's MCP endpoint over Streamable HTTP. Claude finds One's OAuth server from the endpoint's metadata, registers itself and runs the sign-in in your browser. The plugin has no hooks, scripts or binaries, which means nothing runs on your machine, and no credential ships in the package. The only host it reaches is&nbsp;`mcp.withone.ai`.

```json
{
  "mcpServers": {
    "one": {
      "type": "http",
      "url": "https://mcp.withone.ai/mcp"
    }
  }
}
```

The docs cover the [consent screen](https://www.withone.ai/docs/mcp#authorize-and-scope-access), the [errors and refusals](https://www.withone.ai/docs/mcp#errors-and-refusals) and each [tool's arguments](https://www.withone.ai/docs/mcp#tools). To use the server without the plugin, or in another client,&nbsp;see&nbsp;the&nbsp;[setup&nbsp;guides](https://www.withone.ai/docs/install).

## When something is off

| What you&nbsp;see | What to&nbsp;do |
|--------------|------------|
| The tools do not appear, or One needs&nbsp;authentication | Run `/mcp`, pick `plugin:one:one` and choose&nbsp;**Authenticate** |
| There is no `execute_one_action`&nbsp;tool | Knowledge only mode was on at consent. In `/mcp`, choose **Clear authentication**, then authenticate again with it&nbsp;off |
| An app is&nbsp;missing | It is not connected, or it was not ticked on the consent screen. Connect it in the [dashboard](https://app.withone.ai), or authenticate again to add&nbsp;it |
| A call is refused as not&nbsp;permitted | The action is above the level that connection has. Raise it under Agents and access, or sign in again to grant more than you first&nbsp;approved |
| The tools are named&nbsp;`mcp__claude_ai_One__` | You also have One as a connector on claude.ai. It is the same server with the same tools, and Claude Code can use either&nbsp;entry |

## Update or remove

To update, refresh the marketplace and then the&nbsp;plugin.

```bash
claude plugin marketplace update one
claude plugin update one@one
```

To remove the plugin, uninstall it and then end the grant on One's side. Removing the plugin alone leaves the grant in&nbsp;place.

```bash
claude plugin uninstall one@one
```

Then open Agents and access in the [dashboard](https://app.withone.ai/access), click Manage access on Claude's card and choose Revoke&nbsp;access.

## Security and privacy

Claude never handles an app's credential. One stores the OAuth tokens and API keys for your connections and adds them on its side on each call. The server authenticates Claude with a short-lived OAuth token tied to the grant you approved, and credentials are redacted from every&nbsp;response.

What leaves your machine is what Claude puts in a tool call. A find sends the app's name, a few words that name the operation, one general line about the task and the model's name. An execute sends the request for the app, which One forwards with the app's credential and records under Agents and&nbsp;access.

One's [privacy policy](https://www.withone.ai/privacy) and [terms](https://www.withone.ai/terms) cover the service. To report a vulnerability, email security@withone.ai and do not open a public&nbsp;issue.

## Development

```bash
git clone https://github.com/withoneai/claude-plugin.git
cd claude-plugin
claude plugin validate .
claude --plugin-dir .
```

`claude --plugin-dir .` loads the plugin for one session. Run `/reload-plugins` after you edit a&nbsp;file.

The repo's `.mcp.json` also counts as a project server when you open Claude Code in this folder. Add `"disabledMcpjsonServers": ["one"]` to `.claude/settings.local.json` to avoid seeing One&nbsp;twice.

## Support and license

Email support@withone.ai or [open an issue](../../issues). The plugin is released under the [MIT&nbsp;license](./LICENSE).
