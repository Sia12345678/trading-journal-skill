---
name: trading-journal
description: 交易日志 skill。每个交易日收盘后使用，通过交互式问答记录操作、市场环境、心态反思，生成结构化 markdown 日志保存到 Obsidian。支持 A股、美股、港股、加密货币。当用户说"写交易日志"、"记录今天的交易"、"交易复盘"、"今天的操盘记录"、"trading journal"、"记一下今天的操作"等类似表达时触发。
---

# 交易日志 Skill

## 目标

通过结构化的交互式问答，帮助用户在每个交易日收盘后记录操作、审计心态、积累纪律。生成 Obsidian 兼容的 markdown 文件，并同步维护持仓 CSV 供数据分析使用。

**开箱即用**：首次运行时自动引导配置，无需手动修改任何文件。支持 A股、美股、港股、加密货币。

## 文件结构

- 配置文件：`~/.claude/skills/trading-journal/config.json`
- 日志文件：`$JOURNAL_PATH/YYYY-MM-DD.md`
- 索引文件：`$JOURNAL_PATH/_交易日记.md`
- 主要持仓记录：`$JOURNAL_PATH/持仓记录.csv`
- 港股持仓记录：`$JOURNAL_PATH/持仓记录_港股.csv`（HKD，仅持有港股时使用）

---

## 交互流程

按以下顺序进行，每步等用户回答后再进入下一步。语气简洁直接，不要过度客套。用户中英混杂照单全收。

---

### Step 0a: 初始化检查（每次运行第一步，静默执行）

运行：
```bash
cat ~/.claude/skills/trading-journal/config.json 2>/dev/null
```

**若配置存在**：读取 `journal_path`（作为 `$JOURNAL_PATH`）和 `market`（作为 `$MARKET`）字段，跳到 Step 0。

**若配置不存在（首次运行）**：

1. 告知用户："首次使用，做一次初始化（几秒钟）"
2. 询问路径："你的 Obsidian 交易日记文件夹路径？"（例：`~/Documents/Obsidian Vault/交易日记`）
3. 询问市场："你主要交易哪个市场？（A股 / 美股 / 港股 / 加密货币 / 其他）"
4. 写入配置（`<PATH>` 和 `<MARKET>` 替换为用户输入，market 值：`a_share` / `us` / `hk` / `crypto` / `other`）：
   ```bash
   mkdir -p ~/.claude/skills/trading-journal
   printf '{"journal_path":"%s","market":"%s","version":"1.1"}\n' "<PATH>" "<MARKET>" \
     > ~/.claude/skills/trading-journal/config.json
   mkdir -p "<PATH>"
   ```
5. 告知用户："✓ 初始化完成。"

---

### Step 0: 确认日期 + 交易日判断

1. 读取当前日期
2. 根据 `$MARKET` 判断是否为交易日：
   - **a_share**：识别中国大陆法定节假日（春节、清明、劳动节、端午、中秋、国庆及调休）和周末
   - **us**：识别美国法定节假日（NYSE 休市日）和周末
   - **hk**：识别香港法定节假日和周末
   - **crypto**：永不休市，直接继续
   - **other**：直接询问用户是否为交易日
   - 非交易日 → 提示"今天好像不是交易日，要补写某天的日志吗？"
3. 问用户：记今天的日志，还是补某天的？（默认当天）

---

### Step 1: 市场环境（自动获取，不要问用户）

确认日期后**立即自动抓取**，无需等用户输入。根据 `$MARKET` 选择数据源：

#### A股（market = a_share）

并行 WebFetch：
- 上证综指：`https://push2.eastmoney.com/api/qt/stock/get?secid=1.000001&fields=f43,f170,f47,f48&fltt=2&invt=2`
- 深证成指：`https://push2.eastmoney.com/api/qt/stock/get?secid=0.399001&fields=f43,f170,f47,f48&fltt=2&invt=2`
- 创业板指：`https://push2.eastmoney.com/api/qt/stock/get?secid=0.399006&fields=f43,f170,f47,f48&fltt=2&invt=2`

字段：`f43`=收盘价，`f170`=涨跌幅%，`f48`=成交额（元）。沪深成交额 = 两市 f48 之和换算为万亿。

失败则 WebSearch：`上证指数 深证 创业板 今日收盘 {日期}`

#### 美股（market = us）

并行 WebFetch（Yahoo Finance）：
- S&P 500：`https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?interval=1d&range=1d`
- NASDAQ：`https://query1.finance.yahoo.com/v8/finance/chart/%5EIXIC?interval=1d&range=1d`
- Dow Jones：`https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=1d&range=1d`
- VIX：`https://query1.finance.yahoo.com/v8/finance/chart/%5EVIX?interval=1d&range=1d`

取 `chart.result[0].meta.regularMarketPrice` 和 `regularMarketChangePercent`。

