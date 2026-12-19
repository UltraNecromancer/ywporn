> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

<a href="https://yyexe.pages.dev/">
  <img src="docs/assets/banner.svg" alt="yyexe — AI stock screener" width="520">
</a>

<a href="https://yyexe.pages.dev/">⬆️ Open the analysis test system</a>



# yyexe

**AI stock screener for US equities** — factor strategies defined in YAML, a 2,500+ ticker snapshot, sector-diversified picks, and structured JSON output. Runs as a CLI, an MCP server, or an agent skill.

[![GitHub stars](https://img.shields.io/github/stars/yyexee/ai-stock-screener?style=social)](https://github.com/yyexee/ai-stock-screener/stargazers)
[![PyPI](https://img.shields.io/pypi/v/yyexe?color=2563eb)](https://pypi.org/project/yyexe/)
[![MCP](https://img.shields.io/badge/MCP-STDIO%20Ready-8b5cf6)](docs/mcp.md)
[![Agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Codex%20%7C%20Gemini-111827)](docs/agent-adapters.md)
[![Deps](https://img.shields.io/badge/core%20deps-4-0f766e)](pyproject.toml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3b82f6)](https://www.python.org/downloads/)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-10b981)](LICENSE)

[**Quick start**](#-30-second-quick-start) · [**Strategies**](#-built-in-strategies) · [**Output**](#-what-the-output-looks-like) · [**Agent adapters**](docs/agent-adapters.md) · [**MCP**](docs/mcp.md)

</div>

> [!TIP]
> **Just 4 dependencies.** Running the US screener takes only `pip install ai-stock-screener` — no data vendor account is required.
> A-share data sources (akshare / baostock / tushare / efinance) are an optional group: `pip install ai-stock-screener[cn]`.

---

## ⚡ 30-second quick start

```bash
pip install ai-stock-screener
yyexe screen us_momentum_quality --no-llm --max-output 10
```

The output is a JSON block that an agent or your own script can consume directly:

```json
{
  "strategy": "us_momentum_quality",
  "market": "us",
  "snapshot_count": 2502,
  "after_filter_count": 1727,
  "picks": [
    { "rank": 1, "code": "DAL", "name": "Delta Air Lines, Inc.",
      "final_score": 78.31, "pe_ratio": 16.74, "industry": "Industrials" }
  ]
}
```

No API key is required. With `--no-llm`, scoring is purely rule-based: deterministic and reproducible.

## 🧩 Built-in strategies

```bash
yyexe strategies
```

Each strategy is a single YAML file, and `market_scope` determines which markets it can run on. To change a strategy, you edit YAML —
no Python is required. The strategies available for the US market live in [`strategies/`](strategies/): start with `us_momentum_quality`;
the rest are being filled in under `market_scope: [us]`.

## 🤖 Agent adapters

Three adapters are included and ready to use after installation:

| Agent | Reads | Trigger |
|---|---|---|
| **Claude Code** | `CLAUDE.md` + `.claude/skills/yyexe/SKILL.md` | say "screen a few US stocks" |
| **Codex** | `AGENTS.md` | same |
| **Gemini CLI** | `GEMINI.md` | same |
| Other agents | `SKILL.md` | generic skill description |

MCP mode:

```bash
yyexe mcp        # STDIO, for any MCP client
```

## 📐 What the output looks like

`screen` always returns these fields: `strategy` / `market` / `snapshot_count` /
`after_filter_count` / `picks[]`. Each entry in `picks[]` has `rank`, `code`, `name`,
`final_score`, `price`, `change_pct`, `pe_ratio`, `pb_ratio`, `industry`.

Any field the data source does not return is `null` — values are never fabricated.

## 📄 License and attribution

Apache-2.0. This project is a derivative of [AlphaSift](https://github.com/ZhuLinsen/alphasift);
see [`NOTICE`](NOTICE) for the changes.

> The output is a screening result, not investment advice.

<!-- Last updated: 2026-12-18 -->


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
