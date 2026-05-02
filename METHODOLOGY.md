# Claude Environmental Impact Calculator - Methodology

## Overview

This document outlines the data sources, assumptions, and calculation methods used in the Claude Environmental Impact Calculator.

## Energy Consumption

### Per-Token Energy Estimates

**Claude Sonnet (primary baseline)**
- 0.75 J/token (joules per token)
- Based on recent benchmarks (Epoch AI, 2025)
- Includes system overhead and PUE (Power Usage Effectiveness) factor
- Range: 0.4–1.2 J/token depending on context length and query complexity

**Claude Opus**
- Higher than Sonnet due to larger model size
- Estimated ~1.5–2.0 J/token
- Varies by infrastructure efficiency

**Claude Haiku**
- Lower energy consumption for simpler tasks
- Estimated ~0.3–0.5 J/token

**Sources:**
- Epoch AI benchmarks (2025)
- arXiv:2505.09598 - "How Hungry is AI? Benchmarking Energy, Water, and Carbon Footprint of LLM Inference"
- Simon Couch's analysis: https://simonpcouch.com/blog/2026-01-20-cc-impact/

### Energy Conversion

1 Joule = 0.000278 Wh (watt-hour)
1 kWh = 1,000 Wh

**Example:**
- 2,000 tokens × 0.75 J/token = 1,500 J
- 1,500 J ÷ 3,600 = 0.417 Wh

## Carbon Emissions

### Grid Carbon Intensity

**US Average Grid**
- ~90 g CO₂/kWh (cleaner due to renewable energy adoption)
- Updated from 2024–2025 data

**Global Average Grid**
- ~430 g CO₂/kWh (IEA 2025)
- Much higher in regions reliant on coal/gas

**Data Center Provider Variation**
- Google/AWS (US): ~50–100 g CO₂/kWh
- Microsoft Azure: ~70–110 g CO₂/kWh
- DeepSeek (China): ~600 g CO₂/kWh (dirtier grid mix)

Anthropic runs Claude on US hyperscaler infrastructure, so US grid intensity applies.

### Carbon Calculation

CO₂ (grams) = Energy (kWh) × Grid CO₂ Intensity (g CO₂/kWh)

**Example (2,000 tokens):**
- Energy: 0.417 Wh = 0.000417 kWh
- CO₂: 0.000417 × 90 = 0.0375 g CO₂

### Car Driving Equivalent

Typical sedan emissions: ~150 g CO₂/km
- Fuel efficiency: 6–8 L/100km
- Mix of city/highway driving

km = CO₂ (grams) ÷ 150

**Example:**
- 0.0375 g ÷ 150 = 0.00025 km = 0.25 meters

## Water Consumption

### Direct Water (Data Center Cooling)

**Water Usage Effectiveness (WUE)**
- Average data center: 1.9 L/kWh
- Range: 0.2–3.5 L/kWh depending on cooling method
  - Air-cooled: 0.2–0.5 L/kWh
  - Evaporative cooled: 1.5–3.0 L/kWh
  - Water-cooled: 2.0–3.5+ L/kWh

**Anthropic Infrastructure**
- Runs on Google Cloud/AWS (US data centers)
- Estimated WUE: ~1.9 L/kWh (conservative average)

### Indirect Water (Electricity Generation)

**Thermoelectric & Hydropower**
- 1.8–12 L/kWh depending on energy source
- Natural gas plants: ~0.5–2 L/kWh
- Coal plants: ~2–5 L/kWh
- Hydropower: High but variable (evaporation from reservoirs)

**Total Water Impact**
- On-site + off-site = 3.7–13.9 L/kWh

For calculator: Using 3.0 L/kWh as conservative middle estimate (1.9 + ~1.1 from electricity generation)

### Water Calculation

Water (liters) = Energy (kWh) × 3.0 L/kWh

**Example (0.417 Wh):**
- 0.000417 kWh × 3.0 = 0.00125 liters = 1.25 mL

### Water Equivalents

- Average US daily water use: 1,600 liters/day
- 1-second shower: ~9 liters
- One iPhone charge cooling: ~2–3 liters
- Average American toilet flush: ~6–8 liters

## Supply Chain & Mineral Impact

### GPU/Chip Manufacturing

**Per-GPU Embedded Carbon** (amortized across inference)
- NVIDIA H100: ~20–30 kg CO₂ embedded
- Inference volume: Billions of tokens per GPU per year
- Per-token amortized impact: ~0.0001–0.001 g CO₂ (negligible vs. direct inference)

**Rare Earth Elements for Hardware**
- GPUs require aluminum, copper, rare earths (for RF components)
- Rare earth mining generates ~2,000 metric tons waste per 1 metric ton usable material
- Per-token: ~0.001–0.01 g rare earth processing waste (order-of-magnitude estimate)

### Land Use Impact

**Direct:** Data center footprint (~100–500 m² per MW of compute)
**Indirect:** Mining operations for minerals and cooling water extraction
- Per token: Negligible (amortized across infrastructure)

### Supply Chain Calculation (Simplified)

Rare Earth Waste = Tokens × 0.000005 metric tons / token

**Rationale:**
- 1 GPU processes ~1 trillion tokens in its lifetime
- Embedded rare earth processing: ~5 metric tons waste per GPU
- 5 metric tons ÷ 1 trillion tokens = 5 × 10^-12 metric tons/token

## Limitations & Caveats

1. **Regional variation**: Water and carbon intensity depend heavily on data center location. US is cleaner than global average.

2. **Model variation**: Different Claude models (Sonnet vs. Opus) have different energy profiles. This calculator assumes Sonnet as baseline.

3. **Context length**: Longer contexts consume more energy. Estimates use "average" query length.

4. **Caching**: Anthropic's prompt caching reduces repeated computation. This is not factored into per-token estimates.

5. **Training impact**: Not included (one-time, amortized across all users over model lifetime).

6. **Hardware embodied carbon**: Minimal at inference scale; more significant at training and manufacturing scale.

7. **Temporal variation**: Grid carbon intensity changes hourly/seasonally. Calculator uses annual average.

## References

- **Energy benchmarks**: arXiv:2505.09598 (Jegham et al., 2025)
- **Water usage**: OECD data, https://blog.promptlayer.com/does-claude-use-a-lot-of-water/
- **Rare earth mining impact**: UN University Institute for Water, Environment and Health; The Conversation, "The race to mine critical minerals"
- **Grid carbon intensity**: IEA 2025, US EPA eGRID
- **Claude infrastructure**: Anthropic documentation, platform.claude.com

## Updates

- **2026-05-02**: Initial methodology based on 2025 benchmarks and latest research

---

**Question about assumptions?** Check the project README or create an issue.