#### 港股（market = hk）

并行 WebFetch（Yahoo Finance）：
- 恒生指数：`https://query1.finance.yahoo.com/v8/finance/chart/%5EHSI?interval=1d&range=1d`
- 恒生国企：`https://query1.finance.yahoo.com/v8/finance/chart/%5EHSCEI?interval=1d&range=1d`
- 恒生科技：`https://query1.finance.yahoo.com/v8/finance/chart/%5EHSTECH?interval=1d&range=1d`

#### 加密货币（market = crypto）

WebFetch：
`https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum,solana&vs_currencies=usd&include_24hr_change=true`

取各币 `usd`（价格）和 `usd_24h_change`（24h涨跌%）。

#### 其他（market = other）

跳过自动抓取，在 Step 1e 直接让用户手动填写。

---

#### Step 1b — 补充数据（WebSearch，并行）

根据市场搜索：

**A股**：
1. `A股 今日涨停家数 跌停家数 {日期}`
2. `北向资金 今日净买入 {日期}`
3. `沪深两市 融资买入额 {日期}`
4. `iVIX A股波动率指数 {日期}`
5. `A股 今日热门板块 主线 {日期}`

**美股**：
1. `US market sector rotation today {日期}`
2. `Fed news economic data release {日期}`

**港股**：
1. `南向资金 港股通 今日净买入 {日期}`
2. `港股 今日热门板块 {日期}`

**加密货币**：
1. `crypto fear greed index today {日期}`
2. `bitcoin dominance BTC.D {日期}`

---

#### Step 1e — 展示并确认

格式：
```
📊 今日市场 [{日期}，自动获取]
─────────────────────────────
（展示已获取的指数/价格数据）
─────────────────────────────
还有什么要补充？（直接回车跳过）
```

用户可补充未获取到的数据或政策消息。

---

### Step 1.5: 持仓快照

#### 读取上次持仓

读取 `$JOURNAL_PATH/持仓记录.csv`（及港股 CSV），找到日期列最大值对应的行展示。

若有历史记录：
```
📋 上次持仓记录（{上次日期}）
───────────────────────────────
 代码/Ticker  名称        市场    数量    均成本
 ...
───────────────────────────────
发一下今天的持仓截图，或者说"没变"直接沿用 ↑
```

若无历史记录："第一次记录持仓，发一下持仓截图，或者直接告诉我当前仓位。"

#### 解析持仓截图

从截图中提取：代码/Ticker、名称、持仓数量（持仓量非可用量）、均成本（摊薄）、货币。

**市场判断规则**：

- **A股**：6xxxxx→A沪，0/3xxxxx→A深，5xxxxx→A沪ETF，15xxxx/159xxx→A深ETF，5位数→港股
- **美股**：大写字母 ticker（AAPL、SPY 等），货币 USD，市场字段填 NYSE 或 NASDAQ
- **港股**：5位数字代码，货币 HKD
- **加密货币**：大写字母（BTC、ETH、SOL 等），货币 USD，市场字段填 Crypto
- **其他**：根据截图灵活识别

解析后列出请用户确认。若截图均成本与上次记录不同，以截图为准。负成本属正常现象，直接使用。

---

### Step 2: 今日操作

```
今天做了什么操作？
- 可以发成交记录截图，我来解析
- 也可以直接说：买/卖/做T/不动 + 标的 + 数量
- 最重要的是：为什么这么做？
- 没有操作就说"没动"
```

若发截图：提取操作方向/标的/数量/价格/时间，追问每笔决策理由。

---

### Step 3: 考虑过但没做的

"今天有没有想做但最终没做的操作？为什么没做？（没有就跳过）"

---

### Step 4: 心态反思（核心）

从以下四类中各随机选1个，逐一提问，等回答再问下一个：

**情绪觉察 ◐**
- 今天交易时情绪状态是什么？(兴奋/焦虑/平静/FOMO)
- 有没有"手痒想做点什么"的冲动？做了还是忍住了？
- 有没有因为某个标的的涨跌影响整体心情？
- 今天收盘后第一反应是满意还是不安？
- 今天的决策，如果昨天做会不同吗？

**纪律审计 ◈**
- 今天有没有违反自己的规则？哪条？
- 减仓/加仓的 trigger 是规则触发还是临时判断？
- 今天的操作，一周后你会觉得是对的吗？
- 止盈/止损规则今天有没有被测试？执行了吗？
- 今天有没有"不动"的决策？为什么不动？

**偏差检查 ◇**
- 有没有因为"已经赚了"就放松风控？(house money effect)
- 减仓后标的继续涨，你的感受是什么？(regret bias)
- 今天有没有被"沉没成本"影响？(不愿卖亏损的仓位)
- 有没有把今天的结果当成能力而不是运气？(outcome bias)
- 有没有因为信息源/社群推荐就降低了分析标准？

