# route-before-asking-user

**Version:** v0.1.0 · **Last updated:** 2026-12-14

A small skill for anyone who delegates work to an AI agent: **exhaust the connector, shortcut-login and agent routes — and recheck stale state — before you ask the user to act or decide.**

## Use when

- Before you hand a task back to the user as "waiting on you".
- Before you ask the user for a password, a login, or a decision.
- When you are about to present a queue of items for the user to work through.

## The problem

Work gets parked on the user for reasons that were never real blocks. In one real case, a 27-item manual queue mixed together items that were already done, items the standing instructions already decided, and items an agent route could complete — including work a connected connector already covered. In another, a service with a working connector was routed to browser password entry twice in one evening, and the user had to correct the routing both times. Shortcut logins and free registrations were left parked until the agent admitted it was waiting out of habit, then completed them itself. Each parked item costs the user a context switch, and a queue full of stale items teaches the user to ignore the queue entirely — including the few items that genuinely need them.

## The fix

Three habits, in order:

1. **Check the route before you park work.** Search for a connector first and use it when it covers the operation. Use the browser only for the gap the connector does not cover, and name that gap. Click through an available shortcut login or free registration yourself when the task authorizes it and no password, code, payment or identity check blocks the step. Stop only at the exact step only the user can complete.
2. **Recheck every item before it joins the user queue.** On the day you present it, remove items that are already done, already decided, or no longer blocked. Decide what standing instructions already settle, record the decision and its reason, and do what an agent route can do instead of listing it.
3. **Keep work moving around a real block.** Continue every independent part while one step waits. Reroute to another available channel when a route fails. Record the block, the routes tried, and the next retry point before you report a stall — and present what remains as one short batch with the exact action needed for each item.

## Example

A queue of 27 items is about to go to the user. Rechecking first: several items are already done, several are settled by standing instructions, and several — including work on a service with a connected connector — can be completed by the agent on the spot. What reaches the user is a short batch of only the items that need them personally, each with the exact action required. Nothing was parked out of habit, and no item was asked about twice.

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r route-before-asking-user ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (where Codex's own installer puts skills):

```sh
mkdir -p ~/.codex/skills/
cp -r route-before-asking-user ~/.codex/skills/
```

OpenAI's docs also list `~/.agents/skills/` as the user skills folder for Codex; Codex reads the installer folder above too. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `route-before-asking-user` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first.

## Contents

- `route-before-asking-user/SKILL.md` — the skill itself.

## Scope

- For: deciding whether work really needs the user, and cleaning a user-facing queue before presenting it.
- Not for: steps that genuinely need the user — a password, a verification code, a payment confirmation, a contract signature, or a physical device step. Those still go to the user, as one short batch.

## Origin

Distilled from repeated real misses in a multi-agent workflow: a 27-item manual queue that mixed stale, already-decided and agent-doable items; a connector-covered service routed to browser password entry twice in one evening; shortcut logins and an install step parked on the user out of habit and later completed by the agent itself; and an upload parked as blocked that the agent then published after correction. The method — route first, recheck stale state, ask only about what truly needs the person — is the fix written down for those misses. Written down as a skill on 2026-12-13 by the daily skill-review loop; prepared for publication on 2026-12-14.

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
