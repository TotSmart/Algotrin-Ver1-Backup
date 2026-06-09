# ATR-BB Data Processor with OBV Divergence Analysis

A system to process ticker data and calculate ATR-BB (Average True Range - Bollinger Bands) indicators and OBV (On-Balance Volume) divergence analysis for both daily and weekly timeframes.

## 🚀 Quick Start

```bash
python3 run_atr_bb_final.py
```

*This script coordinates MCP calls through the assistant for real-time data processing*

## 📊 What It Does

- **Reads tickers** from Google Sheets Column A
- **Fetches real-time price data** for each ticker using TradingView MCP
- **Calculates ATR-BB indicators** for daily and weekly timeframes
- **Calculates OBV divergence analysis** for daily and weekly timeframes
- **Updates Google Sheets** with calculated data in columns B-K
- **Processes all tickers automatically**
- **Robust exchange mapping and retry logic**
- **Batch processing to avoid rate limits**

## 📋 Data Structure

### Restructured Output (Columns B-K)
- **B**: Exchange (NASDAQ, NYSE, etc.)
- **C**: Date (YYYY-MM-DD)
- **D**: Timestamp (HH:MM:SS)
- **E**: Price (Current Price)
- **F**: Daily ATR Upper (Bollinger Bands Upper)
- **G**: Daily ATR Lower (Bollinger Bands Lower)
- **H**: Daily OBV Divergence (No Divergence, Bullish, Bearish, Hidden Bullish, Hidden Bearish)
- **I**: Weekly ATR Upper (Bollinger Bands Upper)
- **J**: Weekly ATR Lower (Bollinger Bands Lower)
- **K**: Weekly OBV Divergence (No Divergence, Bullish, Bearish, Hidden Bullish, Hidden Bearish)

## ⚙️ Configuration

- **Spreadsheet ID**: `1ZgT4F7bQGfgKeUmnJp19TAa21lBMJsdeCzT2yGamqw4`
- **Sheet Name**: `Sheet1`
- **ATR-BB Parameters**: Defined in `config.json`

## 🎯 Features

- ✅ Processes all tickers automatically
- ✅ Dual analysis types (ATR-BB + OBV Divergence)
- ✅ Dual timeframe analysis (Daily + Weekly)
- ✅ Robust exchange mapping and retry logic
- ✅ Batch processing to avoid rate limits
- ✅ Single command execution
- ✅ No manual confirmations required

## 📁 Files

- `run_atr_bb_final.py` - Main processing script (Final production implementation)
- `config.json` - Dynamic configuration (No hardcoded data)
- `atr_bb_data.json` - Processed data backup
- `tickers_from_sheet.txt` - Ticker list backup
- `backups/` - Backup data directory

## 🔧 Analysis Parameters

### ATR-BB Parameters
```json
{
  "bblenght": 55,
  "bbstdev": 0.3,
  "lena": 20,
  "mult": 0.6,
  "gamma": 0.87
}
```

### OBV Divergence Parameters
```json
{
  "pivot_lookback_left": 5,
  "pivot_lookback_right": 5,
  "range_upper": 60,
  "range_lower": 5,
  "min_data_points": 20
}
```

## 📈 Supported Tickers

55+ tickers including: META, AAPL, TSLA, GOOGL, MSFT, NVDA, AMZN, NFLX, CRM, ADBE, PYPL, INTC, AMD, QCOM, AVGO, TXN, CSCO, PLTR, MSTR, ARM, RGTI, TEAM, UBER, CRWD, INTU, NET, DDOG, HUBS, CVNA, MNDY, BASE, MELI, FICO, CSGP, IBM, ELV, SPGI, RELX, TWLO, LDOS, EFX, GWRE, and more.

## 🔧 Technical Features

- **MCP Integration**: Coordinates real-time API calls through assistant
- **Exchange Mapping**: Intelligent exchange selection based on successful API calls
- **Retry Logic**: Exponential backoff with jitter for rate limiting
- **Batch Processing**: Efficient processing in configurable batches
- **Error Handling**: Comprehensive error handling with specific API error detection
- **Progress Tracking**: Real-time progress updates during processing
- **Learning Integration**: Incorporates all learnings from MCP testing

---

**Ready to run!** Just execute `python3 run_atr_bb_final.py` to process all tickers and update your Google Sheet.
