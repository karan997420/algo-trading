# Strategic Workflow Implementation Plan

I think **workflow-by-workflow is the RIGHT approach**. Here's why:

## Why Incremental is Better

✅ **Test data quality first** - No point building complex analysis if Yahoo Finance data doesn't work  
✅ **Validate each component** - Catch issues early before they compound  
✅ **Adjust based on your needs** - You might want different tickers, timeframes, etc.  
✅ **Learn the system** - Understand each piece before adding complexity  
✅ **Avoid debugging hell** - If something breaks, you know exactly which workflow  

---

## Proposed Implementation Sequence

```
WORKFLOW 1: Data Collection Test ⭐ START HERE
  ↓ (Test: Can we get reliable data?)
  
WORKFLOW 2: Universe Builder
  ↓ (Test: Do we have a good ticker list?)
  
WORKFLOW 3: Technical Analysis Engine
  ↓ (Test: Are indicators calculating correctly?)
  
WORKFLOW 4: Screening & Filtering
  ↓ (Test: Are we narrowing to good candidates?)
  
WORKFLOW 5: Signal Generation
  ↓ (Test: Do signals make sense?)
  
WORKFLOW 6: Alerts & Output
  ↓ (Production ready!)
```

---

## WORKFLOW 1: Data Collection Test (START HERE)

### Objective
**Prove that Yahoo Finance works reliably in n8n and we can get OHLCV data for any ticker**

### What This Workflow Does
1. Takes a single ticker (e.g., AAPL)
2. Fetches 60 days of historical data from Yahoo Finance
3. Fetches current real-time quote
4. Calculates basic indicators (EMA, RSI)
5. Displays results in a readable format
6. Tests multiple asset classes (stock, ETF, commodity, forex)

### n8n Workflow JSON

