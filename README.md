# Trading Journal Skill for Claude Code

[中文说明](#中文说明)

An AI-powered trading journal skill for Claude Code. Guides you through end-of-day review via interactive chat: auto-fetches market data, parses broker screenshots, logs trade decisions, and audits trading psychology.

## Features

- **Out of the box**: first-run wizard handles all setup — no manual file editing
- **Multi-market**: A-share (Shanghai/Shenzhen), US stocks, HK stocks, cryptocurrency
- **Auto market data**:
  - A-share → East Money API (Shanghai, Shenzhen, ChiNext indices)
  - US stocks → Yahoo Finance (S&P 500, NASDAQ, Dow, VIX)
  - HK stocks → Yahoo Finance (Hang Seng, H-shares, HSTECH)
  - Crypto → CoinGecko (BTC, ETH, SOL)
- **Screenshot parsing**: send your broker app screenshot, Claude extracts holdings and trade records
- **CSV portfolio tracking**: daily snapshot appended to CSV (main + HK separate), ready for pandas analysis
- **Behavioral finance audit**: randomized questions across emotion awareness, discipline audit, cognitive bias check, and big-picture review
- **Friday weekly review**: automatically triggered on Fridays
- **Holiday awareness**: detects non-trading days per market

## Requirements

- [Claude Code](https://claude.ai/code) (CLI or desktop app)
- [Obsidian](https://obsidian.md/) (optional but recommended)

## Installation

```bash
mkdir -p ~/.claude/skills/trading-journal
cp SKILL.md ~/.claude/skills/trading-journal/SKILL.md
```

That's it. First time you say "写交易日志" or "trading journal", the skill will guide you through a one-time setup (~30 seconds).

## Usage

In Claude Code, say:

```
写交易日志
```

**First run**: Claude asks for your Obsidian journal folder path and your primary market, writes a config file, done.

**Every subsequent session**, Claude guides you through:

1. Market data (auto-fetched + you fill in supplemental data)
2. Portfolio snapshot (send screenshot or say "没变")
3. Today's trades (what and why)
4. Trades you considered but didn't make
5. Three behavioral reflection questions
6. One-line takeaway

Journal file and CSV are written automatically at the end.

## File Structure

```
~/.claude/skills/trading-journal/
└── config.json          # stores journal path + market preference

{your journal path}/
├── _交易日记.md         # index of all entries
├── YYYY-MM-DD.md        # daily journal
├── 持仓记录.csv         # portfolio history (main)
└── 持仓记录_港股.csv    # HK portfolio history (HKD)
```

## CSV Format

```
日期,代码,名称,市场,方向,数量,均成本,货币,当日收盘,市值,持仓盈亏,盈亏%,当日盈亏
2026-01-08,600001,示例股票A,A沪,多,400,15.23,CNY,16.45,6580.00,488.00,8.02,320.00
2026-01-08,AAPL,Apple,NASDAQ,多,10,150.00,USD,178.50,1785.00,285.00,19.00,52.50
2026-01-08,BTC,Bitcoin,Crypto,多,0.5,40000.00,USD,65000.00,32500.00,12500.00,31.25,1200.00
```

**Negative cost**: normal after repeated profitable partial sells. `盈亏%` uses absolute value of cost.

## License

MIT

---

# 中文说明

AI 驱动的交易日志 Skill，用于 Claude Code。每天收盘后通过对话引导完成当日复盘：自动抓取行情数据、解析持仓截图、记录操作决策、审计交易心态。

## 功能

- **开箱即用**：首次运行自动引导配置，无需手动修改任何文件
- **多市场支持**：A股（沪深）、美股、港股、加密货币
- **自动抓取行情**：
  - A股 → 东方财富 API（上证/深证/创业板指数）
  - 美股 → Yahoo Finance（S&P500、NASDAQ、道指、VIX）
  - 港股 → Yahoo Finance（恒生、国企、恒生科技）
  - 加密货币 → CoinGecko（BTC、ETH、SOL）
- **截图解析**：发送券商 App 截图，Claude 自动提取持仓和成交数据
- **持仓 CSV 追踪**：每日快照写入 CSV，可用 pandas 做自定义分析
- **交易心理审计**：情绪觉察、纪律审计、认知偏差检查、全局视角，四类随机提问
- **周五周复盘**：周五自动触发
- **假期感知**：按市场识别非交易日

## 安装

```bash
mkdir -p ~/.claude/skills/trading-journal
cp SKILL.md ~/.claude/skills/trading-journal/SKILL.md
```

首次说"写交易日志"时，Skill 会自动询问路径和市场，完成初始化。

## 使用

在 Claude Code 中说：

```
写交易日志
```

Claude 依次引导你完成：市场行情确认 → 持仓快照 → 今日操作 → 考虑过没做的 → 心态反思 → Takeaway。

对话结束后，Markdown 日志和持仓 CSV 自动写入 Obsidian Vault。

## License

MIT
