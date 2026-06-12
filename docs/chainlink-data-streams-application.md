# Chainlink Data Streams 申请指南

这份文档用于申请 Chainlink Data Streams API 访问权限，并说明如何把它接入 PM Crypto Prediction Market Bot。

重点不是申请服务器，也不是自己跑 Chainlink 节点，而是申请 Data Streams 的 API credentials，包括 API key、API secret、可访问的 stream IDs、WebSocket/REST 权限、主网订阅价格和额度。

## 申请入口

可以从这些入口联系 Chainlink：

- Chainlink Data Streams 页面里的 `Talk to an expert`
- Chainlink Data Streams 文档里的 `Contact us`
- Data Streams Billing 页面里的主网 pricing/subscription 联系入口

申请目标建议写成：

```text
Request Chainlink Data Streams testnet access first, then discuss mainnet pricing, stream IDs, rate limits, and subscription options.
```

## 表单填写建议

### Company / Project Name

```text
PM Crypto Prediction Market Bot
```

不要写成 Polymarket 官方项目。这个项目应明确定位为第三方交易和风控工具。

### Website

如果暂时没有官网，可以先使用本 GitHub 仓库首页：

```text
https://github.com/hanguang254/PM-Crypto-Prediction-Market-Bot
```

后续也可以换成 Vercel、Notion、GitBook 或独立官网页面。

### Job Title

```text
Founder / Developer
```

### Project Description

```text
A third-party automated trading and risk-monitoring bot for crypto price-based prediction markets.
The system uses low-latency, timestamped market data to monitor BTC/ETH/SOL price conditions,
manage execution risk, and avoid stale or manipulated price inputs.
```

### Use Case

```text
- Offchain trading signal generation
- Price validation for short-duration crypto prediction markets
- Stale-price protection before order submission
- Risk checks before submitting orders to the Polymarket CLOB
```

### Required Data

```text
- BTC/USD
- ETH/USD
- SOL/USD
- Other major crypto pairs if available
```

### Integration

```text
- Rust backend
- WebSocket preferred
- REST fallback
- Testnet access first
- Mainnet access and pricing discussion after prototype validation
```

### Expected Usage

```text
- Low-latency streaming
- Small-scale private bot at first
- Internal trading and risk system
- No public redistribution of Chainlink data
```

## 推荐发送内容

可以直接复制这段英文到申请表的 message/use case 字段：

```text
Hi Chainlink team,

I am building a third-party automated trading and risk-monitoring bot for crypto price-based prediction markets, including short-duration markets on Polymarket.

I would like to request access to Chainlink Data Streams for low-latency, timestamped, verifiable crypto market data. My current integration target is an offchain Rust backend that consumes market data via WebSocket, with REST as a fallback. The bot uses price data for signal generation, stale-price protection, and execution-risk checks before submitting orders.

The initial streams I am interested in are BTC/USD, ETH/USD, and SOL/USD. I would like to request testnet access first, and then discuss mainnet access, pricing, rate limits, and subscription options.

I will not redistribute Chainlink data publicly. The data will be used internally by my trading/risk system.

Could you please advise on:
1. Available crypto Data Streams and stream IDs
2. Mainnet pricing and subscription options
3. API key / API secret provisioning
4. WebSocket endpoint access
5. Any usage restrictions for third-party trading bots

Thanks.
```

## 申请时重点强调

建议重点表达：

- low-latency market data
- timestamped data
- risk management
- stale price protection
- prediction market price-based markets
- internal trading/risk engine
- no redistribution

不建议把重点写成：

- arbitrage
- betting
- exploiting Polymarket
- front-running
- guaranteed profit

交易机器人本身不是问题，但商业沟通里应表达为市场数据风控和执行系统。

## 技术接入方案

推荐架构：

```text
Chainlink Data Streams WebSocket
        |
        v
Local price cache
        |
        v
Validate timestamp, staleness, bid, ask, and mid price
        |
        v
Check whether BTC/ETH/SOL is near or beyond the market threshold
        |
        v
Submit orders through the prediction market CLOB
        |
        v
Monitor fills, positions, and exposure
```

对当前机器人来说，优先做 offchain 判断即可。链上验证更适合自己写合约结算、做公开协议，或需要把 Data Streams report 传入链上合约验证的场景。

## Rust / API 注意事项

Chainlink Data Streams 有 Rust SDK。优先使用 SDK，因为 SDK 可以处理一部分认证和解码细节。

如果直接调用 API，需要准备：

- API key
- API secret
- 毫秒级 timestamp
- HMAC-SHA256 signature
- WebSocket 或 REST endpoint
- stream IDs / feed IDs

API key 不要写死到代码里：

```bash
export CHAINLINK_API_KEY="your_api_key"
export CHAINLINK_API_SECRET="your_api_secret"
```

服务器时间必须同步，因为请求 timestamp 与服务器时间偏差过大会导致认证失败。

Ubuntu 示例：

```bash
sudo apt update
sudo apt install -y chrony
sudo systemctl enable --now chrony
chronyc tracking
```

## 如果暂时没有批下来

可以先用替代数据源做机器人原型，但要把它们当成临时信号源，而不是最终结算级 oracle：

- 交易所 WebSocket：Coinbase、Kraken、Binance、OKX 等，用于价格监听和策略原型。
- 多源价格聚合：至少比较 2-3 个交易所价格，过滤明显异常值。
- REST 补漏：WebSocket 断线时拉取最近价格并标记数据新鲜度。
- 严格风控：设置 staleness 阈值、最大价差阈值、最大仓位和下单冷却时间。

临时方案不要公开宣称具备 Chainlink Data Streams 同等级别的可验证性。等拿到 Data Streams access 后，再切换到 WebSocket 主路径和 REST fallback。

## 现实预期

个人开发者可以提交申请，但主网权限和价格通常需要沟通，不一定马上批准。

建议路径：

1. 用本仓库作为项目页提交申请。
2. 先申请 testnet access。
3. 拿到 API credentials 后接 WebSocket。
4. 本地完成 price cache、staleness check 和风控。
5. 策略稳定后再沟通 mainnet subscription。

Polymarket 已经公开宣布过与 Chainlink 的集成，用于资产价格类预测市场的更及时结算。这个背景说明 prediction markets / asset pricing resolution 是 Chainlink Data Streams 的匹配场景，但本项目仍应清楚声明自己是第三方工具，不代表 Polymarket 官方。

## 官方参考

- Chainlink Data Streams: https://docs.chain.link/data-streams
- Billing: https://docs.chain.link/data-streams/billing
- Authentication: https://docs.chain.link/data-streams/reference/data-streams-api/authentication
- REST API: https://docs.chain.link/data-streams/reference/data-streams-api/interface-api
- WebSocket API: https://docs.chain.link/data-streams/reference/data-streams-api/interface-ws
- Polymarket and Chainlink announcement: https://www.prnewswire.com/news-releases/polymarket-partners-with-chainlink-to-enhance-accuracy-of-prediction-market-resolutions-302555123.html
