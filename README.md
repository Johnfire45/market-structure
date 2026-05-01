# Confirmed Market Structure Indicator (Pine Script v6)

A robust and highly configurable TradingView indicator designed to map market structure with precision. This script avoids "repainting" issues by confirming structural points (HH, HL, LH, LL) only after valid pullbacks or breaks occur.

## Features
- **Automatic Structure Labeling**: Identifies Higher Highs (HH), Higher Lows (HL), Lower Highs (LH), and Lower Lows (LL).
- **Break of Structure (BOS)**: Confirms trend continuation when price closes beyond a previously confirmed structural high/low.
- **Change of Character (CHoCH)**: Detects potential trend reversals when price breaks the internal structure with consecutive closes.
- **Pullback Logic**: Includes a "Strict 2-Candle Pullback" mode to ensure structural points are only marked on significant price action.
- **Visual Customization**: Toggle labels, BOS/CHoCH lines, and pending levels. Fully customizable colors for bullish and bearish setups.

## How it Works
- **HH / LL**: Confirmed when a valid opposite pullback starts.
- **HL / LH**: Confirmed only when a Break of Structure (BOS) occurs.
- **CHoCH**: Requires two consecutive closes above/below confirmed levels to filter out noise.

## Usage
1. Copy the code from `MarketStructure.pine`.
2. Open TradingView.
3. Open the **Pine Editor** at the bottom.
4. Paste the code and click **Add to Chart**.

## License
MIT
