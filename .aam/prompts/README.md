# .aam/prompts/ — the AAM Prompt Pack

This folder holds the prompts a human runs deliberately while following the
[core workflow](../workflows/core-workflow.md). Together they are the
**AAM Prompt Pack**. The folder always shows the current set: a new release can
add a prompt here, and this index then lists it.

Each prompt supports one step of the PRD → PLAN → TASK → IMPLEMENTATION
methodology. You decide when to run it, and you review the result yourself
before you keep it.

## Prompts in this folder

| Prompt file | Use it when | Where it fits in `.aam/` |
|---|---|---|
| [fresh-session-handoff.md](fresh-session-handoff.md) | A long task needs a new AI conversation and you want to keep the verified context | **Session continuity** in [core-workflow.md](../workflows/core-workflow.md#phases-and-resources) |
| [agent-guidance-review-prompts.md](agent-guidance-review-prompts.md) | Your project already has agent guidance (Copilot instructions, custom agents, prompt files) and you want to change it one approved step at a time | **Guidance review** in [core-workflow.md](../workflows/core-workflow.md#phases-and-resources). Applies the TASK and IMPLEMENTATION steps to your agent guidance |

### Fresh session handoff

1. In the current conversation, run the first prompt. The agent writes a short
   handoff note: goal, approved scope, completed work, checks actually
   performed, and the next permitted step.
2. Review and correct the note yourself. Share only what you are allowed to
   share.
3. In the new conversation, paste the note and run the second prompt. The agent
   compares the note with the current sources and reports what is confirmed,
   unknown or conflicting before it changes anything.

A handoff note is not a complete memory transfer or proof that a check passed.

### Agent guidance review prompts

1. **Analyze.** Run prompt 1. The agent reviews your instructions, agents and
   prompt files and proposes small named stages. It changes nothing.
2. **Review the proposal** yourself against the actual files.
3. **Approve one stage** with prompt 2. Name the exact files and the
   boundaries that must stay.
4. **Inspect the diff** yourself.
5. **Verify** in fresh conversations with prompts 3 and 4: one task that needs
   the changed procedure, one that doesn't. Then keep, revise or revert the
   change.

The exact four prompts from the AAM agent guidance demo video are in the
[appendix](agent-guidance-review-prompts.md#appendix-the-exact-prompts-from-the-aam-agent-guidance-demo).

## Limits

- These prompts are plain Markdown. They do not enforce tool permissions or
  guarantee performance gains. Use your environment's permission controls.
- Do not paste secrets or material you are not allowed to share.
- Run verification checks on a harmless task, not a real release.

The templates the prompts refer to are in [templates/](../templates/), and
your own PRDs, PLANs and TASKs go in [agent-workflow/](../../agent-workflow/README.md).
