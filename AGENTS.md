# Excursion

## Agent roles

Set by David on 2026-12-02.

- Claude Code is the judge, thinker and planner: specs, plans, reviews, and decisions.
- Codex, through T3 on David's OpenAI plan, is the laborer that does the implementation work.
- T3 keeps at most one open thread per agent: Cursor, Hermes, Claude Code, and Codex. Settle finished threads.
- Branch prefixes stay `claude/`, `codex/`, `grok/`, `cursor/`, and `hermes/`. Grok is the final reviewer. David decides every merge. Every finished PR gets a live preview link.
