# US Cash-Pay CPAP Prices Dataset & Free Read-Only MCP Server

Open, MPN-verified US cash-pay CPAP machine, mask, and replacement-part price dataset plus a free read-only Model Context Protocol (MCP) server published by [CPAPcompare.com](https://cpapcompare.com/?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp).

- **Coverage (2026-12-30):** **285 live OEM offers** (278 in stock) across **56 official ResMed and Fisher & Paykel US MPNs** and **8 authorized US CPAP retailers**.
- **License:** CC-BY-4.0 (attribution to CPAPcompare.com).
- **Live endpoints (no API key required):**
  - Live JSON feed: `https://cpapcompare.com/offers.json`
  - Read-only MCP (JSON-RPC 2.0): `https://cpapcompare.com/api/mcp`
  - OpenAPI 3.1 spec: `https://cpapcompare.com/openapi.json`
  - LLM index: `https://cpapcompare.com/llms.txt` and `https://cpapcompare.com/llms-full.txt`
  - A2A Agent Card: `https://cpapcompare.com/.well-known/agent-card.json`

## Live US Cash-Pay Benchmark Prices (2026-12-30)

| Category | Model / OEM Part | Official MPN | RX Needed (US FDA) | Lowest Live US Price | Live Comparison |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CPAP Machine | ResMed AirSense 11 AutoSet | `39000` | Yes (at retailer) | $849.95 | [Compare 39000](https://cpapcompare.com/parts/39000?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| CPAP Machine | ResMed AirSense 10 AutoSet | `37208` | Yes (at retailer) | $839.95 | [Compare 37208](https://cpapcompare.com/parts/37208?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Travel CPAP | ResMed AirMini AutoSet | `38113` | Yes (at retailer) | $917.95 | [Compare 38113](https://cpapcompare.com/parts/38113?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Complete Mask | ResMed AirTouch N30i Starter Pack | `62300` | Yes (at retailer) | $94.00 | [Compare 62300](https://cpapcompare.com/parts/62300?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Complete Mask | ResMed AirFit F40 Full Face | `64601` | Yes (at retailer) | $124.00 | [Compare 64601](https://cpapcompare.com/parts/64601?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Complete Mask | Fisher & Paykel Solo Nasal | `SLN1MA` | Yes (at retailer) | $119.00 | [Compare SLN1MA](https://cpapcompare.com/parts/SLN1MA?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Complete Mask | Fisher & Paykel Evora Full Fit Pack | `EVF1XMLA` | Yes (at retailer) | $149.00 | [Compare EVF1XMLA](https://cpapcompare.com/parts/EVF1XMLA?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Complete Mask | Fisher & Paykel Vitera Full Fit Pack | `VIT1SMLA` | Yes (at retailer) | $149.00 | [Compare VIT1SMLA](https://cpapcompare.com/parts/VIT1SMLA?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Replacement Cushion | AirTouch N30i ComfiSoft Cushion (M) | `62331` | No RX | $37.00 | [Compare 62331](https://cpapcompare.com/parts/62331?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Replacement Cushion | F&P Solo Nasal Cushion (M) | `400SLN116` | No RX | $39.00 | [Compare 400SLN116](https://cpapcompare.com/parts/400SLN116?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Replacement Cushion | AirTouch F20 Memory Foam (M) | `63029` | No RX | $59.00 | [Compare 63029](https://cpapcompare.com/parts/63029?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |
| Travel Setup Pack | ResMed AirMini N20 Setup Pack | `38823` | No RX | $62.00 | [Compare 38823](https://cpapcompare.com/parts/38823?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp) |

## Interactive Tools on CPAPcompare.com

- [Cash-Pay CPAP Machines Hub](https://cpapcompare.com/machines?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [ResMed & Fisher & Paykel Masks Hub](https://cpapcompare.com/masks?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [No-Prescription CPAP Supplies Hub (US FDA Rules)](https://cpapcompare.com/no-prescription-cpap-supplies?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)
- [Jan 1 Deductible Reset: Cash-Pay vs. Insurance DME Calculator](https://cpapcompare.com/cash-pay-vs-insurance?utm_source=github&utm_medium=readme&utm_campaign=us-cpap-dataset-mcp)

## Quickstart: Free Read-Only MCP Server

Connect any MCP client (Claude Desktop, Cursor, ChatGPT, or custom agent) to `https://cpapcompare.com/api/mcp`:

```bash
curl -s -X POST https://cpapcompare.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_cpap_machines","arguments":{"machine":"all"}}}'
```

### Available MCP Tools
1. `compare_cpap_machines` - Compare live US cash-pay prices for AirSense 11 (`39000`), AirSense 10 (`37208`), and AirMini (`38113`).
2. `compare_cpap_masks` - Compare ResMed & Fisher & Paykel complete masks by family and official OEM MPN.
3. `lookup_resmed_mpn` - Verify box contents, excluded items, RX status, and live shop prices for any of the 56 OEM MPNs.
4. `compare_cpap_basket` - Calculate delivered multi-item basket totals with shipping counted once per retailer plus 2-shop split verdicts.

## Files in This Repository

- `data/us-cpap-offers-2026-12-30.csv` - Tabular snapshot of all 285 verified OEM offers across 56 MPNs and 8 US retailers.
- `data/us-cpap-offers-2026-12-30.json` - Structured JSON snapshot with freshness metadata and live API links.
- `mcp-config.json` - Ready-to-use MCP client configuration.
