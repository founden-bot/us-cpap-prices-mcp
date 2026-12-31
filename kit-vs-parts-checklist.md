# AirSense 11 & 10 Replacement Kit vs. Individual Parts Checklist

Published by [CPAPcompare.com](https://cpapcompare.com/kit-vs-parts?utm_source=github&utm_medium=organic&utm_campaign=kit_vs_parts).

Before buying a bundled ResMed AirSense 11 or AirSense 10 replacement supply kit, match the exact 5-digit US OEM part numbers and check off spares you already own.

## Exact OEM Part Numbers (6-Filter Standard Heated-Tube Kit)

| Kit Component | AirSense 11 MPN | AirSense 10 MPN | Notes |
|---|---:|---:|---|
| ClimateLineAir Heated Tube | `39102` | `37298` | Not interchangeable between 11 and 10 |
| HumidAir Standard Water Tub | `39100` | `37299` | Standard tub (cleanable tub is a separate SKU) |
| Standard Disposable Filters (2-pack) | `39301` (x3 = 6) | `36851` (x3 = 6) | Single pack: `39300` / `36850`; 12-pack: `39302` / `36852` |

## Live Verified Delivered US Totals (Dec 31, 2026)

Contiguous US ground shipping included before tax. One-time purchase prices only (no automatic refill enrollment).

| Order Scenario | Easy CPAP Supplies Kit | Lowest Single-Store Loose Parts (CPAPX / Direct Home Medical) | Difference |
|---|---:|---:|---|
| Full 6-filter kit (tube + tub + 6 filters) | $100.00 | $99.00 ($46 + $29 + 3 x $8, free shipping) | Loose parts save $1.00 |
| Already own water tub (tube + 6 filters) | $100.00 | $70.00 ($46 + 3 x $8, free shipping) | Loose parts save $30.00 |
| Already own water tub + 2 spare filters (tube + 4 filters) | $100.00 | $62.00 ($46 + 2 x $8, free shipping) | Loose parts save $38.00 |
| Only need 4 filters (own tube + tub + 2 spare filters) | $100.00 | $16.00 + checkout shipping (CPAPX) or $23.00 delivered (ResMed eShop) | Loose parts save $77.00 |

## Shipping Threshold & State Exclusion Checks

- **Free-shipping cliff**: CPAPX, Direct Home Medical, and 1800CPAP ship free above **$49.00**. Dropping below $49 triggers checkout shipping.
- **ResMed eShop (US)**: Flat $5.00 shipping up to $50.00, free above $50.00, but does **not** deliver to **AL, FL, KY, MT, ND, OH, or TN**, or PO boxes.
- **No prescription required**: Individual replacement heated tubes, water tubs, and disposable filters are non-RX US supplies.

## Live MCP Tool (`compare_cpap_replacement_kit`)

Endpoint: `https://cpapcompare.com/api/mcp` (JSON-RPC 2.0, zero auth)

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "compare_cpap_replacement_kit",
    "arguments": {
      "machine": "11",
      "haveHeatedTube": false,
      "haveStandardTub": true,
      "spareFilters": 2,
      "excludeResmedStore": false
    }
  }
}
```

Interactive comparison: [https://cpapcompare.com/kit-vs-parts](https://cpapcompare.com/kit-vs-parts?utm_source=github&utm_medium=organic&utm_campaign=kit_vs_parts)
Consumer guide: [https://cpapcompare.com/blog/airsense-11-10-replacement-kit-vs-individual-parts-guide](https://cpapcompare.com/blog/airsense-11-10-replacement-kit-vs-individual-parts-guide?utm_source=github&utm_medium=organic&utm_campaign=kit_vs_parts)
