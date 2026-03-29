# Panther Bot - Three Candle Strategy

Isolated trading bot running **Strategy C (Three Candle)** from the Panther Trading Bot system.

## Strategy Overview

The Three Candle strategy detects momentum bursts on the 3-minute timeframe:

1. **Pattern Detection** - 3 consecutive same-direction candles (all bullish or all bearish)
2. **Volume Confirmation** - Requires increasing volume across all 3 candles
3. **ATR Filter** - Optional min/max ATR bounds to avoid low-volatility or spike conditions

### Trading Sessions
- **Active:** Asia session only (01:00 - 09:00 UTC+1)
- **Inactive:** London & New York sessions

### Position Management
- Stop-loss at the open of the first candle in the pattern
- Time-based exit: positions auto-close after 30 seconds
- Price-based exit: closes on stop-loss hit during monitoring

## Setup

```bash
# Set environment variables
export BYBIT_API_KEY="your_key"
export BYBIT_API_SECRET="your_secret"
export BYBIT_TESTNET="true"
export BYBIT_DEMO="true"

# Install dependencies
pip install pybit fastapi uvicorn

# Run the bot
uvicorn web.api.server:app --host 0.0.0.0 --port 8000
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `BOT_FALLBACK_EQUITY` | `500` | Fallback equity if API fails |
| `BOT_MARGIN_SAFETY_PCT` | `0.20` | Margin safety buffer (20%) |
| `BYBIT_LEVERAGE` | `50` | Trading leverage |

## Architecture

```
main.py              - Bot engine (Three Candle only)
strategies/
  strategy_c.py      - Three consecutive candle pattern detector
  indicators.py      - ATR and other technical indicators
execution/           - Order management, position tracking, risk control
exchange/            - Bybit client wrapper
web/                 - FastAPI server + dashboard UI
```
