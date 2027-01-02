# Changelog

All notable changes to Supply Chain Security Analyst Agent are listed here. Versions follow semantic versioning.

## v0.3.3

- The public text no longer names specific AI tools: it says any AI assistant or agent.
- The checks on GitHub also run on Python 3.9, the Python that comes with a Mac.

## v0.3.2

- The page has a new title: "Supply Chain Security Analyst: check new tools before they touch your machine". What it runs in stands in the first line under it.
- New part "Make this agent better": how to report a wrong answer or change the text in the browser, without a terminal.
- `tools/check_repo.py` is the crew's current copy.

## v0.3.1

- Fixed: `folder_look.py` gave no flag for a line that deletes your home folder, one of its main folders or the whole disk. The new flag is `mass-delete`. Cleaning up a folder deeper down is not flagged.
- Fixed: `folder_look.py` on an empty folder said "flags to open: 0" with exit 0. It now says that nothing was read (exit 2). A folder with only pictures or fonts is INCOMPLETE (exit 3).
- `SKILL.md` and the README now say what the scripts do not see.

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
