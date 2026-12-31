# Release Notes

**English** | [简体中文](版本记录)

Full notes and source archives for every release are on
[GitHub Releases](https://github.com/Thunderunruly/session-kanban/releases); published
versions are listed on the
[npm package](https://www.npmjs.com/package/dsh-session-kanban).

| Version | Highlights |
| --- | --- |
| [v1.3.0](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.3.0) | DSH 0.4 support: `engines.dsh` widened to `^0.2.1-rc.3 \|\| ^0.3.0-rc.1 \|\| ^0.4.0-rc.1` (also recording the DSH 0.3 compatibility declaration published as npm 1.2.1), verified on DSH `0.4.0-rc.1` and `0.4.0-rc.2`; DSH 0.4's `WorkspaceView` still exposes `path` (the default environment's main directory) and `sessionIds`, so workspace names, filtering and child-session inheritance are unchanged |
| [v1.2.0](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.2.0) | Continue a failed session from the board: when the host reports the latest request step failed and is still resumable, the card shows a Continue button under its latest result and sends the empty continuation prompt (requires DSH `0.2.2-rc.2`+; hidden on older hosts, on subagent sessions and while human input is queued); card, stat and overview surfaces now follow the host card theme tokens |
| [v1.1.7](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.7) | Toolbar wrapping fix: the search field is now the flexible item (236px, shrinking to a 180px floor), so a page scrollbar appearing on a busier tab — or a bolded active tab label — no longer flips the toolbar between one and two rows at the same window width |
| [v1.1.6](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.6) | Plugin-market metadata completed: the host requirement is declared via `engines.dsh` (`>=0.2.1-rc.3 <0.3.0-0`), so the market no longer reports it as undeclared; a new `screenshots.json` gives market cards their preview strip |
| [v1.1.5](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.5) | Forked sessions are treated as independent top-level sessions (no parent relation, no child-session count and no "parent session not visible"); archived parents of real child sessions keep their title with an "archived" marker |
| [v1.1.4](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.4) | Hover explanation for disabled actions (subagent rename); workspace filter inherits child sessions through the parent chain |
| [v1.1.3](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.3) | Session relationship cards (relation kind, parent link, child count, family accent); board reopens after archiving the main-view session |
| [v1.1.2](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.2) | Workspace filter; host default `md` header buttons; disabled rename for subagent sessions; clipped last cards fixed; stray heatmap scrollbar hidden |
| [v1.1.1](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.1) | Tabs classify every session (Running / With-todos / Completed cover all); detail budget raised from 80 to 200 |
| [v1.1.0](https://github.com/Thunderunruly/session-kanban/releases/tag/v1.1.0) | Multi-country workday calendars (CN/JP/KR/RU); calendar auto-update interval; compact calendar row; adaptive dropdowns; native hover actions and header buttons; archived sessions hidden from tabs and counts |
| [v1.0.0](https://www.npmjs.com/package/dsh-session-kanban/v/1.0.0) | First stable release: sidebar board, overview stats and heatmap, cards and quick actions, tabs and search |

## Install a specific version

```sh
dsh plugin --profile web add dsh-session-kanban@1.1.4
```

## Upgrade

```sh
dsh plugin --profile web add dsh-session-kanban@latest
```

Reload the DSH window after upgrading.
