# US CPAP Cash-Pay Prices, Battery Runtime, Shipping Cutoffs & MCP Server

Open dataset and remote Model Context Protocol (MCP) server published by **[CPAPcompare.com](https://cpapcompare.com)** covering **118 verified OEM CPAP part numbers (MPNs)** across **7 brands** (ResMed, Philips Respironics DreamWear, Fisher & Paykel, React Health Luna G3/G3 X, Transcend Micro, Medistrom, and Zopec) and **9 authorized US online CPAP retailers** (**515 live offers**).

All prices, pack sizes, CPAP watt-draw curves, FAA carry-on battery limits, return policies, FDA prescription rules, and overnight shipping cutoffs are verified directly against primary retailer pages and official OEM documentation.

## Live Tools on CPAPcompare.com

- **CPAP Battery Runtime & FAA Flight Calculator**: [https://cpapcompare.com/cpap-battery-calculator](https://cpapcompare.com/cpap-battery-calculator) - Physics-verified runtime calculator across AirSense 11, AirSense 10, AirMini, DreamStation, Luna G3, and Transcend Micro with humidifier on/off, direct DC vs. AC inverter efficiency loss, official OEM DC converter MPNs (`39231`, `37297`, `38839`, `1099011`), and FAA 49 CFR 175.10 100 Wh / 160 Wh flight rules.
- **Away From Home / Travel Emergency Finder**: [https://cpapcompare.com/travel-emergency](https://cpapcompare.com/travel-emergency) - Match missing CPAP power bricks, hoses, cushions, water chambers, or AirMini packs against exact OEM MPNs, state exclusions, carrier holidays, and live overnight shipping cutoffs.
- **Pack-Normalized Repeat Supplies Calculator**: [https://cpapcompare.com/repeat-supplies](https://cpapcompare.com/repeat-supplies) - Exact total-quantity price comparison across 1-, 2-, 6-, 12-, and 50-packs.
- **US CPAP Return Policies & Fit Guarantees**: [https://cpapcompare.com/return-policies](https://cpapcompare.com/return-policies)
- **US CPAP Prescription Rules & $35 Online Renewals**: [https://cpapcompare.com/cpap-prescription](https://cpapcompare.com/cpap-prescription)
- **Cash-Pay vs. DME Insurance Calculator**: [https://cpapcompare.com/cash-pay-vs-insurance](https://cpapcompare.com/cash-pay-vs-insurance)

## Remote MCP Server (Zero Auth, JSON-RPC 2.0)

Endpoint: `https://cpapcompare.com/api/mcp`

```json
{
  "mcpServers": {
    "cpapcompare": {
      "url": "https://cpapcompare.com/api/mcp"
    }
  }
}
```

### Available MCP Tools (9)

1. `calculate_cpap_battery_runtime` - Physics-based battery runtime hours & FAA 49 CFR 175.10 compliance by machine, pressure (6-20 cmH2O), humidifier/heated-tube settings, DC vs. AC inverter efficiency, OEM DC converter MPN, and live non-RX US battery prices.
2. `find_urgent_cpap_part` - Travel emergency lookup: maps `(machine, missingPart, maskId, state, neededByDate)` to exact OEM MPNs, safe fallbacks, carrier holidays, state exclusions (ResMed eShop excludes AL, FL, KY, MT, ND, OH, TN), cheapest qualifying expedited shipping tier, and 7-day Amazon Hub Locker availability.
3. `compare_repeat_supply_quantity` - Exact unit-count comparison across pack sizes (1-, 2-, 6-, 12-, 50-packs) with shipping thresholds and return fees.
4. `compare_cpap_machines` - Live delivered US cash-pay prices across CPAP & travel CPAP machines.
5. `compare_cpap_masks` - Live delivered US cash-pay prices across complete CPAP masks and fit guarantees.
6. `lookup_resmed_mpn` - Exact OEM MPN lookup with box contents, RX status, and live dealer totals.
7. `compare_cpap_basket` - Multi-item basket delivered totals with shipping counted once per shop.
8. `lookup_hcpcs_code` - Official Medicare CMS HCPCS codes (E0601, A7030, A7034, A4604, etc.) and cash vs. DME rules.
9. `check_cpap_rx` - FDA 21 CFR 868.5905 prescription vs. zero-RX OTC rules, $35 online renewals, and HSAT benchmarks.

## Open JSON & CSV Data Files

| File | Live Endpoint | Description |
|---|---|---|
| `data/battery-specs.json` / `.csv` | [`/battery-specs.json`](https://cpapcompare.com/battery-specs.json) | Verified CPAP machine watt curves, official DC converter MPNs, 7 CPAP batteries, and FAA 100/160 Wh rules |
| `data/shipping-cutoffs.json` / `.csv` | [`/shipping-cutoffs.json`](https://cpapcompare.com/shipping-cutoffs.json) | Verified US retailer expedited cutoffs, fees, Saturday delivery, and state/RX exclusions |
| `data/us-cpap-offers-2026-12-30.json` | [`/offers.json`](https://cpapcompare.com/offers.json) | Live US cash-pay delivered prices across 118 OEM MPNs (515 live offers) |
| `data/return-policies.json` / `.csv` | [`/return-policies.json`](https://cpapcompare.com/return-policies.json) | Unopened return windows, restocking fees, and 30-day mask guarantees |
| `data/rx-rules.json` / `.csv` | [`/rx-rules.json`](https://cpapcompare.com/rx-rules.json) | FDA prescription vs. non-RX rules by part category |
| `data/hcpcs-codes.json` / `.csv` | [`/openapi.json`](https://cpapcompare.com/openapi.json) | Medicare HCPCS reimbursement codes mapped to OEM MPNs |

## License

Data files are released under **CC BY 4.0** with attribution to [CPAPcompare.com](https://cpapcompare.com).
