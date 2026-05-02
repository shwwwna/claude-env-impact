# Claude Environmental Impact Calculator

Convert your Claude token usage into comprehensive environmental impact metrics: energy (kWh, phone charges, car km), water consumption, carbon emissions, and supply chain impact (rare earth minerals, land use).

## Features

- **Token to Impact Conversion**: Input your token count and see multiple environmental equivalents
- **Multi-category Impact**: Energy, water, carbon, and supply chain impacts in one place
- **Familiar Analogies**: Results shown in relatable terms (km driven, phone charges, household energy %)
- **Tutorial Integration**: Step-by-step guides to find your actual token usage
- **Links to Existing Tools**: Directory of related calculators and trackers

## How to Find Your Token Usage

### Claude.ai Web/Mobile
1. Check your Claude.ai account settings (if token counts are exposed)
2. For API users: use Anthropic's token counting endpoint
3. Estimated: ~100-300 tokens per chat exchange on average

### Claude Code
1. **Real-time display**: Token count shows next to each prompt response
2. **ccusage CLI**: Analyze local logs with [ccusage.com](https://ccusage.com/guide/)
   ```bash
   bunx ccusage
   ```
3. **Claude Carbon Tracker VS Code Extension**: Real-time monitoring

### Export Your Data
- Claude Code stores session data in `~/.config/claude/projects/` (v1.0.30+) or `~/.claude/projects/` (legacy)
- Use ccusage to aggregate and analyze your token consumption

## Related Tools & Resources

### Environmental Impact Calculators
- **AI Impact Calculator**: https://aiimpactcalculator.com/
  - Supports ChatGPT, Claude, image generators
  - Habit-based or token-based estimation
  
- **Claude Carbon**: https://github.com/metztim/claude-carbon
  - Monitors Claude Code usage
  - Translates to energy equivalents (phone charges, household energy %)

### Usage Tracking Tools
- **ccusage**: https://ccusage.com/guide/
  - CLI tool for Claude Code usage analysis
  - Cost calculation and burn rate tracking
  
- **Claude Carbon Tracker (VS Code Extension)**
  - Real-time monitoring of carbon emissions
  - Visual status bar integration

### Research & Context
- Anthropic Token Counting Docs: https://platform.claude.com/docs/en/build-with-claude/token-counting
- Energy/Water Benchmarks: https://arxiv.org/html/2505.09598v1 (peer-reviewed study)
- Individual User Impact Analysis: https://simonpcouch.com/blog/2026-01-20-cc-impact/

## Project Structure

```
claude-env-impact/
├── index.html                 # Main calculator interface
├── README.md                  # This file
├── METHODOLOGY.md             # Detailed assumptions & calculations
├── src/
│   ├── calculator.js          # Core impact calculation logic
│   ├── ui.js                  # UI rendering & interaction
│   └── tutorial.js            # Token-finding tutorial logic
└── assets/
    ├── styles.css             # Styling
    └── data/
        └── benchmarks.json    # Energy/water/carbon coefficients
```

## Data Sources & Assumptions

### Energy
- **Claude Sonnet**: 0.75 J/token (average inference)
- **Claude Opus**: Higher (varies by model version)
- **Grid mix**: Assumes US grid CO₂ intensity (~90 g CO₂/kWh)

### Water
- **WUE (Water Usage Effectiveness)**: 1.9 L/kWh average data center
- **Off-site water** (for electricity generation): 1.8–12 L/kWh depending on grid mix
- Note: Actual impact varies significantly by data center location & cooling method

### Carbon
- **Direct (from energy)**: kWh × grid CO₂ intensity
- **Indirect (supply chain)**: Minimal per query; significant at infrastructure level

### Supply Chain / Land Use
- **Rare earth mining**: Up to 2,000 metric tons waste per 1 metric ton usable material
- **GPU manufacturing**: Embedded carbon in hardware (amortized across inference volume)
- **Mining impact**: Habitat loss, water contamination, rare earth extraction

## Methodology Notes

- **Per-token estimates** are benchmarks and vary by model, infrastructure, and usage pattern
- **Grid carbon intensity** differs by region; US average ~90 g/kWh (cleaner than global average of ~430 g/kWh)
- **Water usage** depends heavily on data center location and cooling infrastructure
- **Training impact** excluded from this calculator (one-time event, amortized across all users)
- Results are **order-of-magnitude estimates**, not precise measurements

See [METHODOLOGY.md](./METHODOLOGY.md) for detailed assumptions.

## Getting Started

### Web Version
Open `index.html` in your browser and enter your token count.

### Development
```bash
npm install
npm run dev
```

## License

MIT
