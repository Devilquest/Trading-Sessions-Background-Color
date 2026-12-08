<div align="center">

# Trading Sessions Background Color

**Deprecated TradingView Pine Script v6 indicator for highlighting Asia, London, and USA trading session backgrounds.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#changelog)
[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-f59e0b.svg)](LICENSE)
![Status](https://img.shields.io/badge/Status-Deprecated-ef4444.svg)
[![TradingView](https://img.shields.io/badge/TradingView-Script-2962ff.svg)](https://www.tradingview.com/script/Pmi5dzPc/)

**[Open on TradingView](https://www.tradingview.com/script/Pmi5dzPc/)**

</div>

---

> [!WARNING]
> **Deprecated**: This indicator has been superseded by **[Trading Sessions with High/Low Levels](https://github.com/Devilquest/Trading-Sessions-with-HighLow-Levels)** ([TradingView](https://www.tradingview.com/script/igvcri4n-Trading-Sessions-with-High-Low-Levels/)). The newer version includes all session background coloring features along with dynamic High/Low level lines, price labels, historical session display, and current-day filtering.

---

## Table of Contents
- [About the Project](#about-the-project)
- [Default Session Times](#default-session-times)
- [Architecture & Technologies](#architecture-and-technologies)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

**Trading Sessions Background Color** is an earlier TradingView Pine Script v6 indicator that applies customizable background shading to intraday charts during active Asia, London, and USA trading sessions, with a configurable UTC offset (`-12` to `+14`).

![Trading Sessions Background Color Preview](images/preview.png)

For active use and ongoing features, migrate to [Trading Sessions with High/Low Levels](https://github.com/Devilquest/Trading-Sessions-with-HighLow-Levels).

> [!NOTE]
> This indicator operates on intraday timeframes only and is intended for educational and analytical purposes.

---

## Default Session Times

| Session | Default Time Range (UTC) | Default Background Color |
| :--- | :--- | :--- |
| **Asia** | `02:00 - 09:00` | Red (90% transparency) |
| **London** | `09:00 - 15:00` | Green (90% transparency) |
| **USA** | `15:00 - 23:00` | Blue (90% transparency) |

Each session supports toggling visibility, renaming, adjusting the `HHMM-HHMM` range, and changing the background color.

---

## Architecture & Technologies <a id="architecture-and-technologies"></a>

### Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Indicator Script** | Pine Script v6 | Intraday session detection and `bgcolor` chart shading on TradingView. |

### Project Structure

```text
.
├── images/
│   └── preview.png                         Indicator chart preview
└── TradingSessionsBackgroundColor.pine     Pine Script v6 indicator source
```

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[Trading Sessions with High/Low Levels](https://github.com/Devilquest/Trading-Sessions-with-HighLow-Levels)**: Active successor adding High/Low level lines, price labels, historical session controls, and current-day filtering.

---

## Changelog

### [1.0.0]
- **Added**: Initial release.
  - **Session background shading**: Configurable background highlighting for Asia, London, and USA sessions.
  - **UTC timezone offset**: Configurable offset from `-12` to `+14` for intraday timeframes.

---

## License
This project is licensed under the [Mozilla Public License 2.0](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