```json
{
  "name": "01_Data_Collection_Test",
  "nodes": [
    {
      "parameters": {},
      "id": "manual-trigger",
      "name": "Manual Trigger",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [240, 300]
    },
    {
      "parameters": {
        "values": {
          "string": [
            {
              "name": "tickers",
              "value": "AAPL,SPY,GLD,CL=F,EURUSD=X"
            }
          ]
        },
        "options": {}
      },
      "id": "set-tickers",
      "name": "Set Test Tickers",
      "type": "n8n-nodes-base.set",
      "typeVersion": 1,
      "position": [440, 300]
    },
    {
      "parameters": {
        "fieldToSplitOut": "tickers",
        "options": {}
      },
      "id": "split-tickers",
      "name": "Split Tickers",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [640, 300]
    },
    {
      "parameters": {
        "url": "=https://query1.finance.yahoo.com/v8/finance/chart/{{ $json.tickers }}?period1={{ Math.floor(Date.now()/1000 - 60*24*60*60) }}&period2={{ Math.floor(Date.now()/1000) }}&interval=1d",
        "options": {
          "headers": {
            "entries": [
              {
                "name": "User-Agent",
                "value": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
              }
            ]
          }
        }
      },
      "id": "fetch-yahoo-data",
      "name": "Fetch Yahoo Finance Data",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 3,
      "position": [840, 300]
    },
    {
      "parameters": {
        "jsCode": "// Parse Yahoo Finance response\nconst response = $input.first().json;\nconst ticker = response.chart.result[0].meta.symbol;\nconst timestamps = response.chart.result[0].timestamp;\nconst quotes = response.chart.result[0].indicators.quote[0];\n\n// Build OHLCV array\nconst bars = timestamps.map((t, i) => ({\n  timestamp: new Date(t * 1000).toISOString().split('T')[0],\n  open: quotes.open[i],\n  high: quotes.high[i],\n  low: quotes.low[i],\n  close: quotes.close[i],\n  volume: quotes.volume[i]\n})).filter(bar => bar.close !== null); // Remove null values\n\n// Extract closes for calculations\nconst closes = bars.map(b => b.close);\nconst volumes = bars.map(b => b.volume);\n\n// Calculate EMA\nfunction calculateEMA(prices, period) {\n  const k = 2 / (period + 1);\n  let ema = prices[0];\n  for (let i = 1; i < prices.length; i++) {\n    ema = prices[i] * k + ema * (1 - k);\n  }\n  return ema;\n}\n\n// Calculate RSI\nfunction calculateRSI(prices, period = 14) {\n  let gains = 0, losses = 0;\n  for (let i = prices.length - period; i < prices.length; i++) {\n    const change = prices[i] - prices[i - 1];\n    if (change > 0) gains += change;\n    else losses += Math.abs(change);\n  }\n  const avgGain = gains / period;\n  const avgLoss = losses / period;\n  const rs = avgGain / avgLoss;\n  return 100 - (100 / (1 + rs));\n}\n\n// Calculate indicators\nconst ema20 = calculateEMA(closes.slice(-20), 20);\nconst ema50 = calculateEMA(closes.slice(-50), 50);\nconst rsi = calculateRSI(closes, 14);\nconst currentPrice = closes[closes.length - 1];\nconst avgVolume = volumes.slice(-20).reduce((a,b) => a+b, 0) / 20;\n\nreturn [{\n  json: {\n    ticker,\n    current_price: currentPrice.toFixed(2),\n    ema_20: ema20.toFixed(2),\n    ema_50: ema50.toFixed(2),\n    rsi: rsi.toFixed(2),\n    avg_volume: Math.round(avgVolume),\n    bars_count: bars.length,\n    trend: ema20 > ema50 ? 'BULLISH' : 'BEARISH',\n    momentum: rsi < 30 ? 'OVERSOLD' : rsi > 70 ? 'OVERBOUGHT' : 'NEUTRAL',\n    raw_data: bars.slice(-5) // Last 5 days for inspection\n  }\n}];"
      },
      "id": "parse-and-calculate",
      "name": "Parse & Calculate Indicators",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1040, 300]
    },
    {
      "parameters": {
        "content": "=## 📊 {{ $json.ticker }} Analysis\n\n**Current Price:** ${{ $json.current_price }}\n**EMA 20:** ${{ $json.ema_20 }}\n**EMA 50:** ${{ $json.ema_50 }}\n**RSI:** {{ $json.rsi }}\n**Avg Volume:** {{ $json.avg_volume }}\n\n**Trend:** {{ $json.trend }}\n**Momentum:** {{ $json.momentum }}\n\n**Data Points:** {{ $json.bars_count }} bars\n\n---",
        "height": 464,
        "width": 405
      },
      "id": "display-results",
      "name": "Display Results",
      "type": "n8n-nodes-base.stickyNote",
      "typeVersion": 1,
      "position": [1240, 300]
    }
  ],
  "connections": {
    "Manual Trigger": {
      "main": [[{"node": "Set Test Tickers", "type": "main", "index": 0}]]
    },
    "Set Test Tickers": {
      "main": [[{"node": "Split Tickers", "type": "main", "index": 0}]]
    },
    "Split Tickers": {
      "main": [[{"node": "Fetch Yahoo Finance Data", "type": "main", "index": 0}]]
    },
    "Fetch Yahoo Finance Data": {
      "main": [[{"node": "Parse & Calculate Indicators", "type": "main", "index": 0}]]
    },
    "Parse & Calculate Indicators": {
      "main": [[{"node": "Display Results", "type": "main", "index": 0}]]
    }
  },
  "settings": {}
}
```

---

## How to Import & Test

### Step 1: Copy the JSON above

### Step 2: Import into n8n
1. Open n8n
2. Click **"Add workflow"** → **"Import from File"**
3. Paste the JSON
4. Click **Import**

### Step 3: Execute
1. Click **"Execute Workflow"** (or press the play button)
2. Watch the nodes light up green
3. Click on "Parse & Calculate Indicators" node
4. View the output

