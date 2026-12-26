# Awesome Trading Bots [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of trading bots for crypto, stocks, options and prediction markets: open source, hosted and built into exchanges.

Every link was checked in December 2026. A listing is not a recommendation, and no bot here comes with a promise of profit. Read the safety section before you give a bot a key.

## Contents

- [Open-Source Bots](#open-source-bots)
- [Frameworks and Engines](#frameworks-and-engines)
- [Ready-Made Strategies](#ready-made-strategies)
- [Hosted Crypto Bots](#hosted-crypto-bots)
- [Desktop Bots](#desktop-bots)
- [Bots Built Into Exchanges](#bots-built-into-exchanges)
- [On-Chain Bots](#on-chain-bots)
- [Prediction Market Bots](#prediction-market-bots)
- [Stocks and Options](#stocks-and-options)
- [Alerts to Orders](#alerts-to-orders)
- [AI Agents](#ai-agents)
- [Building Blocks](#building-blocks)
- [Safety](#safety)

## Open-Source Bots

Bots you install, configure and run yourself.

- [Freqtrade](https://github.com/freqtrade/freqtrade) - Python crypto bot with backtesting, parameter optimization, machine learning and a web UI.
- [Hummingbot](https://github.com/hummingbot/hummingbot) - Market making and arbitrage bots for centralized and decentralized crypto exchanges.
- [OctoBot](https://github.com/Drakkar-Software/OctoBot) - Crypto bot with a simple interface for grid, DCA, AI and TradingView strategies.
- [Superalgos](https://github.com/Superalgos/Superalgos) - Visual designer for crypto bots with charting, data mining, backtesting and paper trading.
- [Passivbot](https://github.com/enarjord/passivbot) - Python bot for perpetual futures on Bybit, OKX, Binance, Hyperliquid and other exchanges.
- [Binance Trading Bot](https://github.com/chrisleekr/binance-trading-bot) - Binance bot with pluggable strategies, backtesting, a live dashboard and an MCP server.
- [Intelligent Trading Bot](https://github.com/asavinov/intelligent-trading-bot) - Generates signals and trades with machine learning models that you train.
- [EA31337](https://github.com/EA31337/EA31337) - Multi-strategy forex robot for MetaTrader 4 and 5.

## Frameworks and Engines

Code libraries for writing, testing and running your own bot.

- [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) - Trading engine with a Rust core and a Python API that runs the same strategy in backtests and live.
- [LEAN](https://github.com/QuantConnect/Lean) - Engine behind QuantConnect for strategies in Python and C# across asset classes.
- [Jesse](https://github.com/jesse-ai/jesse) - Python framework for researching, backtesting and running crypto strategies.
- [VeighNa](https://github.com/vnpy/vnpy) - Python framework for quantitative trading, documented mainly in Chinese.
- [StockSharp](https://github.com/StockSharp/StockSharp) - C# platform for trading robots on stock, forex, crypto and options markets.
- [Lumibot](https://github.com/Lumiwealth/lumibot) - Python framework for stocks, options, futures, forex and crypto with one code base for backtests and live trading.
- [GoCryptoTrader](https://github.com/thrasher-corp/gocryptotrader) - Crypto bot and framework in Go for many exchanges.
- [BBGO](https://github.com/c9s/bbgo) - Crypto bot framework in Go.
- [Barter](https://github.com/barter-rs/barter-rs) - Rust framework for event-driven live trading and backtesting.
- [OpenAlgo](https://github.com/marketcalls/openalgo) - Self-hosted platform that connects strategies to Indian brokers through one API.
- [Investing Algorithm Framework](https://github.com/coding-kitties/investing-algorithm-framework) - Python framework for developing, backtesting and deploying bots.
- [OsEngine](https://github.com/AlexWan/OsEngine) - C# platform for trading robots with connectors to Moscow Exchange and crypto exchanges.
- [TensorTrade](https://github.com/tensortrade-org/tensortrade) - Reinforcement learning framework for training trading agents.

## Ready-Made Strategies

- [Freqtrade Strategies](https://github.com/freqtrade/freqtrade-strategies) - Example strategies from the Freqtrade team.
- [NostalgiaForInfinity](https://github.com/iterativv/NostalgiaForInfinity) - Community strategy for Freqtrade with frequent updates.
- [MQL5 Market](https://www.mql5.com/en/market) - Store of free and paid robots and indicators for MetaTrader.

## Hosted Crypto Bots

Services that run in the cloud and trade on your exchange account through an API key.

- [3Commas](https://3commas.io/) - Bots for several exchanges from one dashboard, with backtesting.
- [Cryptohopper](https://www.cryptohopper.com/) - DCA, trailing and copy bots with backtesting and paper trading.
- [Bitsgap](https://bitsgap.com/) - Bots, a manual terminal, a demo mode and a portfolio tracker for many exchanges.
- [OctoBot Cloud](https://www.octobot.cloud/) - Hosted version of the open-source OctoBot.
- [WunderTrading](https://wundertrading.com/en) - DCA and grid bots, spread trading and TradingView automation.
- [Coinrule](https://coinrule.com/) - Rules without code for crypto exchanges, on-chain markets and stocks.
- [TradeSanta](https://tradesanta.com/) - Cloud bots for crypto exchanges.
- [Altrady](https://www.altrady.com/) - Multi-exchange terminal with bots, a market scanner and a trade journal.
- [Cornix](https://cornix.io/) - Runs DCA, grid, TradingView and signal bots, with backtesting.
- [Darkbot](https://darkbot.io/) - Bots with a strategy designer, backtesting and paper trading.
- [Stoic AI](https://stoic.ai/) - Ready-to-use quantitative strategies that trade while funds stay on your exchange.
- [Tridrift](https://tridrift.com/) - Crypto futures bot with three built-in strategy engines and a paper demo.

## Desktop Bots

Closed-source programs that run on your own computer.

- [Gunbot](https://www.gunbot.com/) - Bot for spot, futures and DeFi markets with built-in strategies or custom JavaScript.
- [HaasOnline](https://haasonline.com/) - Crypto automation software with a strategy framework, backtesting and technical indicators.
- [KryllOS](https://kryll.io/) - Free desktop app that builds strategies from blocks, backtests them and keeps API keys on your machine.
- [CryptoBot Pro](https://gribbot-btc-usdc.netlify.app) - Grid bot for the BTC spot market on seven exchanges, for Windows, Linux and macOS.
- [SolHorizon](https://github.com/SolHorizon/SolHorizon) - Windows bot for Solana tokens with paper trading; it uses a wallet private key, and only its core library is published.

## Bots Built Into Exchanges

No API key and no third party: the bot runs inside the exchange account.

- [Binance Trading Bots](https://www.binance.com/en/trading-bots) - Spot grid, futures grid and DCA bots with a marketplace of settings to copy.
- [Bybit Trading Bot](https://www.bybit.com/en/tradingbot/) - Bots inside the Bybit exchange.
- [OKX Trading Bots](https://www.okx.com/trading-bot) - Bot marketplace of the OKX exchange.
- [Pionex](https://www.pionex.com/en/) - Crypto exchange designed around its built-in bots.
- [KuCoin Trading Bot](https://www.kucoin.com/trading-bot) - Spot grid, DCA and other bots inside KuCoin.
- [Bitget Trading Bot](https://www.bitget.com/trading-bot) - Grid, Martingale and auto-invest bots with a simulation before going live.
- [Gate Bots](https://www.gate.com/strategybot) - Strategy bots inside the Gate exchange.

## On-Chain Bots

Bots for tokens and perpetuals on decentralized exchanges.

- [Anello](https://anello.app/) - Non-custodial Hyperliquid app with grid bots and scheduled DCA.
- [Hyperliquid Trading Bot](https://github.com/chainstacklabs/hyperliquid-trading-bot) - Open-source Python bot for Hyperliquid from Chainstack.
- [Pump.fun Bot](https://github.com/chainstacklabs/pumpfun-bonkfun-bot) - Open-source Python bot for Solana launchpads that works through your own RPC node.
- [ScreenerBot](https://github.com/farfary/ScreenerBot) - Self-hosted Solana bot in Rust with a token screener, stop loss and an MCP server; source-available.
- [BONKbot](https://bonkbot.io) - Telegram bot for buying and selling Solana tokens.
- [Maestro](https://www.maestro.trade/) - Telegram bot for Solana, Ethereum, BNB Chain and Base with sniping and limit orders.
- [Banana Gun](https://bananagun.io/) - Telegram bot and web terminal for Solana, Ethereum and Base.
- [Trojan](https://trojan.com/) - Telegram bot and web terminal for Solana with automated orders.

## Prediction Market Bots

- [Homerun](https://github.com/braedonsaunders/homerun) - Open-source platform for Polymarket and Kalshi strategies in Python with backtesting and paper trading.
- [Poly-Maker](https://github.com/warproxxx/poly-maker) - Open-source market maker that keeps orders on both sides of the Polymarket order book.
- [OctoBot Prediction Market](https://github.com/Drakkar-Software/OctoBot-Prediction-Market) - Open-source Polymarket bot for arbitrage and copy trading.

## Stocks and Options

- [Composer](https://www.composer.trade/) - Builds stock strategies with AI and without code, backtests them and runs them; part of SoFi.
- [Option Alpha](https://optionalpha.com/) - Builds, tests and automates options trading plans.
- [WhisperTrades](https://whispertrades.com/) - Options bots without code for Schwab, tastytrade and Tradier, with intraday backtesting.
- [Capitalise.ai](https://capitalise.ai/) - Automation and backtesting without code.
- [Tradetron](https://tradetron.tech/) - Strategy builder without code for Indian brokers.
- [QuantConnect](https://www.quantconnect.com/) - Cloud research, backtesting and live trading on the LEAN engine.

## Alerts to Orders

Turn a TradingView alert or a webhook into an order.

- [TradersPost](https://traderspost.io/) - Executes strategies from alerts in connected brokerage accounts.
- [SignalStack](https://signalstack.com/) - Order gateway that places signals at connected brokers and crypto exchanges.
- [Autoview](https://autoview.com/) - Cloud webhook automation for brokers and exchanges, from TradingView, your own code or an AI agent.
- [Alertatron](https://alertatron.com/) - Executes TradingView alerts on Bybit, Binance, OKX, Deribit and other crypto exchanges.
- [PickMyTrade](https://pickmytrade.trade/) - Sends TradingView strategies to Tradovate, Rithmic, Interactive Brokers and other brokers.
- [TV-Hub](https://www.tv-hub.org/) - Crypto bot for TradingView alerts and Telegram signals.
- [Nyria](https://nyria.io/) - Turns alerts from TradingView, Discord, Telegram, MCP or webhooks into broker orders, with a paper account.

## AI Agents

Systems where a language model researches, decides or trades.

- [TradingAgents](https://github.com/TauricResearch/TradingAgents) - Open-source framework in which several agents research a trade and debate it.
- [AI Hedge Fund](https://github.com/virattt/ai-hedge-fund) - Educational open-source project with a team of agents that make trading decisions.
- [AI-Trader](https://github.com/HKUDS/AI-Trader) - Open-source platform for trading by AI agents, from the University of Hong Kong.
- [Almanak](https://almanak.co/) - Open-source harness that writes, backtests and runs DeFi strategies with funds in your own Safe.
- [QuantPilot](https://quantpilot.com/) - Agents from 3Commas that build, backtest and optimize strategies.
- [NeuPortal](https://neuportal.ai/en) - Hosted terminals where you watch AI agents trade crypto, with a demo account.
- [Walbi](https://walbi.com/) - Runs a ready or prompt-built agent on perpetual futures; the deposit is held on the platform.

## Building Blocks

- [CCXT](https://github.com/ccxt/ccxt) - One trading API for more than 100 crypto exchanges, in several languages.
- [Alpaca](https://alpaca.markets/) - Brokerage with a trading API for US stocks, options and crypto.
- [Hyperliquid Python SDK](https://github.com/hyperliquid-dex/hyperliquid-python-sdk) - Official Python client for the Hyperliquid API.
- [Exchange API Latency by City](https://github.com/DanielChernov7/exchange-latency) - Round-trip times from 21 cities to the APIs of six crypto exchanges, measured in November 2026, with the script to repeat the test.

## Safety

Give a bot an API key that can trade but not withdraw, start on paper or with a small balance, and never paste the private key of your main wallet into a bot.

- [CFTC Advisory on Trading Bots](https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/SITradingBots.html) - Warning of the US regulator about bots that promise unreasonably high or guaranteed returns.
- [Fake Solana Bot on GitHub](https://cointelegraph.com/news/solana-trading-bot-github-malware-scam) - How a repository posing as a Solana bot stole wallet credentials.
- [Hijacked Polymarket Bot Repository](https://www.stepsecurity.io/blog/malicious-polymarket-bot-hides-in-hijacked-dev-protocol-github-org-and-steals-wallet-keys) - How a bot on a hijacked GitHub organization stole wallet keys.

## Related Lists

- [Awesome Copy Trading](https://github.com/suenot/awesome-copy-trading) - Copy trading platforms, trade copiers and trader analytics.
- [Awesome Trading Terminals](https://github.com/suenot/awesome-trading-terminal) - Terminals for crypto, stocks and futures.
- [Awesome Crypto Trading](https://github.com/suenot/awesome-crypto-trading) - Resources for crypto trading.
- [Awesome Crypto Trading Bots](https://github.com/botcrypto-io/awesome-crypto-trading-bots) - Crypto bots, libraries and learning material.
- [Awesome Quant](https://github.com/wilsonfreitas/awesome-quant) - Libraries and resources for quantitative finance.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.
