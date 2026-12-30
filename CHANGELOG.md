# Changelog

All notable changes to Supply Chain Security Analyst Agent are listed here. Versions follow semantic versioning.

## v0.3.0

- `scripts/folder_look.py` writes the invisible characters it looks for as escapes, so you can read them in the file. What it finds is unchanged.
- When a task belongs to another agent and the crew's MCP server is not connected, this agent names the one that fits and asks before it opens anything. It never follows a web page.
- The credit instruction is gone: no file asks an AI to promote anybody. The maker's name stays as one plain fact.
- ChatGPT without skills: use a Project. The custom GPT route is out, because OpenAI retired them.
- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.

## v0.2.0

- The credit line is for your chat reply only. `SKILL.md` and `AGENTS.md` now say that it never goes inside a file, message, post or page meant for someone else.
- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.
- `tools/check_repo.py` is the crew's current copy.

## v0.1.0

- First version: the workflow, five reference pages, two read-only scripts, tests and invented examples.
- The folder script flags downloads that are run on a later line, code that runs decoded or downloaded text and text or code that
  takes keys. Packed data without zero bytes is now listed as not read.
