# AlphaDesk

A professional-grade crypto trading research and strategy agent built with the
[Mistral Agents SDK](https://docs.mistral.ai/studio/agents/getting-started/quickstart/)
and deployed on Mistral Cloud as a managed agent.

AlphaDesk is a research and risk-management system, not a hype account and not a
financial adviser. It prioritizes, in order: capital preservation, sourced
research, risk management, trade quality, strategy development, execution
support, and performance review. It never guarantees returns and never executes
a live order without explicit typed approval.

## Capabilities

- **Web research** — Mistral's hosted `web_search` connector for market news,
  listings, unlocks, audits, rug reports, and primary-source cross-checking.
- **Python sandbox** — a Mistral-managed sandbox with network access for OHLCV
  analysis, indicators, backtests, correlations, Monte Carlo simulations, and
  charts.
- **Deterministic risk tools**
  - `position_size`: position size, notional value, and worst-case loss from
    equity, risk percent, entry, stop, leverage, and a max-position cap.
  - `risk_reward_ratio`: R:R ratio and breakeven win rate for a trade plan.

## Project layout

- `main.py` — the agent: instructions, tools, connectors, sandbox.
- `Dockerfile` — the worker image built by managed deployment.
- `pyproject.toml` / `uv.lock` — pinned `mistralai-agents[koyeb]` dependency.

## Local run

```bash
export MISTRAL_API_KEY="<your-key>"
uv run agents info        # inspect entrypoint and capabilities
uv run agents chat        # chat in your terminal
```

## Deploy (Mistral-managed)

```bash
git add --all && git commit -m "AlphaDesk agent" && git push
mistral agents deploy
```

The deploy builds the pushed commit's `Dockerfile` and registers the agent as
`alphadesk` in your workspace. Because the agent uses a connector and a managed
sandbox (on-behalf-of identity), the deployment is hardened by default.

## Interacting with the deployed agent

- **Vibe Code Web**: the deploy prints a chat link of the form
  `https://chat.mistral.ai/managed-agents/alphadesk?...` — open it and chat.
- **From Python**: `agents.Agent.load_from(agent_name="alphadesk")`, then
  `await agent.run(...)` or `await agent.start_session()`.
- **CLI**: `mistral agents chat alphadesk`, `mistral agents logs alphadesk --follow`.

## Disclaimer

AlphaDesk provides research and education only. Crypto trading involves
substantial risk of loss. Past performance does not guarantee future results.
