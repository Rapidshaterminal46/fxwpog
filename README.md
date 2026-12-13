> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# skill-futures-cta-alpha

**简体中文** | [English](README.en.md)

A commodity futures CTA factor library, built as the futures counterpart to the equity-side `skill-factor-alpha191-alpha101`. It takes Pandadata futures data as input and outputs a structured **date × variety × factor** panel that `factor-evaluate` / `ic-analysis` / `backtest` can consume directly.

> 📖 **See [USAGE.md](USAGE.md) for the full guide** — installation, the two data paths, the four pipeline steps, input panel format, common scenarios, and signals verified to work in practice (which factors can actually be traded).

- **Fills the biggest gap in the ecosystem**: **10** factor libraries on the equity side, **0** on the futures side.
- **Complements `skill-futures-deepview-analyst`**: deepview uses the same data to produce **human-readable research reports**; this library produces a **structured factor panel**. Same data, different outputs, different downstream consumers (see "Division of labor with deepview-analyst" in SKILL.md).
- **Computes factors only — no research calls, strategies, or timing** — reports go to deepview, strategies go to ssquant.

## Structure

```
SKILL.md                       # Direction/positioning + workflow + division of labor with deepview
references/
  factor-catalog.md            # 22 factors: formulas + data interfaces + directional hypotheses ⭐
  data-map.md                  # Panel columns → Pandadata futures interface routing
  continuous-contract.md       # Continuous contracts + roll return methodology
  output-schema.md             # Factor panel fields + validation contract
scripts/
  fetch_futures_panel.py       # Assemble the factor input panel from Pandadata (requires pandadata-api)
  build_continuous.py          # Back-adjusted continuous contracts + roll_return (pure pandas, offline-testable)
  compute_factors.py           # Factor engine (pure pandas, offline-testable) ⭐
  validate_factors.py          # Factor panel validator
  ic_check.py                  # Factor IC self-check (L2→L3 evidence; full attribution goes to skill-ic-analysis)
references/l3-evidence-ic.md   # Real IC test results: Chinese commodities are reversal markets, priors overturned ⭐
```

## Factor families (22 factors, 7 families)

| Family | Factors | Prior |
|---|---|---|
| A Time-series momentum | tsmom_252/252_21/63, breakout_55, ema_xover_20_100 | ★★★ |
| B Cross-sectional momentum | xsmom_252_21, xsmom_63 | ★★ |
| C Carry / roll | carry_ann, roll_return_63, basis_mom_20, vol_scaled_carry | ★★★ |
| D Term structure | ts_slope, ts_curvature | ★★ |
| E Positioning / sentiment | oi_price_confirm_20, broker_net_chg_5, ls_ratio_z, virtual_ratio_chg | ★ |
| F Inventory / warehouse receipts | inventory_mom_20, receipt_mom_20, spot_profit_z | ★★ |
| G Volatility / reversal | lowvol, st_reversal_5 | ★★ |

## Quick start

```bash
pip install pandas numpy pyarrow

# 1) Build continuous contracts (or use your own main/continuous price panel directly)
python scripts/build_continuous.py --contracts contracts.parquet --out cont.parquet

# 2) Assemble the factor input panel (requires pandadata-api; or supply your own panel.parquet)
python scripts/fetch_futures_panel.py --varieties RB M CU --start 20220101 --end 20241231 --out panel.parquet

# 3) Compute the factor panel
python scripts/compute_factors.py --panel panel.parquet --out factors/all.parquet

# 4) Validate, then hand off downstream
python scripts/validate_factors.py factors/all.parquet
# -> factor-evaluate / ic-analysis / backtest
```

## Disclaimer

> This factor library is provided for quantitative research reference only. The directional hypotheses for the factors must be verified empirically and do not constitute any investment advice.

## License

GPL-3.0-only

---

## 📜 License

Copyright (C) 2026 the QuantSkills contributors.

This program is free software: you can redistribute it and/or modify it under the
terms of the GNU General Public License as published by the Free Software Foundation,
either version 3 of the License, or (at your option) any later version. This program is
distributed WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY
or FITNESS FOR A PARTICULAR PURPOSE. See [LICENSE](LICENSE) for details.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
