# US CPAP Cash-Pay Prices, Overnight Shipping Cutoffs & MCP Server

Open dataset and remote Model Context Protocol (MCP) server published by **[CPAPcompare.com](https://cpapcompare.com)** covering **111 verified OEM CPAP part numbers (MPNs)** across **5 brands** (ResMed, Philips Respironics DreamWear, Fisher & Paykel, React Health Luna G3/G3 X, and Transcend Micro) and **9 authorized US online CPAP retailers**.

All prices, pack sizes, return policies, FDA prescription rules, and overnight shipping cutoffs are verified directly against primary retailer pages and official OEM documentation.

## Live Tools on CPAPcompare.com

- **Away From Home / Travel Emergency Finder**: [https://cpapcompare.com/travel-emergency](https://cpapcompare.com/travel-emergency) - Match missing CPAP power supplies, tubing, cushions, water chambers, or AirMini HumidX packs against exact OEM MPNs, safe emergency fallbacks, US state shipping exclusions, carrier holidays, and verified same-day overnight cutoffs.
- **Pack-Normalized Repeat Supplies Calculator**: [https://cpapcompare.com/repeat-supplies](https://cpapcompare.com/repeat-supplies) - Compare exact total quantities across 1-, 2-, 6-, 12-, and 50-packs for cushions, filters, and HumidX cartridges.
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

### Available MCP Tools (8)

1. `find_urgent_cpap_part` - Travel emergency lookup: maps `(machine, missingPart, maskId, state, neededByDate)` to exact compatible OEM MPNs, safe emergency fallbacks (e.g. SlimLine `36810` for heated hoses, non-RX cushion+headgear for forgotten masks), US carrier holiday warnings, state exclusions (ResMed eShop excludes AL, FL, KY, MT, ND, OH, TN; AK/HI overnight limits), cheapest qualifying expedited shipping tier, and 7-day Amazon Hub Locker availability.
2. `compare_repeat_supply_quantity` - Exact unit-count comparison across pack sizes (1-, 2-, 6-, 12-, 50-packs) with shipping thresholds and return fees.
3. `compare_cpap_prices` - Delivered US cash-pay prices by OEM MPN or query across authorized US shops.
4. `calculate_cpap_basket` - Multi-item basket delivered totals with shipping thresholds.
5. `compare_cpap_cash_vs_dme` - Cash-pay + HSA/FSA vs. 10-13 month DME rental deductible math.
6. `check_cpap_hcpcs` - Official Medicare HCPCS codes (E0601, A7030, A7034, A4604, etc.) and cash vs. DME billing rules.
7. `check_cpap_rx` - FDA Class II prescription requirements by part category and exact MPN.
8. `check_cpap_return_policy` - Verified unopened return windows, restocking fees, and opened mask fit guarantees by retailer and category.

## Verified US CPAP Overnight Shipping Cutoffs (2026-12-30)

| US Retailer | Same-Day Cutoff | Overnight / 2-Day Fee | Key State / RX Rules |
|---|---|---|---|
| **1800CPAP** | 3:30 PM ET Mon-Fri (latest East Coast) | Carrier-calculated | RX must be verified before 3:30 PM ET; AK/HI excluded from continental overnight |
| **The CPAP Shop** | 3:00 PM ET Mon-Fri | Carrier-calculated | RX orders hold until verification finishes |
| **Lofta** | 12:00 PM PT (3:00 PM ET) Mon-Fri | $25 Overnight / $15 2-Day / $50 Saturday | Excludes AK, HI, PO boxes from expedited; RX verified first |
| **CPAPX** | 2:00 PM ET Mon-Fri (express) | Carrier-calculated (incl. UPS Saturday) | In-stock RX orders ship same day once verified |
| **Direct Home Medical** | 2:00 PM ET Mon-Fri (express) | Carrier-calculated | RX orders hold until verification completes |
| **CPAPSupplies.com** | 2:00 PM ET Mon-Fri (non-RX only) | $49.95 Overnight / $39.95 2-Day | **Excludes prescription items** from expedited shipping |
| **ResMed eShop (US)** | No published cutoff (automated) | $40 Priority Express (1-2d) / $15 Express | **Does NOT deliver to AL, FL, KY, MT, ND, OH, TN** or PO boxes |
| **MFI Medical** | No published cutoff | Carrier-calculated | Expedited reduces transit time only, not warehouse handling |
| **GreaterMedical.com** | No published overnight cutoff | Standard partner fulfillment | Best for planned trips / 4+ day buffers |

## Open JSON & CSV Data Files

| File | Live Endpoint | Description |
|---|---|---|
| `data/shipping-cutoffs.json` / `.csv` | [`/shipping-cutoffs.json`](https://cpapcompare.com/shipping-cutoffs.json) | Verified US retailer expedited cutoffs, fees, Saturday delivery, and state/RX exclusions |
| `data/us-cpap-offers-2026-12-30.json` | [`/offers.json`](https://cpapcompare.com/offers.json) | Live US cash-pay delivered prices across 111 OEM MPNs |
| `data/return-policies.json` / `.csv` | [`/return-policies.json`](https://cpapcompare.com/return-policies.json) | Unopened return windows, restocking fees, and 30-day mask guarantees |
| `data/rx-rules.json` / `.csv` | [`/rx-rules.json`](https://cpapcompare.com/rx-rules.json) | FDA prescription vs. non-RX rules by part category |
| `data/hcpcs-codes.json` / `.csv` | [`/openapi.json`](https://cpapcompare.com/openapi.json) | Medicare HCPCS reimbursement codes mapped to OEM MPNs |

## License

Data files are released under **CC BY 4.0** with attribution to [CPAPcompare.com](https://cpapcompare.com).
