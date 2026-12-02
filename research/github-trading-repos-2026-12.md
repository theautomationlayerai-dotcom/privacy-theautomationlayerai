# GitHub Trading Repos: Landscape Review

_Research date: 2 December 2026. Star counts and last-push dates come from GitHub search; READMEs were read for the AI-trading repos. Stars measure popularity, not quality or profitability._

## How it was searched
GitHub search by stars across: `topic:algorithmic-trading`, `topic:trading-bot`, `topic:quantitative-finance`, "ai hedge fund", "llm trading agent", "claude trading", "tradingview mcp", and Python backtesting libraries. That's ~120 results, cut to the repos below.

---

## 1. AI / LLM trading agents (the ones creators make videos about)

| Stars | Repo | Pushed | Licence | What it is | Trades? |
|---|---|---|---|---|---|
| 124K | TauricResearch/TradingAgents | 2026-12-01 | Apache-2.0 | Multi-agent research system (analysts, debate, specialists). Now a CLI that needs a Tauric key or your own model key | **No.** Research and answers only |
| 65K | virattt/ai-hedge-fund | 2026-11-09 | MIT | "Investor" agents (Buffett-style etc.) vote on stocks; backtester and paper funds with a hash-chained ledger and kill switch | **No real trades.** Educational; paper and backtest only |
| 39K | HKUDS/Vibe-Trading | 2026-12-02 | MIT | Natural-language → research reports, backtests, paper portfolios; optional live broker under limits you set, with a kill switch | Paper by default; live trading is "experimental, not verified against a real broker" |
| 14K | OpenByteInc/QuantDinger | 2026-11-30 | Apache-2.0 | Self-hosted "agentic trading OS": AI research, Python strategies, factor discovery | Research → execution |
| 6.8K | The-Swarm-Corporation/AutoHedge | 2026-05-11 | MIT | "Build your autonomous hedge fund in minutes" with agent swarms | Marketing-heavy; treat claims with care |
| 2.8K | wquguru/nof0 | 2025-12-07 | — | Open reproduction of the "Alpha Arena" LLM trading competition | Arena/comparison |
| 1.0K | LLMQuant/awesome-trading-agents | 2026-11-28 | CC0 | Curated list of LLM trading agents, MCP servers and skills | List |
| 517 | jackson-cmd/risk-aware-trading-agents | 2026-12-01 | MIT | US-stock LLM agents with news backtesting that **can't see the future** | Research |
| 143 | qrak/LLM_trader | 2026-11-30 | MIT | LLM agent on BTC 4h candles that shows its prompt, memory and every loss; public ledger | Paper. Most honest README found (see below) |

**Standout honesty, qrak/LLM_trader:** publishes a frozen, reproducible 67-day result: **+0.71% while BTC fell 25.7%, on 23 trades, fees not deducted**, and says plainly this is "not evidence of an edge." That's the standard every other repo should meet.

## 2. Claude-specific skills and MCP servers (the "viral repo" videos)

| Stars | Repo | Pushed | What it is | Notes |
|---|---|---|---|---|
| 10.5K | Jakeschincariol/day-trader-skill | 2026-10-20 | 11 Claude skills: chart scanner, news monitor, entry/exit timer, risk check, broker (Alpaca MCP), "Time Machine" Monte Carlo replay, Pelosi tracker | Free data (Yahoo, SEC EDGAR, House Clerk), paper by default, every order needs a typed "yes". **Created 20 Oct 2026, 1 commit**: 10K stars came from viral videos, not long use |
| 9.4K | tradermonty/claude-trading-skills | 2026-12-01 | Large skill catalogue: backtest expert, edge-research pipeline, screeners, MT5 tester, Stockbee studies | Status labels (production/beta/research_only), clear disclaimer. Most mature skill pack |
| 7.4K | tradesdontlie/tradingview-mcp | 2026-10-21 | Connects Claude Code to **your local TradingView Desktop** via Chrome DevTools: reads charts, writes Pine Script | **Does not trade.** Undocumented interfaces may break; licence terms forbid automated trading on its data. This is the repo behind Lewis Jackson's 1M-view video |
| 3.1K | alsk1992/CloddsBot | 2026-11-13 | Autonomous agent across Polymarket, Kalshi, Binance, Hyperliquid | Autonomous + many venues = high risk |
| 2.3K | Jakeschincariol/trader-skill | 2026-10-14 | 11 skills to copy investors, watch news/Congress, size trades | Same author as day-trader-skill |
| 830 | krakenfx/kraken-cli | 2026-10-29 | **Official** Kraken CLI with built-in MCP for agents | Exchange-official |
| 764 | caiovicentino/polymarket-mcp-server | 2026-11-25 | MCP server, 45 tools for prediction markets | |
| 667 | ryanfrigo/kalshi-ai-trading-bot | 2026-11-09 | "Honest edge layer" for Kalshi: CLI, MCP, Claude skill | |
| 641 | galleonlabs/hypergrok-trading-desk | 2026-12-01 | Hyperliquid desk for agents: 7 roles, 17 skills; research first, execution gated | |
| 628 | jackson-video-resources/claude-tradingview-mcp-trading | 2026-05-15 | Claude + TradingView **executing trades via BitGet** | Fork-style video companion repo; live execution on a crypto exchange |
| 612 | agiprolabs/claude-trading-skills | 2026-09-03 | 68 trading/DeFi/quant skills for Claude Code, Cursor, Codex | |
| 204 | okx/agent-skills | 2026-11-25 | **Official** OKX agent skills | Exchange-official |
| 104 | DaviddTech/ai-trading-agent | 2026-09-11 | DaviddTech's agent skills directory (TradingKit) | Creator's own funnel repo |