### Expected Output
```json
{
  "ticker": "AAPL",
  "current_price": "179.50",
  "ema_20": "178.25",
  "ema_50": "175.80",
  "rsi": "58.42",
  "avg_volume": 52000000,
  "bars_count": 60,
  "trend": "BULLISH",
  "momentum": "NEUTRAL",
  "raw_data": [
    { "timestamp": "2026-02-05", "open": 177.5, "high": 179.2, "low": 177.1, "close": 178.9, "volume": 48000000 },
    { "timestamp": "2026-02-06", "open": 178.8, "high": 180.5, "low": 178.2, "close": 179.7, "volume": 51000000 },
    ...
  ]
}
```

---

## Testing Checklist

### ✅ Test Cases

**1. US Stock (AAPL)**
- [ ] Data loads successfully
- [ ] 60 bars returned
- [ ] Current price is reasonable
- [ ] Indicators calculate

**2. ETF (SPY)**
- [ ] Works same as stock
- [ ] Volume looks correct

**3. Commodity Futures (GLD or CL=F)**
- [ ] Yahoo Finance supports futures format
- [ ] Data quality check

**4. Forex (EURUSD=X)**
- [ ] Currency pair data loads
- [ ] No volume data (expected for forex)

**5. Error Handling**
- [ ] What happens with invalid ticker? (Test: "INVALID")
- [ ] What if Yahoo Finance is down?

---

## Troubleshooting Guide

### Issue 1: "Cannot read property 'result' of undefined"
**Cause:** Yahoo Finance blocked the request or ticker doesn't exist

**Fix:**
```javascript
// Add error handling in Code node
const response = $input.first().json;

if (!response.chart || !response.chart.result || response.chart.result.length === 0) {
  return [{
    json: {
      error: true,
      ticker: $('Set Test Tickers').item.json.tickers,
      message: 'No data returned - check ticker symbol or try again'
    }
  }];
}

// Rest of code...
```

### Issue 2: Rate Limiting
**Cause:** Too many requests too fast

**Fix:** Add delay between tickers
```javascript
// In Split Tickers node, add Loop node with 2-second delay
// Or reduce test tickers to 1-2 at a time
```

### Issue 3: CORS Error (if using n8n cloud)
**Cause:** n8n cloud blocking external requests

**Fix:** Use webhook proxy or self-host n8n

---

## Success Criteria

Before moving to Workflow 2, confirm:

- ✅ Yahoo Finance data loads reliably
- ✅ At least 3 asset classes work (stock, ETF, commodity OR forex)
- ✅ Indicators calculate correctly (manually verify RSI/EMA make sense)
- ✅ No errors in console
- ✅ Execution time < 5 seconds per ticker

---

## Next Steps After Success

Once this works, reply with:
1. **Which tickers worked?** (AAPL, SPY, etc.)
2. **Any errors?** (screenshot if possible)
3. **Data quality check:** Do the numbers look reasonable?

Then I'll give you **WORKFLOW 2: Universe Builder** which will:
- Scrape NASDAQ for full ticker list
- Categorize by asset class
- Store in a format ready for screening

---

## Quick Visual Guide

```
┌─────────────┐
│ Manual      │ ← Click here to start
│ Trigger     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Set Test    │ ← Edit tickers here
│ Tickers     │   (AAPL,SPY,GLD,CL=F,EURUSD=X)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Split       │ ← Splits into individual tickers
│ Tickers     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Fetch Yahoo │ ← Makes API call
│ Finance     │   (check for green checkmark)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Parse &     │ ← Click here to see output
│ Calculate   │   (Should show ticker data + indicators)
└─────────────┘
```

---

**Try this first workflow and let me know how it goes!** 

Once it's working, we'll build on this foundation step-by-step. This approach ensures we're building on solid ground rather than debugging a massive workflow later.