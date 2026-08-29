# Box Plugin for Cursor

Search, read, and manage your Box content directly from Cursor — plus tap into
Box AI for Q&A, summarization, and metadata extraction without leaving your
editor.

The plugin provides the Box skill and safety rules. You configure the MCP
server connection through Cursor's MCP settings — no environment variables or
terminal restarts required.

## Prerequisites

You'll need a Box account with access to the
[Box MCP server](https://developer.box.com/guides/box-mcp/remote/). Your Box
admin may need to enable the MCP server integration in the
[Admin Console](https://developer.box.com/guides/authorization/).

### Create a Box OAuth 2.0 app

Two valid Box-side paths exist. Prefer the Admin Console integration when you
have admin access; otherwise create a Developer Console OAuth app.

**Option A — Box Admin Console (preferred for Box AI):**

1. Sign in to the [Box Admin Console](https://app.box.com/master).
2. Go to **Integrations**, filter by **MCP**, and open **Custom Box MCP Server**
   (or **Box MCP Server**). Enable it if it is disabled.
3. **Configuration → Add Integration Credentials**. Name the credential set
   (for example, "Cursor").
4. Copy the **Client ID** and **Client Secret**. Do not paste them into chat
   or commit them to git.
5. Register every Cursor redirect URI you will use (see the table below).
6. Enable scopes that include Box AI, at minimum `root_readwrite` and
   `ai.readwrite`. Add `docgen.readwrite` only if you need Doc Gen.

**Option B — Developer Console OAuth app:**

Head to the [Box Developer Console](https://app.box.com/developers/console)
and [create a new Custom App with OAuth 2.0 authentication](https://developer.box.com/guides/authentication/oauth2/oauth2-setup/).
Grab your **Client ID** and **Client Secret** from the app's Configuration
tab, then add the same redirect URIs and scopes.

Register **all** of these redirect URIs if you use both the desktop editor and
Cursor Cloud Agents (including agents started from GitHub):

| Surface | Redirect URI |
|---|---|
| Cursor desktop (custom scheme) | `cursor://anysphere.cursor-mcp/oauth/callback` |
| Cursor desktop (loopback) | `http://localhost:8787/callback` |
| Cursor Cloud Agents / cursor.com | `https://www.cursor.com/agents/mcp/oauth/callback` |

Box does not support OAuth Dynamic Client Registration. Cursor must be given
the Client ID and Client Secret, and the OAuth app must allowlist the redirect
URI for the surface that will complete login. A Cloud Agent OAuth attempt that
only has the `cursor://` URI registered fails with an invalid-redirect error
and Box AI tools never appear.

### Add the Box MCP server (desktop)

Open Cursor's MCP settings (or edit `~/.cursor/mcp.json` directly) and add
the Box server with your credentials:

```json
{
  "mcpServers": {
    "box": {
      "url": "https://mcp.box.com",
      "auth": {
        "CLIENT_ID": "your_client_id",
        "CLIENT_SECRET": "your_client_secret"
      }
    }
  }
}
```

Return to **Settings → Tools and MCPs** and click **Connect** to finish OAuth.

### Add the Box MCP server (Cloud Agents / GitHub)

Box AI is **not** a model in Cursor's model picker. Cloud Agents on this GitHub
repo talk to Box AI only after the hosted MCP server at `https://mcp.box.com`
is added and OAuth-connected for that agent. GitHub repo access and Box AI
access are separate connections.

1. Open [cursor.com/agents](https://cursor.com/agents).
2. Click the **+** button next to the prompt bar → **MCP Servers** → **Add MCP**.
3. Add a custom HTTP server:
   - URL: `https://mcp.box.com`
   - Name: `box` (or `box-remote-mcp`)
   - Auth: static OAuth Client ID and Client Secret from the Box app above
4. Click **Connect** / **Authenticate** and complete Box login in the browser.
   Cursor sends `https://www.cursor.com/agents/mcp/oauth/callback` as the
   redirect URI — that value must already be on the Box app.
5. Start a **new** Cloud Agent on this repository (or reconnect MCP in the
   current run). Box AI tools such as `ai_qa_single_file`, `ai_qa_multi_file`,
   `ai_extract_*`, and `ask_agent` are available only after `who_am_i`
   succeeds.

On a Team plan, admins can instead add the same HTTP server under
[Dashboard → Integrations & MCP](https://cursor.com/dashboard/integrations)
so Cloud Agents share it. OAuth remains per-user.

Do not put Client ID, Client Secret, or access tokens in this repository's
`mcp.json`. The root file only declares the endpoint; each Cursor client
stores credentials in its own settings.

## Installation

**From the Marketplace (recommended):**
Install the Box plugin from the [Cursor Marketplace](https://cursor.com/marketplace).

**Manual installation:**

1. Clone this repository into Cursor's local plugins directory:
   ```sh
   git clone https://github.com/box/box-for-ai.git ~/.cursor/plugins/local/box
   ```
2. Restart Cursor or run **Developer: Reload Window**.

The skill and rules are configured automatically once the plugin is installed.

## What's included

| File | What it does |
|---|---|
| `skills/box/SKILL.md` | Teaches the agent Box best practices — API integration patterns, MCP tool usage, and workflow guidance |
| `rules/box.mdc` | Enforces safety guardrails — confirmation prompts for destructive actions, hub modifications, and content display preferences |

## Plugin metadata

- `plugin.json` - Plugin manifest (name, description, keywords, logo, homepage)
- `marketplace.json` - Marketplace listing for plugin discovery

## Links

- [Box MCP Server docs](https://developer.box.com/guides/box-mcp/remote/)
- [Box MCP Cursor setup](https://developer.box.com/guides/box-mcp/integrations/cursor)
- [Box MCP tools (includes Box AI)](https://docs.box.com/en/box-mcp/tools)
- [Box OAuth 2.0 setup](https://developer.box.com/guides/authentication/oauth2/oauth2-setup/)
- [Box Developer Console](https://app.box.com/developers/console)
- [Cursor MCP docs (redirect URIs)](https://cursor.com/docs/mcp)
- [Cursor Cloud Agent MCP](https://cursor.com/docs/cloud-agent/capabilities)
- [Cursor Plugin Docs](https://cursor.com/docs/plugins)
