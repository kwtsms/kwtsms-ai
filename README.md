<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme-header-dark.png">
  <img alt="kwtSMS for Claude Code" src=".github/assets/readme-header-light.png">
</picture>

# kwtSMS for AI coding agents

A Claude Code plugin marketplace from [kwtSMS](https://www.kwtsms.com), the SMS gateway in Kuwait. The `kwtsms` plugin
gives Claude Code:

- **SMS tools** through the hosted kwtSMS MCP server (`https://mcp.kwtsms.com/mcp`): send SMS, balance, Sender IDs,
  coverage, number checks and message status. Preview and test mode by default; nothing reaches a phone until you
  switch live sending on.
- **A kwtSMS skill**: Claude knows the kwtSMS API, phone number rules, Arabic and English part counting, test mode and
  error codes when it writes or fixes your integration code.

Setup guide and use cases: [kwtsms.com/integrations/ai.html](https://www.kwtsms.com/integrations/ai.html)

## What you can ask Claude Code

- "Here is my customer list. Write a short Arabic offer for the weekend sale and send it to everyone."
- "Text everyone in this sheet whose order is ready."
- "When the build finishes, text me. If the tests fail, send me an SMS."
- "What is my balance? Which Sender IDs do I have? Did my last message arrive?"
- "Add OTP login by SMS to this app with kwtSMS, and test it in test mode."

Numbers are fixed for you (Arabic digits, `+`, `00`, spaces, duplicates), messages are cleaned, and every send starts
as a preview with the number of messages and credits. Nothing reaches a phone until you switch live sending on.

## Install

One command in your terminal (Claude Code 2.1.292 or newer):

```bash
claude plugin install kwtsms --marketplace kwtsms/kwtsms-ai
```

Or inside Claude Code, type:

```
/plugin install kwtsms --marketplace kwtsms/kwtsms-ai
```

Then sign in once: type `/mcp` in Claude Code, pick `kwtsms` and choose Authenticate. A kwtSMS page opens in your
browser: enter your kwtSMS API username and password, pick your Sender ID, and choose whether live sending is allowed
(off by default). Claude never sees your password. To change these later, sign in again from `/mcp`.

Older Claude Code: `claude plugin marketplace add kwtsms/kwtsms-ai`, then `claude plugin install kwtsms@kwtsms`.

Get an API username and password from your kwtSMS account ([sign up](https://www.kwtsms.com/cportal/signup/?utm_source=ai&utm_medium=readme&utm_campaign=integrations)). Use a
dedicated API user for AI tools, not your main login.

## Use it

> "What is my kwtSMS balance?"
>
> "Preview an SMS 'Your order is ready' to 965XXXXXXXX"
>
> "Add OTP login by SMS to this Laravel app using kwtSMS"

For sending, Claude shows a preview first (numbers, parts, credits). Test sends are not delivered; their credits are
held until you delete them from the Queue in your kwtSMS account. Live sends need your setting and your confirmation.

## Other AI tools

- claude.ai and Claude Desktop: add a custom connector with the URL `https://mcp.kwtsms.com/mcp` and sign in.
- Other MCP clients (Cursor, VS Code), or to run the server yourself: [kwtsms-mcp](https://github.com/kwtsms/kwtsms-mcp).
- The kwtSMS skill alone, for Cursor, Codex, GitHub Copilot, Windsurf, Gemini CLI, Cline and other agents
  ([skills.sh](https://skills.sh)):

  ```bash
  npx skills add kwtsms/kwtsms-ai --skill kwtsms
  ```
- Command line and scripts: [kwtsms-cli](https://github.com/kwtsms/kwtsms-cli).
- The skill follows the open Agent Skills format and works in other agents that read `SKILL.md` files. The same file
  is at `skills/kwtsms/SKILL.md` (for skill directories) and `plugins/kwtsms/skills/kwtsms/SKILL.md` (for the plugin).

## Support

[kwtsms.com/support.html](https://www.kwtsms.com/support.html)

## License

MIT
