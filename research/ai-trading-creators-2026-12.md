# AI Trading on YouTube: Top Creators & Video Analysis

_Research date: 2 December 2026. Sources: public YouTube channel and video pages, video descriptions, chapter lists and (where available) transcripts. View counts are as shown on the pages when fetched and drift daily._

## Method and limits

- **Creators chosen** by reach in the "trading with AI" niche (subscribers + views on AI-trading videos), across YouTube search results and recommendations.
- **"Top 20" lists**: YouTube's "Popular" sort isn't reachable by URL, so each list is the channel's most-viewed videos from what was visible: the latest ~30 uploads plus the channel's "Popular videos" section. For older channels some all-time hits may be missing. Creator Magic's video page didn't load, so its list is partial.
- **"Top 3" analysis**: the three most-viewed videos per creator that are specifically about trading with AI. I did not watch the videos; analysis is from descriptions, chapters and transcripts.

## Creators covered

| # | Creator | Subs | Focus |
|---|---|---|---|
| 1 | Trading with DaviddTech | 1.45M | AI bots, backtesting, TradingView |
| 2 | Michael Automates | 287K | AI → TradingView strategies, crypto automation |
| 3 | Miles Deutscher Finance (+ AI Edge) | 250K | AI trading bots, GitHub repos, crypto |
| 4 | Lewis Jackson Investing | 246K | Claude/TradingView builds, quant strategies |
| 5 | Creator Magic | 227K | AI coding; trading-bot experiments |
| 6 | Samin Yasar | 134K | General Claude tutorials; some trading |
| 7 | AI Pathways (Brendan) | 89K | Claude strategy testing, bot courses |

Honourable mentions (single big AI-trading hits, not trading-focused or too small for a top 20): Mind Math Money ("MASTER AI Trading in 70 Minutes", 1.1M), Humbled Trader ("AI Trading System With Claude + TradingView", 874K), Nate Herk ("I Turned Claude Into a 24/7 Trader", 638K), Ray Fu ("Complete Guide to building an AI Trading Bot with Claude", 568K), Zerodha Varsity ("Build a Trading Algo with AI", 792K), Jacob Amaral (small but rigorous walk-forward testing).

---

## 1. Trading with DaviddTech (1.45M subs)

**Top 20 (most-viewed recent uploads)**

| # | Title | Views |
|---|---|---|
| 1 | I Gave the Grok Bot AI Trading Bot $10,000 for 22 Hours… | 287K |
| 2 | I Built an INSANELY Profitable AI Trading Bot (Full Guide) | 131K |
| 3 | I Built an INSANE AI Trading Bot With Grok Bot + TradingView | 128K |
| 4 | I Built a FREE AI Trading Bot With Claude + TradingView | 122K |
| 5 | I Did It! I Found The BEST AI Trading Bot Ever | 119K |
| 6 | I Made My INSANELY Profitable AI Trading Bot Even Better | 118K |
| 7 | I Built an INSANELY Profitable Claude AI Trading Bot | 117K |
| 8 | I Built an INSANE AI Trading Bot With GPT-6 + TradingView | 104K |
| 9 | I Built an INSANE AI Trading Bot to Trade My $1,000 | 88K |
| 10 | I Gave My AI Trading Bot $100 for 22 Hours… | 76K |
| 11 | I Built a FREE AI Trading Bot With DeepSeek + TradingView | 69K |
| 12 | I Told Claude to Make Me As Much Money as Possible Trading | 68K |
| 13 | I Built an INSANELY Profitable AI Trading Bot for FREE | 62K |
| 14 | This Trading Bot is Better Than Fable | 45K |
| 15 | Best AI Trading Bots of 2027? (INSANE Profit) | 38K |
| 16 | I Found 7 FREE GitHub Repos to Build Better AI Trading Bots | 38K |
| 17 | This Claude Fable 5-Minute Scalping Bot is SO GOOD… | 36K |
| 18 | I Gave Claude Fable 5.1 Full Access to TradingView… | 34K |
| 19 | I Built an INSANELY Profitable AI Trading Bot for Stocks | 33K |
| 20 | I Let Claude Code Build a FREE 5-Minute Scalping Bot… | 32K |

**Top 3 AI-trading videos**

