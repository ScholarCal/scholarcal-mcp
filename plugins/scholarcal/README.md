# ScholarCal for Claude Code

![ScholarCal](icon.png)

> **Preview for mock testing only.** Claude Code 2.1.302 includes resolved authorization headers in its stream-json mcp_status response. Do not use a real key with this preview or record or share that response.

## Quick install

1. In ScholarCal, open **Settings → API Keys**. Create a dedicated key with only `agent:read`. Copy it at the one-time reveal. Add `agent:write` only if you want to make changes.
2. In Claude Code, run these commands one at a time.

   ```text
   /plugin marketplace add ScholarCal/scholarcal-mcp#feat/claude-plugin
   /plugin install scholarcal@scholarcal-plugins
   ```

3. Enter the raw key only in the sensitive **ScholarCal API key** prompt. If needed, open `/plugin`, select the installed plugin and choose Configure. Run `/reload-plugins` and check `/mcp`.

Try `/scholarcal:today`, `/scholarcal:find 30 minutes tomorrow` or `/scholarcal:schedule Study Friday at 3 pm for an hour`. Review the plan before confirming any change. For a hard read-only limit, keep write access off.

## Claude app

In a personal workspace, open **Settings → Connectors → Add custom connector**. Name it ScholarCal and enter `https://scholarcal.com/api/mcp`. Choose **API key** and select **Authorization** under **Send as**. If the dialog instead shows **Request headers**, open **Advanced** if needed and add a required `Authorization` header. Enter `Bearer`, one space and a separate read-only key in the value field. Choose **Add**, then connect. This gives Claude access to the tools without the plugin commands. Never share a personal key through a Team or Enterprise connector. Everyone uses the same credential.

## Access and removal

Claude Code stores the sensitive setting in its credential store. Never put it in chat, a command, a URL or a project file. If the server shows “Failed”, 401 or “Needs authentication”, check for a revoked key or extra prefix, replace the key in Configure and reconnect. A scope error means the key lacks permission.

To stop access immediately, revoke the key under **ScholarCal → Settings → API Keys**. Uninstall with `/plugin uninstall scholarcal@scholarcal-plugins` or remove the custom connector in Settings. Revoke each key separately.

The plugin runs no local scripts or hooks. Claude sends the authorization header and tool arguments (such as dates, requests and event details) to ScholarCal over HTTPS. Results return to Claude. The server exposes all tools available to your key, beyond the three shortcuts. [Privacy policy](https://scholarcal.com/privacy) · [MIT license](LICENSE)
