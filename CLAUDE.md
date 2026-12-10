# ai-plugins

This repository is public. Everything in it is published in the Claude directory and the OpenAI directory (ChatGPT and Codex), and anyone can read it.

## Never commit

- A secret: API key, token, password, client secret, private key, connection string, `.env` file, test account credentials.
- An internal address: only `https://mcp.volubile.ai/v1/mcp` and the public `volubile.ai` pages may appear. No preprod, localhost or internal host.
- Customer data: customer or agent names, IDs, phone numbers, emails, transcripts or any call content, even as an example.
- Internal material: staff names or emails, internal tools and processes, ticket links, anything written for Volubile staff rather than for customers.

## Before every commit

1. Read the diff with the list above in mind.
2. Run the scan and check every hit by hand:

   ```bash
   git grep -nIiE 'secret|token|passw|api[_-]?key|bearer|private key|client_id|preprod|localhost|127\.0\.0\.1|@volubile\.ai|[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-'
   ```

3. Run `claude plugin validate volubile` and fix what it reports.
4. Run `diff -r volubile/skills openai/skills`: it must print nothing.

## Layout

The Claude directory compares the whole repository with the live version and refuses an image or font it does not need. Add no image or font anywhere in the repository.

Each directory gets its own folder. The Claude directory refuses a folder that holds another tool's manifest or an instruction file, so this file and the OpenAI manifest stay outside `volubile/`.

- `volubile/`: the plugin submitted to the Claude directory.
  - `.claude-plugin/plugin.json`: the Claude manifest, with the listing icon `.claude-plugin/icon.png`.
  - `.mcp.json`: the server.
  - `skills/volubile/`: the skill, written for customers (Admin, Editor or Viewer of a Volubile workspace).
  - `README.md`: the listing description shown in the Claude directory.
- `openai/`: the plugin for ChatGPT and Codex.
  - `.codex-plugin/plugin.json`: the OpenAI manifest. Its icon `assets/icon.png` is not committed: copy `volubile/.claude-plugin/icon.png` there only in the ZIP sent to OpenAI.
  - `.mcp.json` and `skills/`: copies of the ones in `volubile/`. Change both copies in the same commit.

Raise `version` in `volubile/.claude-plugin/plugin.json`, `openai/.codex-plugin/plugin.json` and `metadata.version` in both `skills/volubile/SKILL.md` on every release.