1. **"I Gave the Grok Bot AI Trading Bot $10,000 for 22 Hours" (287K)**
   - Real account on Bybit, but capped at $100 per position, max 10 trades, mandatory stop loss/take profit.
   - Outcome: 6 trades, 3 wins/3 losses, **$0.84 profit after fees**. The title's "$10,000" is the account size, not the risk.
   - Second half builds a multi-agent "trading desk" (research → developer → optimiser → risk) that backtests ~50 ideas; best backtest 1,703% / 21% drawdown on SUI, which he explicitly says is **not ready for live** and will incubate for 3 months.
2. **"I Built an INSANELY Profitable AI Trading Bot (Full Guide)" (131K)**
   - Claude + TradingKit (backtester/optimiser) + his NNFX-style template (trend filter + 2 confirmation indicators).
   - Shows one strategy at 2,200% profit, 26% drawdown, 52% win rate that held up in live/forward data.
   - Most useful line: he backtested ~2,000 strategies and trades **7**; "99% of backtests fail in real markets."
3. **"I Built an INSANE AI Trading Bot With Grok Bot + TradingView" (128K)**
   - 10-week build of a Grok Bot agent team (Alpha Scout, quant, tuner, pair hunter, incubator, risk officer) with human approval before live.
   - Validation checklist: check repainting/overfitting/look-ahead bias, test on other assets, freeze and forward-test.

**Take:** Clickbait titles ("INSANE", "INSANELY Profitable") over genuinely cautious content. Big % numbers are backtests; real-money results are tiny. Funnels to his Skool community, Instagram "DM AI TRADING", and TradingKit / Strategy Factory tools.

---

## 2. Michael Automates (287K subs)

**Top 20 (most-viewed recent uploads)**

| # | Title | Views |
|---|---|---|
| 1 | How to Automate TradingView Indicators (IT WORKS) (No Coding) | 247K |
| 2 | All Steps to Creating a GREAT Trading Strategy with AI (ChatGPT o3) | 208K |
| 3 | NEW GEMINI 3 AI Good For TradingView Strategies? | 181K |
| 4 | NEW GPT-5 AI Good For TradingView Strategies? | 178K |
| 5 | Claude AI can NOW Automatically Build and Improve Your TradingView Strategies | 174K |
| 6 | NEW OpenClaw AI Good For Trading Strategies? | 154K |
| 7 | NEW Claude Opus 4.6 AI Good For TradingView Strategies? | 131K |
| 8 | Best AI for Trading (I Tested Them All) | 127K |
| 9 | Finally FULL Portfolio Trade Automation with AI - Claude MCP Routines | 123K |
| 10 | NEW ChatGPT Atlas CREATES Trading Strategy by ITSELF (Agent Mode) | 100K |
| 11 | FINALLY Claude Replaces TradingView for My Trading Strategies | 77K |
| 12 | How to Reverse Engineer a Closed Source TradingView Indicator with AI | 73K |
| 13 | NEW TradingView Remix AI Good for Trading Strategies? | 66K |
| 14 | Claude + IBKR: Finally FULL AI Stock Portfolio Automation | 55K |
| 15 | NEW GPT 5.2 AI Good For TradingView Strategies? | 45K |
| 16 | OpenAI Codex The Best for AI Trading Strategies? | 34K |
| 17 | Can Codex (GPT-5.5) Automate your TradingView Trading? | 28K |
| 18 | AI Trading System That WORKS - Proof (Claude MCP) | 22K |
| 19 | AI Combines TradingView Indicators into Profitable Strategies | 21K |
| 20 | NEW Gaussian Channel Strategy to Long & Short Crypto Automatically | 20K |

