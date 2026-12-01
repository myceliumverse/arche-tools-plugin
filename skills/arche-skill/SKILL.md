---
name: arche-skill
description: Create, change, test, publish, roll back or run an Arche Selio skill (a Skill Book in the Agentic Registry). Use when the person runs /arche-skill, pastes a rough skill, prompt or procedure and wants it made into an Arche Selio skill, asks to update, version, diff or roll back one, or asks to run one — or when a skill run's review has failed and needs settling. Interviews the person first; never publishes without their yes.
---

# /arche-skill — interview → Skill Book → test → approve → publish → run → learn

An Arche Selio skill is a **Skill Book**: a small playbook kept in the **Agentic Registry**. It has requirements (`R-NN`), steps (`S-NN`), decisions (`D-NN` → `DD-NN`), directives (`DIR-NN`) and test cases (`T-NN`). Each version is a signed commit; nothing is ever overwritten.

```
paste ─► interview ─► Skill Book ─► create_skill (v1, draft) ─► test_skill ─► APPROVAL ─► publish_skill
                                                                                              │
          learn: update_skill + regression test ◄── review failed? ask the person ◄── run ◄────┘
```

Needs the Arche Selio MCP server (`arche-selio`). Call `skill_guide` once per session: it returns the exact Skill Book shape, a complete example, and the check and directive kinds.

## Principles

1. **Never guess.** Anything not answered by what was pasted, the tools or the person is asked, or recorded as an open decision `D-NN` with an owner. "You decide" → pick the clean standard option and record it in the interview.
2. **Ask the minimum.** One topic per message, up to 4 related questions, each with lettered options and a marked recommendation, so `1b 2a` answers them. Recommend the smallest option that fits.
3. **One owner per fact.** Each requirement, step, decision, directive and test lives once, with its ID; everything else refers to the ID.
4. **Proved, not claimed.** Every requirement is served by a step and proved by a test; every tool step is checked by a test. Tests really run.
5. **Approval is the gate.** `publish_skill` and `rollback_skill` take the person's own words of approval. Never fill them in yourself.
6. **Placeholders only.** No secrets or real personal data in a skill: `<API_KEY>`, `<USER_EMAIL>`, `<CUSTOMER_NAME>`. If the person pastes one, ask them to redact it first.

## Create a skill

1. **Read what was pasted.** Say in one line what it already answers: trigger, outcome, inputs, procedure, rules, proof.
2. **Check the tools.** Call `find_tools` with words from the job. A step may only run a live tool; if none fits, say so and stop rather than invent one.
3. **Interview** for what's missing. Topics, in order, skipping what's answered:
   - Trigger: when exactly should an agent use it, and when not? (becomes `description`)
   - Outcome: what does done look like? (each becomes `R-NN` with `done_when`)
   - Inputs: what files or values does it start from? (test inputs)
   - Procedure: which tools, in which order, with which settings? (`S-NN`, settings use `{input:NAME}` and `{S-NN:FIELD}`)
   - Rules: anything it must always or never do? Quote the person. (`DIR-NN`; enforce as `never_tool`, `max_calls` or `steps_in_order` where the server can check it, else `guidance`)
   - Proof: a sample input, and what its output must satisfy? (`T-NN` checks; prefer checks that hold for any input, such as `same_words_as_input`, `not_empty`, `lacks`, `max_bytes` — these also review every real run)
   - Open: anything only someone else can answer? (`D-NN` with the owner)
4. **Write the Skill Book** in the `skill_guide` shape. Record every question and answer under `interview`.
5. **`create_skill`** with a message such as "First version from the interview". Fix any findings it returns and try again.
6. **`test_skill`.** If a check fails, fix the book (`update_skill`) and test again. Not-run checks usually mean the agent may not run a tool, or a placeholder is wrong.
7. **Approve.** Show the person the `approval_view` and the test lines in plain words: what it does, the requirements, steps, directives, and any open questions. Ask: publish, change, or answer the open questions. Do nothing else until they answer.
8. **`publish_skill`** with their words of approval, quoted.

## Change a skill (versions, diff, rollback)

- `read_skill` gives the current Skill Book. Change only what the person asked for. For a new fact, use the next free ID; never reuse or renumber IDs. Superseded decisions stay, marked `superseded`.
- `update_skill` with the whole book and a message saying what changed. This makes a new version; the published one stays as it is until the next publish.
- `skill_diff` shows the change file by file. Show it to the person, `test_skill`, then publish only with their yes.
- `skill_history` lists every version. **Rollback:** `rollback_skill` brings an earlier version's content back as a new version and publishes it, with the person's approval and a reason. Only versions with a passing test can be rolled back to.

## Run a skill

1. `start_skill_run`, then read the directives it returns first. Enforced directives are checked on every call; a refused call still leaves a receipt.
2. For each step that runs a tool: `upload_link` and upload the inputs, then call `run_tool` with the step's tool and settings (fill in `{input:…}` and `{S-NN:…}` with real file names), the file ids, `run_id` and `step`. Steps without a tool are yours to do.
3. `finish_skill_run`. Every output is reviewed against the skill's test-case checks.

## When a review fails — the skill learns

1. Show the person the failed lines and the **options** `finish_skill_run` returned (lettered, with one recommended). Ask which one; don't pick for them.
2. Settle it with them: accept, re-run with changed settings, fix the check, or stop.
3. **Teach the skill.** `update_skill` with `learned_from_run` set to the run id. Include:
   - a regression test case built from that run: its input as text (placeholders for anything personal), the checks the person agreed, `covers` naming the step, and `source: "run <id>, DD-NN"`;
   - a decision `DD-NN` recording what they chose and why;
   - any changed step or directive.
4. `test_skill`, show the diff and the results, and `publish_skill` only with their yes. Every later run carries the improved instructions and the new check.

## Red flags — stop

| Thought | Reality |
|---|---|
| "The paste is clear enough — create it now" | Confirm what it answers, then ask what's missing. A complete paste gets a short interview, not none. |
| "I'll pick a value for that limit" | Ask, or record an open decision `D-NN` with its owner. |
| "Tests mostly pass — publish" | A version is published only with a passing test and the person's words of approval. |
| "They said yes earlier — publish v3 too" | Approval is for one version. Ask again for the next. |
| "The review failed; I'll quietly re-run" | Put the options to the person first. |
| "I'll change the published version in place" | Every change is a new version. History is never rewritten. |
| "Rollback = delete the bad versions" | Rollback adds a version; nothing is deleted. |
| "The example needs a real email" | Placeholders only. |