**全局视角 ○**
- 你现在的整体仓位结构舒服吗？能安心睡觉吗？
- 有没有新的 thesis 或者观察值得记录？
- 今天的操作让你离年度目标更近还是更远？
- 如果一个月后回看今天，最重要的 takeaway 是什么？

---

### Step 5: Takeaway

"一句话总结今天最重要的认知？"

---

### Step 6: 生成日志 + 更新持仓 CSV

#### Step 6a — 自动获取今日收盘价

根据 `$MARKET` 选择 API：

**A股**（eastmoney，secid 规则）：
- 沪市股票（6xxxxx）→ `1.6XXXXX`
- 深市股票（0/3xxxxx）→ `0.XXXXXX`
- 沪市ETF（5xxxxx）→ `1.5XXXXX`
- 深市ETF（15xxxx/159xxx）→ `0.XXXXXX`
- 港股通（5位）→ 先试 `116.0XXXX`，失败改 `128.0XXXX`

接口：`https://push2.eastmoney.com/api/qt/stock/get?secid={secid}&fields=f43,f57&fltt=2&invt=2`

**美股 / 港股**（Yahoo Finance）：
`https://query1.finance.yahoo.com/v8/finance/chart/{TICKER}?interval=1d&range=1d`
取 `meta.regularMarketPrice`。

**加密货币**（CoinGecko）：
`https://api.coingecko.com/api/v3/simple/price?ids={coin-id}&vs_currencies=usd`
常用 id：bitcoin、ethereum、solana。

失败则 WebSearch 搜该标的今日收盘价，提醒用户核实。

#### Step 6b — 追加持仓记录 CSV

- 港股（HKD计价）→ `$JOURNAL_PATH/持仓记录_港股.csv`
- 其余所有市场 → `$JOURNAL_PATH/持仓记录.csv`

**CSV 格式（首次创建时写入表头）：**
```
日期,代码,名称,市场,方向,数量,均成本,货币,当日收盘,市值,持仓盈亏,盈亏%,当日盈亏
```

字段说明：
- `市场`：A沪 / A深 / A沪ETF / A深ETF / 港股 / NYSE / NASDAQ / ETF / Crypto / 其他
- `货币`：CNY / HKD / USD / 其他
- `持仓盈亏`：(今收 - 均成本) × 数量
- `盈亏%`：(今收 - 均成本) / ABS(均成本) × 100（负成本用绝对值）
- `当日盈亏`：从券商截图读取，无数据填 `—`

CSV 只追加，不修改历史行。

#### Step 6c — 生成 Markdown 日志

写入 `$JOURNAL_PATH/YYYY-MM-DD.md`。若当天已有文件，询问是覆盖还是追加。

Markdown 格式：
```markdown
---
parent: "[[_交易日记]]"
date: YYYY-MM-DD
weekday: 周X
market: "市场名称"
market_index: "主要指数 XXXX"
operations_count: N
tags:
  - 交易日记
---

# YYYY-MM-DD 交易日志

## 市场环境

| 指标 | 数值 |
|------|------|
| （按市场填写对应指数） | ... |

**补充**: 用户补充内容（无则省略）

## 持仓快照

| 代码 | 名称 | 数量 | 均成本 | 今收 | 货币 | 市值 | 盈亏 | 盈亏% |
|------|------|------|--------|------|------|------|------|-------|

## 今日操作

（无操作：*今天没有操作 — 有时候最好的交易就是不交易*）

## 考虑过但没做

（无则省略）

## 心态反思

### ◐ 情绪觉察
**Q**: 问题原文
用户回答原文

### ◈ 纪律审计
...

### ◇ 偏差检查
...

## Takeaway

> 用户一句话总结
```

#### Step 6d — 更新索引

在 `$JOURNAL_PATH/_交易日记.md` 表格顶部插入新行。不存在则创建。

#### Step 6e — 周复盘（仅周五）

"今天是周五，顺手做一下本周复盘？（说'不用'跳过）"

若做，内容追加到日志末尾 `## 本周复盘` section。

#### Step 6f — 完成提示

```
✅ 日志已保存：{日期}.md
📊 持仓记录已更新：持仓记录.csv（N 条）

今日 Takeaway：
> {用户一句话总结}
```

---

## 注意事项

- 用户的原文回答尽量保留原样，不要润色或改写
- 中英混杂是正常的，不要统一成纯中文或纯英文
- 若用户在对话中提到额外的观察或想法，作为补充内容加到日志最后
- 持仓 CSV 只追加，绝不修改或删除历史行
- 若自动获取的收盘价明显异常，提醒用户手动核实后再写入
- 日期默认用当天；如果用户说"补昨天的"或指定日期，用指定日期
