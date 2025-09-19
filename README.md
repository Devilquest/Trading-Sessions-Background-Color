# Trading Sessions Background Color

[![TradingView](https://img.shields.io/badge/TradingView-Indicator-blue?logo=tradingview&logoColor=white)](https://es.tradingview.com/script/Pmi5dzPc/)

A Pine Script indicator for TradingView that provides visual background coloring for major trading sessions (Asia, London, and USA).

Access the indicator directly on TradingView: [Trading Sessions Background Color](https://es.tradingview.com/script/Pmi5dzPc/)

![Trading Sessions Background Color Preview](https://i.imgur.com/WPIqnmW.png)

## Overview

This indicator highlights different trading sessions by applying customizable background colors to the chart, making it easier to identify active market hours and analyze price action during specific trading sessions.

## Features

- **Three Major Trading Sessions**: Asia, London, and USA sessions with default time ranges.
- **Customizable Colors**: Individual color selection for each trading session.
- **Timezone Adjustment**: Built-in UTC offset adjustment for local timezone compatibility.
- **Session Toggle**: Individual on/off controls for each trading session.
- **Intraday Focus**: Optimized for intraday timeframes only.

## Default Session Times

| Session | Default Time Range (UTC) | Default Color |
|---------|-------------------------|---------------|
| Asia    | 02:00 - 09:00          | Red (90% transparency) |
| London  | 09:00 - 15:00          | Green (90% transparency) |
| USA     | 15:00 - 23:00          | Blue (90% transparency) |

**Note**: All sessions are fully configurable - you can modify names, time ranges, and colors according to your specific trading requirements.

## Configuration Options

### Session Settings
Each trading session includes the following configurable parameters:
- **Show session**: Toggle to enable/disable the session.
- **Name**: Custom label for the session.
- **Session time**: Time range in HHMM-HHMM format.
- **Session color**: Background color with transparency control.

### Global Options
- **UTC Time Zone Adjustment**: Offset value (-12 to +14) to match your local timezone.

## Usage Instructions

1. Add the indicator to your TradingView chart.
2. Open the indicator settings.
3. Configure the desired trading sessions:
   - Enable/disable sessions as needed.
   - Adjust time ranges if necessary.
   - Customize colors for better visibility.
4. Set the UTC offset to match your local timezone.
5. Apply the settings.

## Timezone Configuration

The indicator uses a custom UTC offset system. To configure for your timezone:

**Examples:**
- **New York (EST)**: Set UTC offset to `-5` (or `-4` during DST).
- **London (GMT)**: Set UTC offset to `0` (or `+1` during BST).
- **Tokyo (JST)**: Set UTC offset to `+9`.
- **Sydney (AEST)**: Set UTC offset to `+10` (or `+11` during AEDT).

## Key Functionality

### Session Tracking
- **Real-time Detection**: Automatically identifies session start/end times.

### Visual Elements
- **Background Coloring**: Independent control for each session's background.

## Limitations

- **Intraday Only**: The indicator will display an error on daily, weekly, or monthly timeframes.
- **Session Overlap**: Multiple sessions may overlap, with colors layering based on the order of execution.
- **Maximum of three sessions**: Currently supports three configurable sessions.

---

**Note**: This indicator is designed for educational and analytical purposes. Always conduct your own research and risk management when trading.

<br>

------------
## :heart:Donations
**Donations are always greatly appreciated. Thank you for your support!**

<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>