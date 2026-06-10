# Evey Plugin Bundle — Recommended Subset

Source: https://github.com/42-evey/hermes-plugins (23 plugins, MIT license)
Install: `cp -r /tmp/hermes-plugins/evey-* ~/.hermes/plugins/ && cp /tmp/hermes-plugins/evey_utils.py ~/.hermes/plugins/`

## Recommended Enable Set (selective, not all 23)

These 4 were specifically selected as high-value for the user's workflow (token cost tracking, memory consolidation, experiential learning, delegation caching):

| Plugin | Category | Primary Value |
|--------|----------|---------------|
| `evey-cost-guard` | Observability | Tracks daily/per-task token costs, warns at 80%, alerts at 100% |
| `evey-memory-consolidate` | Memory | Nightly extraction of facts into MEMORY.md + Qdrant vectors |
| `evey-learner` | Learning | Experiential learning — applies lessons from interactions automatically |
| `evey-cache` | Performance | Caches delegation results, avoids re-asking same questions to models |

## Skip (already covered or not applicable)

- `evey-bridge` — Claude Code bidirectional bridge (needs Claude Code CLI)
- `evey-mqtt` — MQTT real-time stream (needs MQTT broker)
- `evey-telegram-ux` — Telegram UX improvements (user uses WhatsApp/Feishu)
- `evey-council` — 3-model debate (expensive, token-heavy)
- `evey-delegate-model` — Smart model routing (user already has GLM5/MiniMax routing)
- `evey-identity` — Self-updating SOUL.md (user's SOUL.md already maintained)

## Full 23 Plugins (for reference)

Autonomy: `evey-autonomy`, `evey-council`, `evey-delegate-model`
Observability: `evey-telemetry`, `evey-status`, `evey-mqtt`, `evey-cost-guard`
Safety: `evey-reflect`, `evey-validate`, `evey-email-guard`, `evey-sandbox`, `evey-session-guard`
Memory/Learning: `evey-learner`, `evey-memory-adaptive`, `evey-memory-consolidate`, `evey-cache`, `evey-identity`
Communication: `evey-bridge`, `evey-goals`, `evey-telegram-ux`, `evey-research`, `evey-digest`, `evey-delegation-score`
Extras: `evey-github`, `evey-habits`, `evey-moltbook`, `evey-news`, `evey-proactive`, `evey-rag`, `evey-scheduler`, `evey-verification`, `evey-wallet`, `evey-watchdog`, `evey-commands`

*(Full list as of 2026-06-05, may drift — check upstream repo for current state.)*