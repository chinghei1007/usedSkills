---
name: ui-loop-core
description: Shared contract for the UI loop skills. ui-fix-loop, ui-logic-loop, and ui-verify-loop load it. It owns tiers, states, approval, element access, execution, git workflow, build checks, evidence, and close-out.
---

# UI Loop Core

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> REVIEW
  REVIEW --> PREVIEW
  PREVIEW --> APPROVED: every question answered
  APPROVED --> PREVIEW: changes requested
  APPROVED --> IMPLEMENTED: local pass, requested git workflow checked
  IMPLEMENTED --> DEPLOYED: build has merge commit
  DEPLOYED --> VERIFIED: deployed pass
  APPROVED --> BLOCKED
  IMPLEMENTED --> BLOCKED
  DEPLOYED --> BLOCKED
```

Do not copy these rules into a loop skill.

## Glossary

Use one term for each concept.

- **Round**: one issue, from DRAFT to a closing label.
- **Run**: one dispatched coding-agent process in one round.
- **Canvas**: the one HTML file that records a round.
- **Reference**: the source of truth for the intended result.
- **Walkthrough**: the numbered list of UI actions that reaches an element.
- **Driver**: the tool that replays the walkthrough.
- **Evidence record**: the JSON file of results for a round.

## Size tiers T0–T2

Select one tier before you start. Record it.

- **T0**: a copy, constant, or style-token change on one surface, with no layout or flow change. Make no canvas. Run the checks and one live look.
- **T1**: the default. Do the full loop.
- **T2**: more than one role, surface, or deployable. Do the full loop. Write one walkthrough for each role.

If not sure, use the higher tier.

## State machine and labels

| State | Entry condition |
|---|---|
| REVIEW | The issue list or the current trace exists. |
| PREVIEW | The preview, numbered questions, and walkthrough exist. |
| APPROVED | Every numbered question has an explicit answer. |
| IMPLEMENTED | Local evidence is `pass` for every issue. Any user-requested branch or PR refs are checked. |
| DEPLOYED | The user asked to deploy. The environment build contains the merge commit. |
| VERIFIED | Deployed evidence is `pass` for every issue. |
| BLOCKED | A gate cannot be met. |

Use only these closing labels:

- `IMPLEMENTED — direct <branch-or-workspace>` when no PR was requested
- `IMPLEMENTED — PR <url> → <parent>` when a PR was requested
- `VERIFIED — <env> <build-sha> <date>`
- `BLOCKED — <reason>`

Record the loop type in the evidence record, not in the label.

## Approval rules

Silence never approves.

1. Show each open decision as a numbered question with concrete options. Mark one option as recommended.
2. Add a custom-answer input and Submit action to every option group. A submitted custom answer satisfies that question and clears any selected pill.
3. Do not ask about the deployment target, environment, or release timing.
4. Keep the approve action disabled until each question has an answer.
5. Before asking the user to answer or repeat any question, actively check the current preview decision record or decision API for saved choices and approval, and combine those with explicit chat answers. Do not ask again about choices already recorded.
6. Accept a chat reply as approval when every numbered question has an explicit answer, including answers saved in the preview.
7. If any question remains open, list only those open numbers. Ask again and wait.
8. If the user requests changes, put the comment into the preview. Show it again.
9. Do not touch real code before APPROVED.

The steering input carries cross-cutting implementation direction. It does not replace an answer. Use a question's custom-answer input for an answer outside its pills.

## Element-access gate

Use this gate when UI actions are necessary to reach an affected element. UI actions are clicks, route changes, and role or state prerequisites.

Before the approval gate, put two items on the canvas:

1. An access-path diagram from the app entry, through routes and clicks, to the element. Show each prerequisite as a branch. Use HTML/SVG or mermaid source.
2. A numbered walkthrough. Write one action on each line. Name the exact route or control on each line.

Example: `1. / 2. 登入 → /zh-Hant/login 3. /zh-Hant/dashboard 4. 學生訓練需要評估量表（側欄）5. 分頁 電郵發送追蹤 → 追蹤列的「立即發送／修改截止日期」`.

Local and deployed evidence follow the walkthrough step by step.
Do not change the steps between the runs. Reason: the results must be comparable.
If the round cannot reach an element on the recorded path, set it to BLOCKED before implementation.

**Driver.** Use ego-browser for T1 rounds.
Use Playwright for T2 rounds, with one isolated context for each role.
Record the driver, profile, account, and role of each replay.
Before the deployed replay, confirm that the page role matches the walkthrough role.
Reason: a shared ego-browser session can hide bugs.

Build the runnable walkthrough from `scripts/walkthrough.template.mjs`.
Run it with `--driver ego-browser` for T1 rounds.
Run it with `--driver playwright` for T2 or multi-role rounds.
Set `BASE_URL` for each environment.

## Dispatch

1. Use direct Codex execution in the active workspace by default. Do not add an executor question unless the user asks for delegation or Codex is unavailable.
2. Use Orca only when the user explicitly requests Orca, delegation, a handoff, supervision, or worktree-based parallel execution. Follow the applicable Orca skill when selected.
3. Save the selected executor and execution mode in the decision and evidence records. A user choice overrides executor triage.
4. If the selected executor is unavailable, report the blocker and ask. Do not change executors silently.
5. Give each approved implementation attempt a unique run ID. Do not launch duplicate runs on repeated approval.
6. Do not begin implementation before APPROVED.
7. Show the executor, run ID, and execution mode on the canvas.
8. For direct Codex work, continue in the active workspace. For Orca work, confirm the worker or terminal exists before reporting that it started.

Editing a skill does not deploy a runtime change. If the selected execution path cannot run, report the gap.

## Git workflow

1. Follow the user's requested git workflow. Direct edits in the active checkout are the default; do not create a branch, worktree, commit, or PR unless requested or required by repository instructions.
2. When the user requests Orca or worktree isolation, use a new branch and worktree through the applicable Orca workflow.
3. When the user requests a PR, confirm the parent branch, create the PR, and verify its base and head refs.
4. Record whether the run used direct edits or Orca, plus any requested worktree, branch, parent, and PR details, on the canvas.

## Environment pin and build check

Read machine facts in `references/canvas-server.md`, `references/conductor.md`, and `references/whiteboard.md`.
If you cannot read a `references/` file, write the gap on the canvas and ask the user. Do not guess its content.

Before the deployed replay:
1. Read the build identity from a version endpoint, image tag, or commit SHA.
2. Confirm the build contains the merge commit.
3. Record the environment and build SHA in the evidence record.

If you cannot read the build identity, set the round to BLOCKED.

## Evidence record

Keep one evidence record per round, next to the canvas: `<repo>/<issue-slug>.evidence.json`.
Use the schema in `references/evidence.schema.json`.

Each issue has a `local` result and a `deployed` result.

- Write IMPLEMENTED only when every `local.result` is `pass`.
- Write VERIFIED only when every `deployed.result` is `pass`. When a PR was used, each `deployed.buildSha` must also contain `pr.mergeSha`.

Before you write IMPLEMENTED, run `node scripts/check-evidence.mjs --label implemented <record>` from the `ui-loop-core` folder.
Before you write VERIFIED, run `node scripts/check-evidence.mjs --label verified <record>`.
Write the label only on exit 0.

## Close-out

At round end, make two proposals:

1. **Memory note**: one fact that is not obvious, with its reason.
2. **Skill delta**: one proposed skill change.

If no fact qualifies as a memory note, write `Memory note: none` and one reason.
Always show both items.
Save neither without user approval.
Do not save logs, diffs, or facts the repository records.

## Edit safety

One agent edits a skill file at a time.

1. Before an edit, record the file SHA-256.
2. Before each write, check the SHA again.
3. If the SHA changed, stop. Report to the owner. Do not merge by guess.
4. Before you report a skill edit as done, run `node scripts/check-skill-text.mjs <file>`. Require exit 0.
