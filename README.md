<!-- markdownlint-disable MD001 MD041 -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://docs.cambercloud.com/img/Logo_white.png">
    <img alt="CamberCloud" src="https://docs.cambercloud.com/img/Logo_black.png" width=80%>
  </picture>
</p>

<h3 align="center">
Remote data science agents for Snowflake, Databricks & BigQuery in Claude/Cursor via MCP
</h3>

<p align="center">
| <a href="https://docs.cambercloud.com/docs/camber-mcp"><b>Documentation</b></a> | <a href="https://glama.ai/mcp/connectors/com.cambercloud.camber-mcp/camber-mcp-server"><b>Glama</b></a> | <a href="https://registry.modelcontextprotocol.io/?q=com.cambercloud.camber-mcp%2Fcamber-mcp-server"><b>Registry modelcontextprotocol</b></a> 
|
</p>

☁️ We host our MCP server at https://camber-mcp.cambercloud.com/mcp.

<!-- Join Slack here -->

# Camber MCP

CamberCloud runs a remote **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** server. Connect it to the AI apps you already use, such as Claude, Cursor, Antigravity IDE, VS Code with GitHub Copilot, and ChatGPT, by signing in with your Camber account. Once connected, an app can use tools such as **`agents_chat_start`** to talk to [Camber agents](https://docs.cambercloud.com/docs/agents/) and [agent teams](https://docs.cambercloud.com/docs/agent-teams/) with the same **@mention** tags as in Nova, create new agents, and move a local project into Camber with the Context Mirror skill.

The page has four parts: **[Set up Camber MCP](#set-up-camber-mcp)** (shared for every client), **[MCP clients](#mcp-clients)** (a guide for each app), **[Camber MCP tools](#camber-mcp-tools)** (technical reference), and **[Camber MCP skills](#camber-mcp-skills)**.

## Set up Camber MCP

> **Heads-up:** The Camber CLI is optional for basic chat. You need the [Camber CLI](https://docs.cambercloud.com/docs/camber-cli/) on your computer for local workflows such as [Context Mirror](https://docs.cambercloud.com/docs/camber-mcp/skills/context-mirror/) and downloading agent output files from Stash. See [Installation](https://docs.cambercloud.com/docs/camber-cli/installation/) and [Login](https://docs.cambercloud.com/docs/camber-cli/login/).

### Sign in with your Camber account

Camber MCP uses **OAuth**. Your client opens a browser window, you sign in with your Camber account, and you approve access. There is **no API key** and **no Client Secret** to manage.

Each client app has its own **public OAuth Client ID**. Use the ID for the app you are connecting:

| App | OAuth Client ID |
| --- | --- |
| Claude (Claude Code, Claude Desktop, Claude.ai) | `IPUNLiAS5zj2ZS8B` |
| Cursor | `F5jr4lJdWRpXrK3Z` |
| Antigravity IDE | `EG70TqeICYsrofgQ` |
| VS Code / GitHub Copilot | `2GXJymqq6nYl8NR5` |
| ChatGPT / Codex | Not needed. Install the official Camber plugin. |

### Camber MCP server endpoint

Every client must use this **HTTP** MCP endpoint:

`https://camber-mcp.cambercloud.com/mcp`

Once connected, call the `user_info` tool to verify the account.

### Set up with an AI coding agent

You can also hand the ready-made **Connect Camber MCP** prompt to your AI coding agent. It adds Camber to the client it runs in and asks you to sign in before verifying the connection. Copy it from [Set up with an AI coding agent](https://docs.cambercloud.com/docs/camber-mcp/#set-up-with-an-ai-coding-agent).

## MCP clients

Choose the guide for the app you use. Every client connects to the same endpoint and signs in with your Camber account. Agent addressing uses the same **@mention** tag formats as in Nova.

| App | How you connect | Setup guide |
| --- | --- | --- |
| **Claude Code** | Add the server with `claude mcp add`, then sign in with `claude mcp login`. | [Connect Camber to Claude](https://docs.cambercloud.com/docs/camber-mcp/claude/) |
| **Claude Desktop and Claude.ai** | Add Camber as a custom connector in **Settings** > **Connectors**. | [Connect Camber to Claude](https://docs.cambercloud.com/docs/camber-mcp/claude/) |
| **Cursor** | Add the server to `~/.cursor/mcp.json`, then connect in **Tools & MCP**. | [Connect Camber to Cursor](https://docs.cambercloud.com/docs/camber-mcp/cursor/) |
| **Antigravity IDE** | Add a custom MCP server in `~/.gemini/config/mcp_config.json`. | [Connect Camber to Antigravity IDE](https://docs.cambercloud.com/docs/camber-mcp/antigravity/) |
| **VS Code with GitHub Copilot** | Add the server to `~/.copilot/mcp-config.json` and use it in Copilot Chat Agent mode. | [Connect Camber to VS Code](https://docs.cambercloud.com/docs/camber-mcp/vscode-copilot/) |
| **ChatGPT and Codex** | Install the official Camber plugin from the ChatGPT Plugins directory. | [Connect Camber to ChatGPT and Codex](https://docs.cambercloud.com/docs/camber-mcp/chatgpt-codex/) |

### Claude Code

[Claude Code](https://code.claude.com/docs/en/overview) is Anthropic's agentic CLI. Install it and sign in per Anthropic's documentation, then register the Camber server.

> **Claude Pro (or eligible plan) required:** Claude Code needs an active **[Claude Pro](https://claude.com/pricing)** subscription or another plan that includes Claude Code. CamberCloud does not replace Anthropic's requirements.

**Global** (all projects on this machine):

```bash
claude mcp add --transport http --scope user \
  --client-id IPUNLiAS5zj2ZS8B \
  --callback-port 17653 \
  camber-mcp https://camber-mcp.cambercloud.com/mcp
```

**Project-only** (shared with everyone working in the current repository):

```bash
claude mcp add --transport http --scope project \
  --client-id IPUNLiAS5zj2ZS8B \
  --callback-port 17653 \
  camber-mcp https://camber-mcp.cambercloud.com/mcp
```

> **Callback port already in use?** Camber also supports ports `17654` and `17655`. Run `claude mcp remove camber-mcp`, then repeat the command with `--callback-port 17654` or `--callback-port 17655`.

Then sign in from your terminal with `claude mcp login camber-mcp`, or type **`/mcp`** in Claude Code, pick **`camber-mcp`**, and finish in the browser.

#### Use agents in Claude Code

In the Claude Code terminal, start your message with `camber` and the agent's tag (your UI may show the **`agents_chat_start`** tool and JSON). Example:

```text
camber @username.agent_alias Your question here
```

Example: `camber @camberuser.titanic How many passengers?`

![Claude Code terminal: Camber MCP calling the Titanic agent](https://docs.cambercloud.com/images/camber-mcp/camber-mcp-titanic-demo.png)

### Claude Desktop and Claude.ai

1. Open **Settings**, then **Connectors**.
2. Select **Add custom connector**.
3. For the URL, paste `https://camber-mcp.cambercloud.com/mcp`.
4. If it asks for OAuth details, paste the Claude Client ID `IPUNLiAS5zj2ZS8B` and leave the Client Secret empty. If you don't see the Client ID box, open **Advanced settings** first.
5. Select **Connect**, sign in with your Camber account, and approve access.

### Cursor

[Cursor](https://cursor.com/) connects to Camber's remote HTTP MCP server with OAuth. Add this entry to `~/.cursor/mcp.json` (inside the existing `mcpServers` object if the file already has other servers):

```json
{
  "mcpServers": {
    "camber-mcp": {
      "url": "https://camber-mcp.cambercloud.com/mcp",
      "auth": {
        "CLIENT_ID": "F5jr4lJdWRpXrK3Z",
        "scopes": ["openid", "profile", "email"]
      }
    }
  }
}
```

1. Open **Cursor Settings** and go to **Tools & MCP**.
2. Find **camber-mcp** and select **Connect**.
3. Sign in with your Camber account in the browser and approve access.

#### Use agents in Cursor

1. Open **Chat** or **Agent** mode.
2. Make sure **MCP tools** are allowed. Cursor should list tools from **`camber-mcp`** (for example **`agents_chat_start`**, **`agents_list`**).
3. Address your agent with the same tags as in Nova: `@<username>.<agent_alias>` or `@<teamname>.<agent_alias>`.

### Antigravity IDE

Add this entry to `~/.gemini/config/mcp_config.json` (**MCP Servers** > **Manage MCP Servers** > **View raw config**):

```json
{
  "mcpServers": {
    "camber-mcp": {
      "serverUrl": "https://camber-mcp.cambercloud.com/mcp",
      "oauth": { "clientId": "EG70TqeICYsrofgQ" }
    }
  }
}
```

Then open **Agent Settings** > **Customizations**, select **Authenticate** next to **camber-mcp**, sign in, and paste the authorization code from the browser back into the IDE.

### VS Code with GitHub Copilot

1. Run **`MCP: Open User Configuration`** from the Command Palette and add:

```json
{
  "mcpServers": {
    "camber-mcp": {
      "type": "http",
      "url": "https://camber-mcp.cambercloud.com/mcp"
    }
  }
}
```

2. Run **`MCP: List Servers`**, select **camber-mcp**, then **Start Server**.
3. VS Code says **Dynamic Client Registration not supported**. This is expected. Select **Copy URIs & Proceed**.
4. When asked for a **Client ID**, enter `2GXJymqq6nYl8NR5`. Leave the **Client Secret** empty.
5. Allow the sign-in, then select **Allow Access** on the Camber page in your browser.

MCP tools only work in Copilot Chat's **Agent** mode. See the [VS Code guide](https://docs.cambercloud.com/docs/camber-mcp/vscode-copilot/) for troubleshooting.

### ChatGPT and Codex

Camber is an official plugin in the [ChatGPT Plugins](https://chatgpt.com/plugins) directory, published by **CamberCloud, Inc.** Search for **Camber**, select **Install plugin**, sign in with your Camber account, and select **Allow Access**. You don't need Developer mode, a server URL, or a Client ID.

## Camber MCP tools

The **`camber-mcp`** server exposes these tools. Your MCP client lists the live parameters for each one. See the [tools reference](https://docs.cambercloud.com/docs/camber-mcp/tools/) for full details.

| Tool | Purpose |
| --- | --- |
| **`usage_guide`** | Returns onboarding instructions for the session: OAuth, tools, optional local CLI workflows, and how to find skills. |
| **`user_info`** | Shows the authenticated Camber user and available teams. |
| **`teams_list`** | Lists the team and personal workspaces you can select. |
| **`teams_select`** | Selects the active team or personal workspace. |
| **`agents_create`** | Creates a personal or team Camber agent. |
| **`agents_list`** | Lists available Camber agents by scope. |
| **`agents_chat_start`** | Starts a chat with a Camber agent by `@owner.alias` tag. Returns right away with a conversation ID and chat link. |
| **`agents_chat_status`** | Checks a chat started with `agents_chat_start` and returns the reply when it is done. |
| **`agent_teams_list`** | Lists agent teams in a workspace and returns their chat tags. |
| **`agent_teams_chat_start`** | Starts a chat with an agent team by its `@owner.alias` tag. Returns right away with a conversation ID and chat link. |
| **`agent_teams_chat_status`** | Checks a chat started with `agent_teams_chat_start`. Reports each member's progress and returns the reply when it is done. |

### `agents_chat_start`

Start a chat with a Camber agent. Agent work can take minutes, so this tool does not wait for the reply. It sends your message and returns right away with a `conversation_id` and a link to follow the chat live. Then your client calls `agents_chat_status` to get the reply.

| Parameter | Description |
| --- | --- |
| **`agent_tag`** | Tag of the agent to chat with. Include the leading `@`; format is `@<owner_name>.<agent_alias>` (for example, `@camber_user.ai-agent-1`). |
| **`message`** | The message to send to the agent. |
| **`agent_version`** | Optional agent version, such as `v1`. Uses the latest version when omitted. |
| **`conversation_id`** | Optional ID of an existing conversation to continue. Use the `conversation_id` from an earlier call to keep the context. |
| **`stop`** | Set to `true` to stop the conversation's current response and send this message instead. Requires `conversation_id`. |

A conversation runs one response at a time. If you continue a conversation that is still responding, the call fails until it finishes, unless you set `stop` to `true`.

### `agents_chat_status`

Check a chat started with `agents_chat_start`. The tool checks twice over about 30 seconds and returns the latest status. Your client keeps calling it until the status is `idle` or `failed`.

| Parameter | Description |
| --- | --- |
| **`conversation_id`** | The `conversation_id` returned by `agents_chat_start`. |

The result includes `status` (`running`, `idle`, or `failed`), `content` (the reply, once finished), `output_stash_files` (output files as `stash://` paths, which you can copy locally with [`camber stash cp`](https://docs.cambercloud.com/docs/camber-cli/stash/)), and `chat_url`.

### `agents_list`

List [Camber agents](https://docs.cambercloud.com/docs/agents/) you can use, with optional **scope** and **pagination**. Returns agent metadata and page info (for example total count and page size).

| Parameter | Description |
| --- | --- |
| **`scope`** | Which agents to include: `community` (community agents), `system` (system agents), or `team` (agents for a specific team). Omit or leave unset to list **your personal** agents. |
| **`team_name`** | When **`scope`** is `team`, the team's unique name. Ignored for other scopes. |
| **`page`** | Page number to fetch (default: **1**). |
| **`size`** | Agents per page (default: **20**). |

### `agents_create`

Create a Camber agent. Creates a personal agent by default. Pass `team_name` to create it for a team you belong to.

| Parameter | Description |
| --- | --- |
| **`name`** | Display name for the agent. |
| **`alias`** | Alias used in the agent tag, for example `my-agent` in `@owner.my-agent`. |
| **`description`** | Optional short description of the agent. |
| **`instructions`** | Optional instructions that define the agent behavior. |
| **`team_name`** | Optional team unique name. Omit for a personal agent. |
| **`structured_output`** | Whether the agent should return structured output. Default is `false`. |

### Agent teams and workspaces

- **`agent_teams_list`** takes optional `team_name`, `search`, `page` (default **1**), and `size` (default **20**). Use a returned `tag` as `agent_team_tag`.
- **`agent_teams_chat_start`** takes `agent_team_tag`, `message`, and optional `conversation_id` and `stop`. Send `agent_team_tag` again with every follow-up in the same conversation.
- **`agent_teams_chat_status`** takes `conversation_id` and works like `agents_chat_status`, plus `members`: each team member the leader handed work to, with an `agent` tag and a `status` of `running`, `completed`, `failed`, or `cancelled`.
- **`teams_select`** takes exactly one of `team_name` or `personal=true`. Changing workspace may stop a running Jupyter server in the previously selected workspace.

## Camber MCP skills

On top of the tools, Camber MCP ships **skills**: ready-made instructions your assistant loads only when it needs them. A client that can read MCP resources loads a skill on its own when you ask for something it covers.

**[Context Mirror](https://docs.cambercloud.com/docs/camber-mcp/skills/context-mirror/)** moves a local project into a Camber agent, and back. Ask your coding agent to "mirror this project into Camber" and it can create or update the matching agent, upload your project files, chat history, and skills, pull a mirrored agent back to your machine, and push local changes back up. It needs the [Camber CLI](https://docs.cambercloud.com/docs/camber-cli/installation/), installed and logged in.
