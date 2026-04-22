# AlphaEdge Chain DNA (High-Transparency)
- **Bot 1 & 2**: Raw fetching and filtering.
- **Bot 3 (Analyst)**: MUST extract and pass:
    - `current_profit`, `prev_profit`, `accel_ratio`.
    - `order_headline` and `order_value`.
    - `bid_ask_spread_pct` and `volume_multiplier`.
- **Bot 4 (Messenger)**: ALERT MUST follow this template:
    "🚀 **Trade Alert: [Ticker]**
    📈 **Growth**: [Prev]% -> [Curr]% (Accel: [X]x)
    📦 **Order**: [Headline]
    📊 **Market**: Spread [Y]% | Vol Spike [Z]x
    🔗 **Source**: [Link to NSE/BSE PDF]"