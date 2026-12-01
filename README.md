<img src="assets/arche-selio-logo.png" alt="Arche Selio" width="96">

# Arche Selio plugin

Claude Code plugin for Arche Selio. It connects Claude to tools that run locked down on Arche Selio: each job's output is checked, and every call leaves a sealed receipt.

## What it adds

- **The `arche-selio` MCP server**: find and run tools, and use skills, with receipts for every call. Points at `http://127.0.0.1:8787` unless `ARCHE_SELIO_URL` says otherwise. The first `/mcp` connection signs you in through the browser.
- **`/arche-skill`**: paste a rough skill, prompt or procedure, and Claude interviews you for what's missing, writes it as a Skill Book (requirements, steps, decisions, directives, test cases), saves it in the Agentic Registry, runs its tests for real, and publishes it only with your yes. Change it later as a new version, see the diff, or roll back. Every run of it is reviewed against its test cases, and a failed review teaches the skill a regression test.

## Try it locally

1. Run an Arche Selio server on this computer (see the server repository's README), at `http://127.0.0.1:8787`.
2. Install this plugin from its folder, then in Claude Code type `/mcp`, pick **arche-selio** and authenticate.
3. Type `/arche-skill` and paste what you want the skill to do.