**Top 3 AI-trading videos** (#1 overall is a no-code automation video, not AI-specific)

1. **"All Steps to Creating a GREAT Trading Strategy with AI (ChatGPT o3)" (208K)**
   - Step-by-step: use ChatGPT to write and refine Pine Script strategies in TradingView. Evergreen "how-to", his strongest format.
2. **"NEW GEMINI 3 AI Good For TradingView Strategies?" (181K)**
   - Same test each new model gets: convert an indicator to a strategy, improve an existing strategy, create one from scratch.
   - Gemini's improved strategy: 2,497% profit / 46% drawdown; his own strategy beats it (5,939% / 36%). All backtests on crypto.
3. **"NEW GPT-5 AI Good For TradingView Strategies?" (178K)**
   - Same format. Notes GPT-5 flagged **look-ahead bias** in the strategy. AI lowered drawdown but also profit.
   - Ends by pitching his AutoTrading Masterclass for portfolios of $25K+.

**Take:** A repeatable formula: every new model launch = "Is NEW [model] good for TradingView strategies? (watch ASAP)". Rides launch-day search traffic. Results are backtests with very high % numbers; sells a masterclass (autotrading.vip) and uses Signum/TradingView affiliates.

---

## 3. Miles Deutscher Finance (250K subs, with AI Edge 159K)

**Top 20 (most-viewed recent uploads)**

| # | Title | Views |
|---|---|---|
| 1 | how to actually build an ai trading bot (full guide) | 445K |
| 2 | I Re-Created A Quant Trading Strategy With Claude Code (Nobel Prize Method) | 91K |
| 3 | 8 free AI trading repos that make f*ck you money | 72K |
| 4 | 3 free Github repos to print $$$ AI trading | 69K |
| 5 | I Tested The #1 Viral AI Trading Repo (Claude Hedge Fund) | 67K |
| 6 | Jev + Claude Opus 5.5 = The Most Powerful AI Trading Bot Ever | 64K |
| 7 | I Tested The Viral Claude Day Trader Repo (11 Free Skills) | 62K |
| 8 | 7 Free GitHub Repos That Turn Claude Into a $500K Quant Trader | 55K |
| 9 | I Built an INSANE Fable 5.2 Trading Bot That Made $89,117 | 54K |
| 10 | GPT-6 Astra + TradingView = F*cking Insane (Top 7 Prompts) | 48K |
| 11 | I Tested 50 AI Trading Bots With Claude. One DOMINATED. | 46K |
| 12 | I Replaced My Financial Advisor With Claude Opus 5 | 43K |
| 13 | How To Build an AI Trading Bot That Trades While You Sleep | 38K |
| 14 | I Built A Trading Bot With Claude That Made $168,236 | 30K |
| 15 | Claude + GitHub = The Most OVERPOWERED AI Trader I've Ever Seen | 26K |
| 16 | I Did It! I Finally Found The #1 AI Trading Bot (we're early) | 25K |
| 17 | I Tested 432 AI Trading Bots. This Won. | 23K |
| 18 | Claude + Telegram = The Most Insane AI Trading Bot Yet | 23K |
| 19 | 7 Viral Claude Trading Repos I Can't Live Without | 20K |
| 20 | Claude Tested 10,000 Trading Strategies (This Won) | 19K |

**Top 3 AI-trading videos**

1. **"how to actually build an ai trading bot (full guide)" (445K)**, his breakout video, ~5x anything else.
   - Structure: what a bot is → **why most bots fail** → options → 3-step build → "memory is key" → homework.
   - Hook: "I've made over $8,000 a week with trading bots. I've also lost tens of thousands building them wrong." Credibility through admitted losses.
2. **"I Re-Created A Quant Trading Strategy With Claude Code (Nobel Prize Method)" (91K)**
   - GARCH volatility model (Nobel-winning econometrics) built with Claude Code; position sizing vs direction.
   - Free GARCH skill + indicator gated behind his free Skool community.
3. **"8 free AI trading repos that make f*ck you money" (72K)**
   - Listicle of open-source GitHub trading repos. "Free repos" listicles are a repeat winner for him (3 of his top 8).

**Take:** Low-key lowercase titles on his best performer; elsewhere heavy "$89,117 / $168,236 / f*ck you money" money-claims. Funnels to free Skool → paid Miles High Club. Heavy cross-posting with AI Edge and Morin Trades.

---

## 4. Lewis Jackson Investing (246K subs)

**Top 20 (channel's own "most watched" + recent uploads)**

| # | Title | Views |
|---|---|---|
| 1 | How To Connect Claude to Trading View (Insanely Cool) | 1.0M |
| 2 | How To Build A Self-Improving AI Trading Agent (Insanely Cool) | 568K |
| 3 | I Re-Created A Quant Trading Strategy With Claude Code (Insanely Cool) | 481K |
| 4 | I Reverse Engineered 3 Polymarket Bots That Made $4.3M | 261K |
| 5 | Claude Can Now TRADE For You On TradingView (Insane) | 217K |
| 6 | I Gave JEV Control of a Trading Bot | 156K |
| 7 | I Re-Built A Quant Trading Strategy With Fable 5 | 89K |
| 8 | How To Get TradingView Paid Features For FREE (Claude Code Is Insane) | 85K |
| 9 | Bittensor Investing With Claude Code (34 Min Masterclass) | 83K |
| 10 | GPT-6 Astra Is INSANE for Trading (Full Test) | 79K |
| 11 | Claude Routines Now Scan SEC Filings For You | 77K |
| 12 | I Built a 32-Agent Trading Team With Claude (Insane) | 59K |
| 13 | The Complete AI Trading System (Full Course) | 49K |
| 14 | So My AI Agent Does Insider Trading Now... | 48K |
| 15 | How To Connect ChatGPT 5.5 To TradingView | 43K |
| 16 | I Cloned TradingView and Made It FREE | 40K |
| 17 | How To Create A Personal Zero Human Trading Firm | 37K |
| 18 | I Reverse Engineered the Bloomberg Terminal and Made It FREE | 33K |
| 19 | How This Grok Bot Made $100K Trading Without Being Right | 28K |
| 20 | How To Build An AI Airdrop Farm In 10 Minutes | 26K |

**Top 3 AI-trading videos**

1. **"How To Connect Claude to Trading View" (1.0M)**, the single biggest pure AI-trading tutorial found.
   - TradingView MCP (rebuilt from an open-source project) lets Claude Code read chart data at code level, write Pine Script, spot its own errors on screen and fix them. Demo: rebuilding public traders' indicator setups on the BTC weekly chart.
   - No profit claim; it's a capability demo. Discloses he may hold positions.
2. **"How To Build A Self-Improving AI Trading Agent" (568K)**
   - Hermes Agent + Claude Code via one-shot prompt, deployed on Railway, trading Bittensor subnet tokens with **real money**.
   - Four bars for a real agent: accurate data, 24/7 reliability, defined goal with success/failure conditions, feedback loop. Changes one variable at a time (scientific method).
   - Risk: self-editing software on highly volatile tokens.
3. **"I Re-Created A Quant Trading Strategy With Claude Code" (481K)**
   - Markov-chain / hidden-Markov regime model (bull/bear/sideways), walk-forward backtest to avoid future-data leakage; free Claude Code skill + Pine Script overlay.

**Take:** The most "teach the method" of the big channels, with plain-English quant concepts. Titles use "(Insanely Cool)" as a brand tag. Monetises via Part-Time Quant Academy ($29/month Skool), Caleb & Brown affiliate, Wispr Flow affiliate, and live £50K→£500K trade tracking.

---

## 5. Creator Magic (Mike Russell, 227K subs)

**Known top videos (full list unavailable)**

| # | Title | Views |
|---|---|---|
| 1 | I Plugged a $20 ESP32 Into Claude Code: No Manuals | 412K |
| 2 | I Let GPT-6 Astra Edit In DaVinci Resolve MCP (collab) | 400K |
| 3 | I Made an AI Trading Agent in MINUTES (No Code!) | 279K |
| 4 | I Gave 3 AI Trading Bots $1,000 (Jev) | 256K |
| 5 | ESP-Mosaico: New ESP32 Built for AI Coding Agents | 87K |
| 6 | AI Trading Is a Lie: I Lost Real Money Twice | 53–65K |
| 7 | My AI Trading Bots Now Rewrite Their Own Rules | 29K |

**Top 3 AI-trading videos**

1. **"I Made an AI Trading Agent in MINUTES (No Code!)" (279K)**
   - Zapier + TAAPI signals + ChatGPT deciding buy/sell, launched live. Zapier affiliate. Early (Feb 2025) "anyone can do it" format.
2. **"I Gave 3 AI Trading Bots $1,000 (Jev)" (256K)**
   - Three "bee" bots built with Claude Code, $333 each on exchange sub-accounts, decisions by the Jev AI engine, hosted on a Hostinger VPS (affiliate). Open source; **paper trading by default**; live dashboard at beebots.tech.
   - Follow-ups show the outcome: **bots down 21.4% in 18 days** (one bot −48%), handed to Gemini 4 Argon to fix.
3. **"AI Trading Is a Lie: I Lost Real Money Twice" (53–65K)**
   - The honest sequel: real-money losses on two attempts. Lower views than the hype titles, which itself is the lesson.

**Take:** Entertainment-first serial experiment ("one bee will die"). Unusually transparent about losses. Monetised by VPS/Zapier affiliates and his community, not trading products.

---

## 6. Samin Yasar (134K subs)

**Top 20 (popular + recent)**: general Claude/agents channel; only 3 of the top 20 are trading.

| # | Title | Views |
|---|---|---|
| 1 | **Claude Just Changed the Stock Market Forever! (Tutorial)** | 1.8M |
| 2 | HERMES AGENT FULL COURSE 3 HOURS | 455K |
| 3 | DON'T Build n8n workflows, build Agentic Workflows! | 404K |
| 4 | Claude Just Changed Content Creation Forever! | 376K |
| 5 | OPENCLAW FULL COURSE 3 HOURS | 300K |
| 6 | **Claude's New Trading Agent Is Insane! (Tutorial)** | 295K |
| 7 | How to Build AI Agent Teams Better Than 99% of People | 197K |
| 8 | INTERACTIVE CLAUDE FULL COURSE 4 HOURS | 179K |
| 9 | 8 Insane Claude Fable Use Cases! | 108K |
| 10 | How to Reverse Engineer Anything Better Than 99% of People | 99K |
| 11 | How AI Influencers Like Jean Phil Make Crazy Money | 86K |
| 12 | Anthropic Just Dropped Claude MOTION 2.0 | 79K |
| 13 | ChatGPT 6.1 Sol Just Changed How we Work Forever! | 65K |
| 14 | DON'T Use Obsidian, Build a Claude Second Brain! | 63K |
| 15 | **ChatGPT Just Changed the Stock Market Forever! (Tutorial)** | 58K |
| 16 | 3 Practical Claude + Higgsfield Use Cases | 57K |
| 17 | Kimi K3 Just Changed Web Design Forever! | 45K |
| 18 | 8 Practical Hermes Agent Use Cases | 38K |
| 19 | GPT 6 Sol + Genjutsu Just Changed Content Creation Forever! | 38K |
| 20 | Testing my Favorite Use Cases on Grok Bot | 33K |

**Top 3 AI-trading videos**

1. **"Claude Just Changed the Stock Market Forever!" (1.8M)**, the most-viewed AI-trading video found.
   - Beginner levels: Claude Desktop + **Alpaca paper trading** → API keys → first trade by chat → a trailing-stop bot on Tesla → scheduling Claude to run it.
   - No profit claim; paper money. Success is the "anyone can do this" angle, not results.
2. **"Claude's New Trading Agent Is Insane!" (295K)**
   - Copy-trading: QuiverQuant "smart money" data (Congress, insiders) → bot copies trades, then "copy trading from any source".
   - Affiliates: QuiverQuant, Coinvest, Firecrawl.
3. **"ChatGPT Just Changed the Stock Market Forever!" (58K)**
   - Same template with ChatGPT; includes a "proof of results" chapter. ChatGPT version got ~3% of the Claude version's views.

**Take:** Not a trader; an AI-tools educator who applied his "X Just Changed Y Forever" template to trading and hit his biggest video. Funnels to skool.com/claude.

---

## 7. AI Pathways (Brendan, 89K subs)

**Top 20 (channel outliers + recent)**

| # | Title | Views |
|---|---|---|
| 1 | Claude Tested Over 9,000 Trading Strategies (Here's What Works) | 450K |
| 2 | I Built a Profitable AI Agent Day Trader - Here's How (n8n) | 425K |
| 3 | I Tested Letting Claude Trade For A Month and Made $102k | 388K |
| 4 | How To Actually Build a Trading Bot With Claude Code (Fully Automated) | 376K |
| 5 | Claude Will Change Trading Forever (Here's How To Prepare) | 361K |
| 6 | Claude Tested 100,000 Price Action Strategies (Here's What Works) | 289K |
| 7 | Claude Tested Over 25,000 ICT Strategies (Here's What Works) | 254K |
| 8 | How To Actually Use Claude Code for Trading Strategies (Like a Quant) | 230K |
| 9 | Everything I've Learned Trading With Claude In 18 Minutes | 211K |
| 10 | How To Actually Build an AI Trading Bot With Claude (3 Hour Course) | 152K |
| 11 | How To Actually Use GPT-6 Astra For Trading (Everyone's Wrong) | 146K |
| 12 | MIT Researchers Built An AI Hedge Fund (Here's How To Use It) | 106K |
| 13 | How To Turn Claude Into Your Personal Hedge Fund | 83K |
| 14 | How To Backtest Properly With Claude Code (MUST WATCH) | 69K |
| 15 | Build a Self Learning AI Trading Agent with Hermes | 67K |
| 16 | I Built a Profitable AI Agent Crypto Quant - Here's How (n8n) | 65K |
| 17 | Claude Ranks Every Trading Style From Worst to Best | 64K |
| 18 | How To Actually Find A Profitable Strategy With Claude | 57K |
| 19 | Hugging Face's AI Agents Course In 20 Minutes | 54K |
| 20 | How I Connect TradingView Indicators to Profitable AI Agents (n8n) | 43K |

**Top 3 AI-trading videos**

1. **"Claude Tested Over 9,000 Trading Strategies" (450K)**
   - 9,000+ backtests: trend, mean reversion, momentum, breakouts across 30 assets and 15 years.
   - Proper funnel: walk-forward, out-of-sample, six-filter robustness checks. Finding: **mean reversion is the broad, reliable base**; trend works only when it fits.
   - Most-replayed moment is the copy-paste Claude prompt at the end; viewers want the prompt.
2. **"I Built a Profitable AI Agent Day Trader (n8n)" (425K)**
   - n8n + OpenAI: 1-min/15-min/1-hour candles + news sentiment → buy/sell/hold with stop/target, sent via Telegram.
   - "Profitable" isn't demonstrated in the build; it's a signal generator, not an audited track record.
3. **"I Tested Letting Claude Trade For A Month and Made $102k" (388K)**
   - Claude manages his portfolio for a month. The $102k headline is the hook; one month is too short to tell skill from market drift.

**Take:** Ex-investment-banker credibility (UCLA, Raymond James) plus the "Claude tested N,000 strategies" format, which he originated and others now copy (Miles, DaviddTech). Funnels to skool.com/aipathways and 1:1 program.

---

## Overall outcomes

**What wins views**
- **"Anyone can do it" setups beat results.** The two biggest videos (Samin 1.8M, Lewis 1.0M) make no profit claims; they show Claude connected to a broker or TradingView.
- **"AI tested N,000 strategies" is the breakout format of 2026** (AI Pathways 450K/289K/254K; copied by Miles and DaviddTech).
- **"I gave AI $X" experiments** pull big numbers (DaviddTech 287K, Creator Magic 256K), even when the real stake is tiny.
- **New-model launches** (Gemini 3, GPT-5, Opus, Grok Bot, Jev) are a reliable traffic spike; Michael Automates built a channel on it.
- **Claude dominates.** Claude versions outperform ChatGPT versions of the same video (Samin 1.8M vs 58K).

**What the results actually show**
- **Big percentages are almost always backtests**: 2,497%, 1,703%, 2,200%, 5,939%.
- **Real-money results are small or negative**: Grok Bot +$0.84 in 22 hours; Creator Magic's bots −21.4% in 18 days; "AI Trading Is a Lie: I Lost Real Money Twice".
- **The serious creators say the same thing**: DaviddTech trades 7 of ~2,000 backtested strategies ("99% fail in real markets"); AI Pathways uses walk-forward and out-of-sample tests; Lewis uses walk-forward backtests.

**Common stack**
- Claude Code (+ Grok Bot, GPT-6 Astra, Jev, Hermes Agent)
- TradingView via MCP + Pine Script
- Brokers: Alpaca (paper), IBKR, Bybit; data: QuiverQuant, Yahoo
- n8n/Zapier for no-code; VPS (Hostinger, Railway) for 24/7

**How they make money**
- Nearly every creator funnels to a **Skool community** (free tier → paid, e.g. Lewis $29/month) or **1:1 programme**.
- Affiliates: Hostinger, QuiverQuant, Wispr Flow, Zapier, TradingView, exchanges.
- Instagram/keyword DMs for "free prompts".

**Gap for The Automation Layer**
- Nobody runs a **long, honest, real-money test with a buy-and-hold benchmark and costs included** (the Cloud9 Instagram guide comes closest).
- Format idea: "Claude tested N strategies" methodology + a public, frozen strategy tracked monthly against SPY/QQQ, showing losses too.
