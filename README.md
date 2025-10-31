# Bjorgum RSI × Lean VuManChu Cipher B (RSIxLVMCB)

![Indicator Preview](https://www.tradingview.com/x/af8F1G38/)

### 🔗 TradingView Script

* **RSIxLVMCB (Lean Edition):** [https://www.tradingview.com/script/zbVtO9Zb-Bjorgum-RSI/](https://www.tradingview.com/script/zbVtO9Zb-Bjorgum-RSI/)
* **Original Cipher B (VuManChu):** [https://www.tradingview.com/script/Msm4SjwI-VuManChu-Cipher-B-Divergences/](https://www.tradingview.com/script/Msm4SjwI-VuManChu-Cipher-B-Divergences/)

---

## 📘 Overview

**Bjorgum RSI × Lean VuManChu Cipher B (RSIxLVMCB)** combines the **WaveTrend Oscillator** and **RSI momentum** visualization with enhanced **divergence detection**, **color-coded RSI gradients**, and **custom alert conditions** — all designed for clear and responsive trading signals.

This indicator fuses the **VuManChu Cipher B Divergence logic** with **Bjorgum’s adaptive RSI layer**, delivering a compact and flexible visual tool suitable for both fast and slow market analysis.

---

## ⚙️ Core Features

### 🌀 WaveTrend (WT)

* **Customizable Channel & Average Lengths**
* **Overbought/Oversold Levels (3-Tier)**
* **Hidden & Regular Divergence Detection**
* **Buy / Sell / Gold Signals**
* **Multi-level Divergence Color Coding**

### 💧 RSI Layer

* Adjustable RSI **source**, **length**, and **speed mode** (`Fast` or `Slow`)
* Three color schemes:

  * **Incremental Gradient**
  * **Heat Map**
  * **Tri-Color Transition**
* Configurable **Overbought**, **Oversold**, and **Midline** thresholds
* Optional **bar coloring** based on RSI zone

### 💵 MFI Integration

* Optional **Money Flow Index** display
* Adjustable **period**, **multiplier**, and **Y offset**
* Independent color logic for MFI > 0 and MFI < 0

---

## 🎨 Customization Options

| Category               | Key Inputs                                                          |
| ---------------------- | ------------------------------------------------------------------- |
| **WaveTrend Settings** | Channel & average lengths, divergence display toggles, OB/OS levels |
| **MFI Settings**       | Period, multiplier, Y position                                      |
| **RSI Internal**       | Source, RSI length                                                  |
| **RSI Speed Control**  | Choose between “Fast” and “Slow” modes                              |
| **Color Schemes**      | Incremental, Heat Map, Tri-Color                                    |
| **Horizontal Plots**   | Toggle OB/OS/Mid lines, set colors & transparency                   |
| **Fill Color**         | Fill between RSI and midline                                        |
| **Bar Color**          | Optional RSI-based bar coloring                                     |

---

## 🧭 Alerts

Pre-configured **TradingView alert conditions** for:

* WaveTrend Buy/Sell signals (standard & divergence)
* Golden Buy signals
* RSI crossovers (midline, OB/OS)
* RSI momentum shifts (momo up/down)

---

## 🧩 Technical Highlights

* **Multi-timeframe capable:** Uses `request.security()` for stable WT and MFI data.
* **Divergence logic:** Built from fractalized pattern recognition.
* **Performance optimized:** Efficient computation despite layered overlays.
* **Highly customizable:** Fine-tune color palettes, thresholds, and transparency.

---

## 📄 Credits

* **Original Base:** [VuManChu Cipher B Divergences](https://www.tradingview.com/script/Msm4SjwI-VuManChu-Cipher-B-Divergences/)
* **RSI Integration & Design:** Bjorgum (Lean adaptation)
* **Version:** Pine Script v6
