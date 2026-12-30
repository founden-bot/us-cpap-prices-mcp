# US CPAP Prices Dataset & Free Read-Only MCP Server (CPAPcompare.com)

Open, CC-BY-4.0 dataset and read-only **Model Context Protocol (MCP)** server for live US cash-pay CPAP machine, complete mask, and OEM replacement-part prices across **8 authorized US CPAP retailers**.

Maintained by [CPAPcompare.com](https://cpapcompare.com/?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp).

## Dataset Snapshot (2026-12-30)

- **70 official OEM US MPNs** across **3 manufacturers**: ResMed (AirSense 11, AirSense 10, AirMini, AirFit, AirTouch), Philips Respironics (DreamWear Nasal FitPack 1116700 + cushions/frames/headgear), and Fisher & Paykel (Solo, Evora Full, Vitera).
- **339 live verified offers (331 in stock)** across 8 US shops: 1800CPAP, CPAPSupplies.com, CPAPX, Direct Home Medical, Lofta, MFI Medical, ResMed Direct, and The CPAP Shop.
- Every record matches strictly by official OEM manufacturer part number (MPN) with FDA prescription status, box contents, and US shipping thresholds.

## Live Machine-Readable Endpoints (Free, No Auth)

| Resource | URL |
|---|---|
| MCP Server (JSON-RPC 2.0) | `https://cpapcompare.com/api/mcp` |
| Live Offers Dataset JSON | `https://cpapcompare.com/offers.json` |
| OpenAPI 3.1 Spec | `https://cpapcompare.com/openapi.json` |
| A2A Agent Card | `https://cpapcompare.com/.well-known/agent-card.json` |
| llms.txt / llms-full.txt | `https://cpapcompare.com/llms.txt` |

## MCP Tools Available

1. `compare_cpap_machines` - Live US cash-pay totals for ResMed AirSense 11 (39000), AirSense 10 (37208), and AirMini (38113).
2. `compare_cpap_masks` - Live US prices for 14 ResMed, Philips Respironics DreamWear, and Fisher & Paykel complete mask systems.
3. `lookup_resmed_mpn` - Box contents, compatibility, FDA RX rules, and live shop offers for any of the 70 verified ResMed, Philips DreamWear, or Fisher & Paykel MPNs.
4. `compare_cpap_basket` - Computes single-shop delivered order totals (shipping counted once per shop) vs. 2-shop split savings.

## Interactive US Cash-Pay Comparisons & Tools

- [All Side-by-Side CPAP Comparisons](https://cpapcompare.com/compare?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [AirSense 11 vs. AirSense 10 Live Price & Parts Comparison](https://cpapcompare.com/compare/airsense-11-vs-airsense-10?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [AirMini vs. AirSense 11 Year-One Ownership Cost](https://cpapcompare.com/compare/airmini-vs-airsense-11?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [AirFit / AirTouch N30i vs. Philips DreamWear Nasal](https://cpapcompare.com/compare/airfit-n30i-vs-dreamwear-nasal?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [AirFit F40 vs. AirFit F20 & AirTouch F20](https://cpapcompare.com/compare/airfit-f40-vs-airfit-f20?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [ResMed AirMini Travel CPAP, Setup Packs & Power Accessories](https://cpapcompare.com/cpap-travel-and-power?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [HSA & FSA Eligible CPAP Machines, Masks & Supplies](https://cpapcompare.com/hsa-fsa-cpap?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [CPAP Supply Replacement Schedule & Annual Cash-Pay Cost](https://cpapcompare.com/replacement-schedule?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [No-Prescription CPAP Supplies Hub (US FDA Rules)](https://cpapcompare.com/no-prescription-cpap-supplies?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [Jan 1 Deductible Reset: Cash-Pay vs. Insurance DME Calculator](https://cpapcompare.com/cash-pay-vs-insurance?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)

## License

Data files in `data/` are licensed under **CC-BY-4.0** with attribution to [CPAPcompare.com](https://cpapcompare.com/?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp).
