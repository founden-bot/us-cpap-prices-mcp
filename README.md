# US CPAP Prices Dataset & Free Read-Only MCP Server (CPAPcompare.com)

Open, CC-BY-4.0 dataset and read-only **Model Context Protocol (MCP)** server for live US cash-pay CPAP machine, complete mask, and OEM replacement-part prices across **8 authorized US CPAP retailers**.

Maintained by [CPAPcompare.com](https://cpapcompare.com/?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp).

## Dataset Snapshot (2026-12-30)

- **81 official OEM US MPNs** across **5 manufacturers**: ResMed (AirSense 11, AirSense 10, AirMini, AirFit, AirTouch), Philips Respironics (DreamWear Nasal, Full Face, Silicone Pillows + modular cushions/frames/headgear), Fisher & Paykel (Solo, Evora Full, Vitera, SleepStyle), React Health (Luna G3 / G3 X G4600 + heated tubing/chambers/filters), and Transcend Micro (506001).
- **385 live verified offers (368 in stock)** across 8 US shops: 1800CPAP, CPAPSupplies.com, CPAPX, Direct Home Medical, Lofta, MFI Medical, ResMed Direct, and The CPAP Shop.
- Every record matches strictly by official OEM manufacturer part number (MPN) with FDA prescription status, box contents, and US shipping thresholds.

## Jan 1, 2027 Cash-Pay Machine Benchmarks (100% HSA/FSA Eligible)

| Model | OEM MPN | Lowest US Cash Price | Key Box Detail | Live Comparison |
| :--- | :--- | :--- | :--- | :--- |
| ResMed AirSense 11 AutoSet | 39000 | $849.95 | HumidAir 11 included; ClimateLineAir 11 (39102) $44.95 | [AirSense 11 vs. Luna G3](https://cpapcompare.com/compare/luna-g3-vs-airsense-11?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| ResMed AirSense 10 AutoSet | 37208 | $839.95 | HumidAir + standard tube included | [AirSense 11 vs. 10](https://cpapcompare.com/compare/airsense-11-vs-airsense-10?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| React Health G3 X Auto-CPAP | G4600 | $873.00 | Heated tube (LG3HT, $35.59 repl.) included in box | [Luna G3 vs. AirSense 11](https://cpapcompare.com/compare/luna-g3-vs-airsense-11?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Transcend Micro Travel CPAP | 506001 | $649.99 | 0.48 lb, fits any standard 22mm mask | [AirMini vs. Transcend Micro](https://cpapcompare.com/compare/airmini-vs-transcend-micro?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| ResMed AirMini AutoSet | 38113 | $917.95 | 0.66 lb, waterless HumidX (needs $56-$62 setup pack) | [AirMini Travel & Power](https://cpapcompare.com/cpap-travel-and-power?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |

## Live Machine-Readable Endpoints (Free, No Auth)

| Resource | URL |
|---|---|
| MCP Server (JSON-RPC 2.0) | `https://cpapcompare.com/api/mcp` |
| Live Offers Dataset JSON | `https://cpapcompare.com/offers.json` |
| OpenAPI 3.1 Spec | `https://cpapcompare.com/openapi.json` |
| A2A Agent Card | `https://cpapcompare.com/.well-known/agent-card.json` |
| llms.txt / llms-full.txt | `https://cpapcompare.com/llms.txt` |

## MCP Tools Available

1. `compare_cpap_machines` - Live US cash-pay totals for ResMed AirSense 11 (39000), AirSense 10 (37208), AirMini (38113), React Health G3 X (G4600), and Transcend Micro (506001).
2. `compare_cpap_masks` - Live US prices for 18 ResMed, Philips Respironics DreamWear, and Fisher & Paykel complete mask systems.
3. `lookup_resmed_mpn` - Box contents, compatibility, FDA RX rules, and live shop offers for any of the 81 verified OEM MPNs across all 5 brands.
4. `compare_cpap_basket` - Computes single-shop delivered order totals (shipping counted once per shop) vs. 2-shop split savings.

## Interactive US Cash-Pay Comparisons & Tools

- [All Side-by-Side CPAP Comparisons](https://cpapcompare.com/compare?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [Cash-Pay vs. Insurance DME Calculator](https://cpapcompare.com/cash-pay-vs-insurance?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [HSA & FSA CPAP Eligibility Guide](https://cpapcompare.com/hsa-fsa-cpap?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [AirFit N30i vs. Philips DreamWear Nasal](https://cpapcompare.com/compare/airfit-n30i-vs-dreamwear-nasal?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [No-Prescription CPAP Supplies (FDA Rules)](https://cpapcompare.com/no-prescription-cpap-supplies?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [CPAP Replacement Schedule](https://cpapcompare.com/replacement-schedule?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)

## License

Data files under `data/` are released under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to CPAPcompare.com.

## Medicare CMS CPAP HCPCS Billing Code Map (Jan 1 Deductible Reset)

- Interactive DME Bill Checker: https://cpapcompare.com/hcpcs-codes?utm_source=github&utm_medium=readme&utm_campaign=jan1-hcpcs
- Machine-readable HCPCS datasets: [`data/hcpcs-codes.json`](data/hcpcs-codes.json) and [`data/hcpcs-codes.csv`](data/hcpcs-codes.csv) (13 Medicare LCD L33718 codes `E0601`, `A7030`-`A7046`, `A4604` mapped to 73 verified OEM MPNs with CMS replacement limits, FDA prescription status, and live US cash-pay lows).
- MCP tool: call `lookup_hcpcs_code` on `https://cpapcompare.com/api/mcp` with any code (e.g. `{"code": "A4604"}` or `{"code": "all"}`).


## Verified US CPAP Return Policies & Restocking Fees (10 Sellers)

Before choosing a seller on price alone, compare unopened restocking fees and complete-mask fit guarantees across all 10 listed US sellers in `data/return-policies.json`, `data/return-policies.csv`, or live at [cpapcompare.com/return-policies](https://cpapcompare.com/return-policies?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) and [cpapcompare.com/return-policies.json](https://cpapcompare.com/return-policies.json).

| US Seller | Unopened Window | Unopened Restocking Fee | Opened Replacement Parts | Complete Mask Fit Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| MFI Medical | 30 days (delivery) | 0% (free return shipping) | Non-returnable once opened | No opened fit guarantee |
| Lofta | 60 nights (delivery) | 0% (label deducted) | 60-night store credit or -15% refund (power excluded) | 60-night mask exchange |
| The CPAP Shop | 75 nights (ship) | 0% | Explicitly non-returnable once opened | 75-night mask fit exchange |
| CPAPSupplies.com | 30 days (purchase) | 0% | Non-returnable for refund (select mask swaps) | 30-day free mask exchange |
| ResMed eShop (US) | 30 days (delivery) | 0% | Non-returnable once opened | 30-day full-mask exchange only |
| 1800CPAP | 45 days (delivery) | 5% (waived on exchange) | Non-returnable once opened | 30-day credit on select masks |
| Direct Home Medical | 30 days (purchase) | 10% (waived for store credit) | Non-returnable once opened | DirectPromise (store credit) |
| CPAPX | 30 days (ship) | 15% | Non-returnable once opened | Risk Free Trial (15-30d credit) |
| GreaterMedical.com | 30 days (delivery) | RA required (25% if refused/no RA; no pre-ship cancel) | Non-returnable once opened | No opened fit guarantee |
| Amazon | Per listing | Varies by listing | Often marked Non-Returnable on listing | No CPAP mask fit guarantee |

All `lookup_resmed_mpn`, `compare_cpap_masks`, and `compare_cpap_machines` calls on `https://cpapcompare.com/api/mcp` now return structured `returnConditions` for every offer. Browse all public JSON/MCP endpoints at [cpapcompare.com/data](https://cpapcompare.com/data?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp).

## US CPAP Prescription Rules, $35 Online Renewals & Home Sleep Test Benchmarks

- Interactive FDA RX Checker & Price Comparison: https://cpapcompare.com/cpap-prescription
- Live JSON feed: https://cpapcompare.com/rx-rules.json
- Static repo files: `data/rx-rules.json` and `data/rx-rules.csv` (11 US FDA 21 CFR 868.5905 equipment categories: 69 zero-RX OEM replacement SKUs vs. 26 RX-required machines/complete masks, $0 HIPAA clinic copy vs. $35 online renewals, and $99 to $189 cash-pay home sleep tests)
- MCP Tool: `check_cpap_rx` on `https://cpapcompare.com/api/mcp` (6 read-only tools total)
