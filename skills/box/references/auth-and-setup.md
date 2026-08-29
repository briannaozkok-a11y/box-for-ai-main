# Auth and Setup

## Table of Contents

- MCP server auth
  - Diagnosing auth failures
  - Retrieving credentials from an existing app
  - Creating a Box OAuth 2.0 app
  - Setting up credentials
  - Completing auth
  - Cursor Cloud Agents (GitHub-hosted runs)
- Actor selection checklist
- CLI-first local testing
- Choosing the auth path
- Choosing SDK vs REST
- Inspecting an existing codebase
- Common secrets and config
- Official Box starting points

## MCP server auth

The plugin provides the Box skill and safety rules. The Box MCP server
authenticates via OAuth 2.0, and the connection is managed by the client,
either as part of the installed plugin or through the client's MCP settings.
For platform-specific setup, use the guides linked from the repository root
README.

Prefer the marketplace path first: if the user's client has a connector/plugin
marketplace, direct them to connect to Box through it. For the list of supported
clients, see https://docs.box.com/en/box-mcp/supported-ai-platforms and walk
them through those instructions. Only set up a custom MCP connection if the
client is not on that list.

The Box OAuth app must also have the platform's redirect URI registered. Cursor
uses **different** callbacks per surface — register every URI the user will
authenticate from:

| Surface | Redirect URI |
|---|---|
| Cursor desktop (custom scheme) | `cursor://anysphere.cursor-mcp/oauth/callback` |
| Cursor desktop (loopback) | `http://localhost:8787/callback` |
| Cursor Cloud Agents / cursor.com | `https://www.cursor.com/agents/mcp/oauth/callback` |

Box MCP does not support Dynamic Client Registration. Cloud Agent sessions
started from GitHub will not see Box AI tools until the HTTPS Cloud Agent
callback is allowlisted and the user completes OAuth from
[cursor.com/agents](https://cursor.com/agents) (**+** → **MCP Servers** →
**Add MCP** → `https://mcp.box.com`). Box AI is MCP tools (`ai_qa_*`,
`ai_extract_*`, `ask_agent`), not a model in Cursor's model picker. The Box
app needs the `ai.readwrite` scope for those tools.

If MCP tools are not appearing in the session:

1. Check whether the client shows the Box MCP server as connected. Verify by calling `who_am_i`. If it fails, use the client's MCP authentication or reconnect action to complete OAuth, then retry.
2. If no Box server entry exists, use the platform-specific setup guide linked from the repository README. The following `auth` example is specific to Cursor:

```json
{
  "mcpServers": {
    "box": {
      "url": "https://mcp.box.com",
      "auth": {
        "CLIENT_ID": "<client_id>",
        "CLIENT_SECRET": "<client_secret>"
      }
    }
  }
}
```

If the file already contains other MCP servers, merge the `box` entry into the existing `mcpServers` object — do not overwrite the file. Never write credentials into the conversation or into files inside a repository.

3. Confirm the OAuth app has the correct redirect URI for the **surface in use** (desktop vs Cloud Agents — see the table above). A desktop-only `cursor://` URI will not satisfy Cloud Agent OAuth.
4. Confirm any platform setting required for third-party plugins or MCP integrations is enabled (for Cursor desktop, Settings > Features > "Include third-party Plugins, Skills, and other configs").
5. Restart the editor or start a new Cloud Agent only as a last resort — MCP connections are established at startup.

### Diagnosing auth failures

If MCP tools are unavailable or MCP OAuth fails, run these checks (never print credential values):

1. **Check whether the client shows the Box MCP server as connected.** Verify by calling `who_am_i`. If it fails, use the client's MCP authentication or reconnect action to complete OAuth, then retry.
2. If the platform MCP config has no Box server entry, ask the user whether they already have a Box OAuth 2.0 app:
   - **Yes** — direct them to retrieve their credentials (see "Retrieving credentials from an existing app" below) and then configure them (see "Setting up credentials").
   - **No** — walk them through creating one (see "Creating a Box OAuth 2.0 app") and then configuring the credentials.
3. If credentials are configured but auth still fails, verify the OAuth app has the correct redirect URI for the **surface in use** (desktop `cursor://` / `localhost:8787` vs Cloud Agents `https://www.cursor.com/agents/mcp/oauth/callback`).
4. Confirm any platform setting required for third-party plugins or MCP integrations is enabled (for Cursor desktop, Settings > Features > "Include third-party Plugins, Skills, and other configs").
5. Restart the editor or start a new Cloud Agent only as a last resort — MCP connections are established at startup.