## 3. Established trading engines and bots (non-AI core)

| Stars | Repo | Pushed | Licence | Use |
|---|---|---|---|---|
| 57K | freqtrade/freqtrade | 2026-11-30 | GPL-3.0 | The leading open-source crypto bot: backtest, optimise, paper, live |
| 45K | ccxt/ccxt | 2026-12-01 | MIT | Unified API for 100+ crypto exchanges |
| 32K | nautechsystems/nautilus_trader | 2026-12-02 | LGPL-3.0 | Production-grade Rust engine; same code for backtest and live |
| 23K | QuantConnect/Lean | 2026-12-02 | Apache-2.0 | QuantConnect's engine (Python/C#), multi-asset |
| 21K | hummingbot/hummingbot | 2026-12-02 | Apache-2.0 | Market-making / HFT crypto bots |
| 11K | StockSharp/StockSharp | 2026-11-29 | — | C# multi-market platform |
| 8.9K | jesse-ai/jesse | 2026-11-30 | MIT | Python crypto bot with clean backtester |
| 7.0K | Drakkar-Software/OctoBot | 2026-12-01 | GPL-3.0 | Crypto bot: AI, grid, DCA, TradingView strategies |
| 5.8K | Superalgos/Superalgos | 2026-12-01 | Apache-2.0 | Visual crypto bot platform |
| 2.3K | Lumiwealth/lumibot | 2026-12-02 | GPL-3.0 | Python framework; backtest/paper/live on 12 brokers, now with AI agents |
| 20K | quantopian/zipline | **2024-02** | Apache-2.0 | Classic backtester, **unmaintained** |
| 10K | askmike/gekko | **2020-02** | MIT | **Dead.** Don't use |

## 4. Backtesting and research libraries

| Stars | Repo | Pushed | Licence | Use |
|---|---|---|---|---|
| 51K | microsoft/qlib | 2026-11-04 | MIT | AI-oriented quant research platform (factor models, ML) |
| 24K | mementum/backtrader | 2024-08 | GPL-3.0 | Popular but no longer actively developed |
| 10K | polakowo/vectorbt | 2026-11-28 | — | Very fast vectorised backtests; test thousands of ideas |
| 9.3K | kernc/backtesting.py | 2026-08-05 | AGPL-3.0 | Simple, readable backtester |
| 6.9K | ricequant/rqalpha | 2026-10-28 | — | Backtest and trading framework (China-focused) |
| 5.4K | atilaahmettaner/tradingmcp | 2026-12-01 | MIT | MCP server: quotes, options, **walk-forward backtests** for AI assistants |
| 3.0K | pmorissette/bt | 2026-12-01 | MIT | Portfolio-level backtesting |
| 12K | TA-Lib/ta-lib-python | 2026-11-28 | BSD-2 | Standard technical-indicator library |

## 5. Data, ML and learning resources

| Stars | Repo | Use |
|---|---|---|
| 76K | openbq-org/OpenBB | Open data platform for analysts, quants and AI agents |
| 76K | ZhuLinsen/daily_stock_analysis | LLM-driven multi-market stock analysis with scheduled reports |
| 34K | Fincept-Corporation/FinceptTerminal | Open "Bloomberg-style" terminal (AGPL) |
| 26K | ranaroussi/yfinance | Free Yahoo Finance data (unofficial; can break) |
| 22K | stefan-jansen/machine-learning-for-trading | Book code, 3rd edition: data → live execution. Best learning resource |
| 22K | AI4Finance-Foundation/FinGPT | Open financial LLMs |
| 17K | AI4Finance-Foundation/FinRL | Reinforcement learning for trading |
| 1.6K | alpacahq/alpaca-py | Official Alpaca SDK (paper accounts) |
| 31K | wilsonfreitas/awesome-quant | Curated quant resources |
| 16K | paperswithbacktest/awesome-systematic-trading | Curated systematic-trading list |

---

## Key findings

- **The biggest "AI trading" repos don't trade.** TradingAgents (124K) and ai-hedge-fund (65K) are research/education tools; ai-hedge-fund says outright "the system does not actually make any trades". Videos that show them "trading" add execution themselves.
- **Safety is now the norm in good repos:** paper by default, human approval per order, kill switches, hash-chained ledgers. Avoid repos that go autonomous + live + leveraged by default.
- **Viral ≠ mature.** day-trader-skill hit 10.5K stars in ~6 weeks on a single commit. Popular because of YouTube, not proven use. Read the code before connecting a broker.
- **Almost no repo publishes audited results.** The exception, qrak/LLM_trader, shows the honest picture: a small simulated gain in a falling market, explicitly "not evidence of an edge".
- **Exchanges now ship official agent tooling** (Kraken CLI MCP, OKX agent skills): safer than third-party wrappers for crypto execution.
- **Licences matter for content/products:** freqtrade, backtrader, OctoBot are GPL; backtesting.py and FinceptTerminal are AGPL. Building a paid product on them has obligations. MIT/Apache (qlib, Lean, nautilus is LGPL, vectorbt has its own licence) are easier.
- **Avoid dead repos** often recommended in old tutorials: gekko (2020), zipline (2024), backtrader (2024).

## Recommended stack for an honest Automation Layer build
- **Data:** yfinance (free) or OpenBB
- **Backtest:** vectorbt (many ideas fast) or backtesting.py (readable) with walk-forward + sealed holdout
- **Agent layer:** Claude Code skills; borrow structure from tradermonty/claude-trading-skills
- **Broker:** Alpaca paper via alpaca-py, kill switch in code
- **Record:** a public, frozen, reproducible ledger in the style of qrak/LLM_trader
