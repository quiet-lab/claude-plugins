# Marketplace quiet-lab

Плагины Claude Code.

| Плагин | Что делает | Источник |
|---|---|---|
| `handoff` | передача работы между сессиями: навык `/handoff`, хук `session-handoff.sh` | `plugins/handoff/` |
| `ask-gate` | ворота вопросов: вопрос пользователю в прозе без `AskUserQuestion` возвращается агенту | `plugins/ask-gate/` |
| `rm-work-allow` | снимает запрос разрешения на `rm` и `rmdir` внутри `~/work`: хук `PermissionRequest` | `plugins/rm-work-allow/` |
| `duty` | дежурство по проекту: инспекция, workspace herdr, рутина субагентами | GitHub `quiet-lab/duty` |

## Подключение

```sh
claude plugin marketplace add quiet-lab/claude-plugins
claude plugin install handoff@quiet-lab
claude plugin install ask-gate@quiet-lab
claude plugin install rm-work-allow@quiet-lab
claude plugin install duty@quiet-lab
```
