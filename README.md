# pi-overview

An on-demand AI briefing for your current [Pi](https://pi.dev) session. It explains the goal, recent work, active main-agent activity, and subagent findings in a compact native TUI overlay, then lets you ask follow-up questions.

## Install

```bash
pi install npm:pi-overview
```

Requires Pi 0.84.4 or newer.

## Use

- `/overview` opens a concise session briefing.
- `/overview <question>` opens the briefing and answers that question.
- Inside the panel, use `a` or `?` to ask, `r` to refresh, arrow keys or the mouse wheel to scroll, and `q` or `Esc` to close.

Overview uses your active model and works only in Pi's interactive TUI.

## What It Reads

Overview builds a bounded snapshot from:

- the current session's recent request thread and active turn
- current model, working directory, session identity, and context usage
- live main-agent output while a response is streaming
- up to eight recent Pi subagent transcripts associated with the session

It treats child reports as point-in-time advice and gives newer main-session evidence priority.

## Privacy And Cost

Running Overview makes an additional request to your active model. Recent session content and child transcripts are sent to that model provider, which may incur usage costs. If subagents used a different provider, their transcript content is still included in the Overview request. Do not run it on sessions containing material you do not want sent to the active provider.

Overview starts no server, writes no report, and adds nothing to the agent's conversation context.

## Why Another Session UI?

Overview does not replace Pi's footer or editor. It is a transient explanation layer rather than a permanent metrics dashboard: open it when you need to recover the thread, understand what subagents are doing, or ask where the work stands.

## Development

```bash
npm install
npm run check
npm run pack:check
pi -e ./extensions/overview.ts
```

## License

MIT
