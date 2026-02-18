# HL RSI Divergence Scalper

BTC 1-minute RSI divergence scalper on Hyperliquid perpetuals.

## Strategy
- Detects **bullish divergence**: price makes lower low, RSI(14) makes higher low while RSI < 30
- Detects **bearish divergence**: price makes higher high, RSI(14) makes lower high while RSI > 70
- Pivot-based swing detection (5-bar lookback) for reliable divergence signals
- Mean reversion entries with trailing stop to let winners run

## Risk Management
- 5x cross leverage
- 0.8% stop loss / 1.5% take profit (1.87:1 R:R)
- Trailing stop: activates at 0.8% profit, trails by 0.4%
- 2-min breakeven timeout (no dead money)
- $2 daily circuit breaker
- Maker limit entries (0.015% fee vs 0.045% taker)

## Usage

```bash
npm install hyperliquid

# Dry run
HYPERLIQUID_PRIVATE_KEY=0x... node hl_rsi_divergence.mjs

# Live
HYPERLIQUID_PRIVATE_KEY=0x... node hl_rsi_divergence.mjs --live
```

## Config (top of hl_rsi_divergence.mjs)
| Param | Default | Description |
|-------|---------|-------------|
| RSI_PERIOD | 14 | RSI calculation period |
| RSI_OVERSOLD | 30 | Bullish divergence zone |
| RSI_OVERBOUGHT | 70 | Bearish divergence zone |
| PIVOT_LOOKBACK | 5 | Bars each side for pivot detection |
| LEVERAGE | 5 | Cross margin leverage |
| STOP_LOSS_PCT | 0.8% | Hard stop |
| TAKE_PROFIT_PCT | 1.5% | Target |
| POLL_INTERVAL_MS | 10000 | Scan every 10s |

## Requirements
- Node.js 18+
- Hyperliquid API wallet key

## ⚠️ Disclaimer
Experimental trading software. Use at your own risk.