### Retrieving credentials from an existing app

If the user already has a Box OAuth 2.0 app:

1. Go to the [Box Developer Console](https://app.box.com/developers/console).
2. Find the existing app and open it.
3. On the **Configuration** tab, copy the **Client ID** and **Client Secret**.
4. Verify that every Cursor redirect URI the user needs is listed under **OAuth 2.0 Redirect URI** (desktop `cursor://anysphere.cursor-mcp/oauth/callback` and `http://localhost:8787/callback`; Cloud Agents `https://www.cursor.com/agents/mcp/oauth/callback`). Add any missing URI, then click **Save Changes**.
5. Confirm Box AI scope `ai.readwrite` is enabled if the task needs Q&A, extraction, or `ask_agent`.

Then proceed to "Setting up credentials" below.

### Creating a Box OAuth 2.0 app

Walk the user through these steps if they do not already have a Box OAuth app:

1. Go to the [Box Developer Console](https://app.box.com/developers/console).
2. Click **Create New App** and choose **Custom App**.
3. Select **User Authentication (OAuth 2.0)** as the authentication method.
4. Name the app (for example, "Box MCP") and click **Create App**.
5. On the app's **Configuration** tab, copy the **Client ID** and **Client Secret**.
6. Under **OAuth 2.0 Redirect URI**, add the redirect URI for the platform:
   - Cursor desktop: `cursor://anysphere.cursor-mcp/oauth/callback` and `http://localhost:8787/callback`
   - Cursor Cloud Agents: `https://www.cursor.com/agents/mcp/oauth/callback`
   - Claude Code: follow the platform's MCP OAuth callback format
7. Enable scopes needed for the task. Box AI tools require `ai.readwrite` in addition to content access (`root_readwrite`). Add `docgen.readwrite` only for Doc Gen.
8. Click **Save Changes**.

If the user's Box enterprise requires admin approval for new apps, they will need to submit the app for authorization in the [Admin Console](https://developer.box.com/guides/authorization/) before it can complete the OAuth flow.

### Setting up credentials

Add the Box server in your platform's MCP settings/config. Cursor example:

```json
{
  "mcpServers": {
    "box": {
      "url": "https://mcp.box.com",
      "auth": {
        "CLIENT_ID": "<client_id_from_step_5>",
        "CLIENT_SECRET": "<client_secret_from_step_5>"
      }
    }
  }
}
```

Environment-variable setup is not required for MCP credentials. Whether restart is needed depends on platform; if tools do not appear, restart the editor/session and retry.

For **Cursor Cloud Agents** (including runs started from GitHub), do not rely on `~/.cursor/mcp.json`. Add the same `https://mcp.box.com` server from [cursor.com/agents](https://cursor.com/agents): **+** → **MCP Servers** → **Add MCP**, paste the Client ID and Client Secret, then authenticate. Team admins can add the server once under Dashboard → Integrations & MCP; OAuth is still per-user.

### Completing auth

After credentials are configured:

1. Start the OAuth flow using the client's MCP authentication or reconnect action.
2. A browser window opens with the Box login page — the user authorizes the app.
3. Box redirects back to the platform via the registered callback URI.
4. The agent verifies the connection with `who_am_i`.

If the user cannot complete MCP auth immediately, fall back to Box CLI for the current session. See the CLI-first local testing section below.

### Cursor Cloud Agents (GitHub-hosted runs)

GitHub repository access for a Cloud Agent is independent of Box. A run on a
GitHub-hosted `box-for-ai` fork still has no Box AI access until Box MCP is
connected in the Cloud Agent MCP settings.

Walk the user through these steps when `who_am_i` is unavailable in a Cloud
Agent session:

1. Confirm they have Box MCP credentials (Admin Console integration or
   Developer Console OAuth app) with `ai.readwrite` and the Cloud Agent
   redirect URI `https://www.cursor.com/agents/mcp/oauth/callback`.
2. Open [cursor.com/agents](https://cursor.com/agents), click **+** next to
   the prompt → **MCP Servers** → **Add MCP**.
3. Add HTTP server `https://mcp.box.com` with static OAuth Client ID and
   Client Secret. Never ask them to paste those values into the chat.
4. Complete the Box login/consent window.
5. Start a new Cloud Agent on the same repo (or reconnect MCP) and retry
   `who_am_i`. Then Box AI tools from `references/ai-and-retrieval.md` can run.

This Cloud Agent cannot finish Box OAuth on the user's behalf. Do not invent
application code or commit secrets as a substitute for the MCP connection.

## Actor selection checklist

Choose the acting identity before you choose endpoints or debug errors:

- Connected user: use when the product acts on behalf of an end user who linked their Box account.
- Enterprise service account: use when the backend runs unattended against enterprise-managed content.
- App user: use when the product provisions managed Box identities per tenant or workflow.
- Existing token from the platform: use when the surrounding app already resolved auth and passes the token into the Box layer.

Always capture which actor you are using in logs, test output, and the final answer. Many Box bugs are actually actor mismatches.

## CLI-first local testing

When the task is a local smoke test, quick inspection, or one-off verification from Codex, prefer Box CLI before raw REST if `box` is already installed and authenticated.

- Check CLI auth safely with `box users:get me --json`.
- If CLI auth is missing:
  - Fastest OAuth path: `box login -d`
  - Use your own Box app: `box login --platform-app`
  - Use an app config file: `box configure:environments:add PATH`
- Use `--as-user <id>` when you need to verify behavior as a managed user or another actor allowed by the current Box environment.
- Use `-t <token>` only when the task explicitly requires a direct bearer token instead of the current CLI environment.
- For CLI auth guardrails (safe checks, commands to avoid), see `references/box-cli.md`.
- For token-first REST verification, prefer environment-based auth (for example `BOX_ACCESS_TOKEN`) and pass the token via `Authorization: Bearer ...` headers. Avoid printing or echoing token values in logs or command output.

## Choosing the auth path

- Preferred order for agent operations: MCP first, CLI second, direct REST last.
- If MCP auth fails, guide the user through MCP setup and retry before shifting tools.
- If CLI is needed, guide the user through CLI login and verify with `box users:get me --json` before shifting tools.
- Use direct REST only after MCP and CLI remain unavailable (or CLI is explicitly declined) and after the user explicitly approves REST fallback.
- For REST fallback, prefer obtaining a fresh access token from configured Box app credentials/OAuth flow over relying on manually copied short-lived developer tokens.
- Reuse the repository's existing Box auth flow if one already exists.
- Use a user-auth flow when end users connect their own Box accounts and the app acts as that user.
- Use the enterprise or server-side pattern already approved for the Box app when the backend runs unattended or manages enterprise content.
- Treat impersonation, app-user usage, token exchange, or downscoping as advanced changes. Add them only when the product requirements clearly demand them.
- Verify the exact flow against the current auth guides before introducing a new auth path or changing scopes.

## Choosing SDK vs REST

- Use an official Box SDK when the target language already has one in the codebase or the team prefers SDK-managed models and pagination.
- Use direct REST calls when the project already centers on a generic HTTP client, only a few endpoints are needed, or SDK support does not match the feature set.
- In agent-driven operations, direct REST is a fallback path. Do not use it by default when MCP or CLI can be set up.
- Avoid mixing SDK abstractions and handwritten REST calls for the same feature unless there is a clear gap.
- Preserve the project's existing retry, logging, and error-normalization patterns.

## Inspecting an existing codebase

Search for:

- `box`
- `BOX_`
- `client_id`
- `client_secret`
- `enterprise`
- `shared_link`
- `webhook`
- `metadata`

Confirm:

- Where access tokens are issued, refreshed, or injected
- Whether requests are user-scoped, service-account-scoped, or app-user-scoped
- Whether the codebase already has pagination, retry, and rate-limit helpers
- Whether webhook verification already exists
- Whether file and folder IDs are persisted in a database, config, or user settings

## Common secrets and config

- Client ID and client secret
- Private key material or app config used by the approved Box auth flow
- Enterprise ID, user ID, or app-user identifiers when relevant
- Webhook signing secrets
- Default folder IDs
- Metadata template identifiers and field names
- Shared link defaults such as access level or expiration policy
- Box CLI environment names or `--as-user` conventions when the team uses CLI-based operations

## Official Box starting points

- Developer guides: https://developer.box.com/guides
- API reference root: https://developer.box.com/reference
- SDK overview: https://developer.box.com/guides/tooling/sdks/
- Authentication guides: https://developer.box.com/guides/authentication/
- CLI guides: https://developer.box.com/guides/cli
- CLI OAuth quick start: https://developer.box.com/guides/cli/quick-start

Check the current Box docs before introducing a new auth model, changing scopes, or changing Box AI behavior, because auth guidance and SDK coverage can evolve independently from the content endpoints.
