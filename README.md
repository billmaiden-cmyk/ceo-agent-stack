# CEO Agent Stack

Agent code and infrastructure for Bill Maiden's GM/CEO Agent Stack.

## Structure (planned)

- `agents/` — LangGraph agent definitions (Phase 3)
- `infrastructure/` — Azure deployment, scheduled triggers
- `integrations/` — API connectors (Slack, Gmail, WhatsApp Business)

## Phase 1

Agent prompts live in `knowledge-base/.claude/commands/` as Claude Code slash commands.
This repo will own them when Phase 3 LangGraph build begins.

## Repos

- `billmaiden-cmyk/knowledge-base` — Wiki data, agent commands (Phase 1)
- `billmaiden-cmyk/ceo-agent-stack` — Agent code, infrastructure (Phase 3+)
