# AGENTS.md

Instructions for an AI agent that reads or edits this repository.

This is the public home of [Taskade](https://www.taskade.com) on GitHub. It holds the README, the guides and comparisons in `docs/`, the images in `media/`, and the issue forms and their scripts in `.github/`. It is not the product source code.

To use Taskade, not to edit this repository, tell your agent: `Set up Taskade for me. Read and follow https://www.taskade.com/SKILL.md`. The hosted MCP server is `https://www.taskade.com/mcp`, and `npx skills add taskade/skills` installs the Taskade skills.

## Primary sources

Take each product fact from a live page on the day of the edit, not from memory and not from an older file in this repository.

- Site index for agents: https://www.taskade.com/llms.txt
- Plans, prices and limits: https://www.taskade.com/pricing.md
- Hosted MCP server: https://www.taskade.com/mcp (send `Accept: text/markdown`), with its tool list at https://www.taskade.com/.well-known/mcp/tools.json
- Developer docs: https://www.taskade.com/docs/llms.txt and https://docs.taskade.com/llms.txt (source: https://github.com/taskade/docs)
- API references: https://www.taskade.com/api/documentation/v1 and https://www.taskade.com/api/documentation/v2
- AI models: https://www.taskade.com/models
- Releases: https://www.taskade.com/changelog.md

## Rules for an edit

- Read [CONTRIBUTING.md](CONTRIBUTING.md) before you edit a file. Its style guide applies to every page.
- Keep a change additive where possible, and do not remove a section that works.
- Add or change a price, a plan limit or a count only after you confirm it on the pricing page.
- For AI models, link the model directory. Do not copy a model list into this repository, because the list changes.
- Use the client names that https://www.taskade.com/mcp uses. Do not invent a statistic, a quote or a customer name.
- Never commit a secret, a token, an email address or a link to a private workspace. This repository is public.
- If you change a file in `.github/scripts/`, run `node --test '.github/scripts/*.test.mjs'`.
- Write the commit subject in the form of the history, for example `docs(readme): Say what changed`.
