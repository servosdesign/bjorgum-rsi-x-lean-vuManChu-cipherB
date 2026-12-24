# Bjorgum RSI × Lean VuManChu Cipher B (RSIxLVMCB)

![WaveTrend RSI Divergence Confirmation on EURUSD, 15-minute standard candlesticks](./EURUSD-preview.png)

*EURUSD (OANDA), 15-minute chart, December 21-23, 2026. The oscillator pane shows both WaveTrend curves, color-coded RSI, candle-body pressure, divergence dots and closed-bar confirmation triangles.*

[View the open-source indicator on TradingView](https://www.tradingview.com/script/msQEqGT3-WaveTrend-RSI-Divergence-Confirmation/)

### Sources

* **Bjorgum RSI:** [https://www.tradingview.com/script/zbVtO9Zb-Bjorgum-RSI/](https://www.tradingview.com/script/zbVtO9Zb-Bjorgum-RSI/)
* **VuManChu Cipher B + Divergences:** [https://www.tradingview.com/script/Msm4SjwI-VuManChu-Cipher-B-Divergences/](https://www.tradingview.com/script/Msm4SjwI-VuManChu-Cipher-B-Divergences/)

---

## Overview

**WaveTrend RSI Divergence Confirmation**, formerly Bjorgum RSI × Lean VuManChu Cipher B (RSIxLVMCB), combines WaveTrend, color-coded RSI and candle-body pressure in one momentum pane.

The current version retains the original oscillator formulas and adds a closed-bar setup state: after a regular divergence, RSI and WaveTrend must agree within a configurable window before a confirmation marker is emitted. RSI is displayed on a centered scale using `2 * RSI - 100`.

See [the formatted TradingView publication description](PUBLICATION.txt) for calculation details, settings, limitations and author credits.

Published December 23, 2026. Categories: Momentum Indicator (MOM), Relative Strength Index (RSI), Oscillators. Tags: wavetrend, rsi, divergence, momentum, confirmation, oscillator.

---

## Why “Lean”

The “**Lean**” version of VuManChu Cipher B is a **streamlined build** — unnecessary or redundant components from the original Cipher B have been **removed or optimized**.

* Removed redundant same-timeframe requests
* **Cleaner visual output** with only essential signals
* **Easier customization** for RSI and divergence logic

In short, “Lean” means **only what I need**, as I use this daily.

---

## Core Features

### WaveTrend (WT)

* **Customizable Channel & Average Lengths**
* **Overbought/Oversold Levels (3-Tier)**
* **Hidden & Regular Divergence Detection**
* **Buy / Sell / Gold Signals**
* **Multi-level Divergence Color Coding**

### RSI Layer

* Adjustable RSI **source**, **length**, and **speed mode** (`Fast` or `Slow`)
* Three color schemes:

  * **Incremental Gradient**
  * **Heat Map**
  * **Tri-Color Transition**
* Configurable **Overbought**, **Oversold**, and **Midline** thresholds
* Optional **bar coloring** based on RSI zone

### Candle-Body Pressure

* Optional legacy MFI-style area, calculated from the signed candle body divided by its range (not a volume-based Money Flow Index)
* Adjustable **period**, **multiplier**, and **Y offset**
* Independent colors for positive and negative pressure

### Divergence Confirmation

* Five-bar pivots require two subsequent closed bars to confirm.
* By default, divergence markers appear on the confirmation bar. An optional earlier-pivot placement draws them two bars back without changing alert timing.
* Regular divergences start a pending setup. RSI relative to its midpoint and WT1 relative to WT2 must agree within eight subsequent bars by default.
* A teal or red triangle marks the first agreement. Pending setups expire or are replaced by newer divergences.

---

## Customization Options

| Category               | Key Inputs                                                          |
| ---------------------- | ------------------------------------------------------------------- |
| **WaveTrend Settings** | Channel & average lengths, divergence display toggles, OB/OS levels |
| **MFI Settings**       | Period, multiplier, Y position                                      |
| **RSI Internal**       | Source, RSI length                                                  |
| **RSI Speed Control**  | Choose between “Fast” and “Slow” modes                              |
| **Momentum Confirmation** | Toggle agreement markers, set the confirmation window and colors |
| **Color Schemes**      | Incremental, Heat Map, Tri-Color                                    |
| **Horizontal Plots**   | Toggle OB/OS/Mid lines, set colors & transparency                   |
| **Fill Color**         | Fill between RSI and midline                                        |
| **Bar Color**          | Optional RSI-based bar coloring                                     |

---

## Alerts

Pre-configured **TradingView alert conditions** for:

* WaveTrend Buy/Sell signals (standard & divergence)
* Golden Buy signals
* RSI crossovers (midline, OB/OS)
* RSI momentum shifts (momo up/down)
* Combined bullish/bearish RSI and WaveTrend confirmations

Alerts and discrete markers wait for bar closure; the oscillator curves can update on a live candle. These are descriptive conditions, not proven entry or exit rules. Calculations use the chart timeframe.
---

## Credits

* **Bjorgum RSI:** [https://www.tradingview.com/script/zbVtO9Zb-Bjorgum-RSI/](https://www.tradingview.com/script/zbVtO9Zb-Bjorgum-RSI/)
* **VuManChu Cipher B + Divergences:** [https://www.tradingview.com/script/Msm4SjwI-VuManChu-Cipher-B-Divergences/](https://www.tradingview.com/script/Msm4SjwI-VuManChu-Cipher-B-Divergences/)
* **Version:** Pine Script v6
* **License:** Mozilla Public License 2.0 (MPL-2.0)
