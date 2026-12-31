# US CPAP Cash-Pay Prices, Visual Part Identifier, Battery Runtime, Shipping Cutoffs & MCP Server

Open dataset and remote Model Context Protocol (MCP) server published by **[CPAPcompare.com](https://cpapcompare.com)** covering **118 verified OEM CPAP part numbers (MPNs)** across **7 brands** (ResMed, Philips Respironics DreamWear, Fisher & Paykel, React Health Luna G3/G3 X, Transcend Micro, Medistrom, and Zopec) and **9 authorized US online CPAP retailers** (**515 live offers**).

All prices, pack sizes, visual mask/machine marking guides, CPAP watt-draw curves, FAA carry-on battery limits, return policies, FDA prescription rules, and overnight shipping cutoffs are verified directly against primary retailer pages and official OEM documentation.

## Live Tools on CPAPcompare.com

- **Zepbound vs. CPAP Yearly Cash Cost Comparison (2027)**: [https://cpapcompare.com/zepbound-vs-cpap](https://cpapcompare.com/zepbound-vs-cpap) - Compare live US out-of-pocket cash cost of a CPAP machine, mask, and annual supplies (~$1,397 Year 1 / ~$394 after) against Eli Lilly's Zepbound KwikPen self-pay schedule ($5,637 Year 1 / $5,837 after; 3-year $2,185 vs. $17,311), plus FDA SURMOUNT-OSA 52-week trial results and HSA/FSA rules.
- **AirSense 11 & 10 Replacement Kit vs. Individual Parts**: [https://cpapcompare.com/kit-vs-parts](https://cpapcompare.com/kit-vs-parts) - Identify which items in a 6-filter or 12-filter AirSense supply kit duplicate spares you already own and compare delivered US ground prices for only the missing OEM parts ([checklist](kit-vs-parts-checklist.md)).
- **Buy Once vs. Auto-Ship Comparison**: [https://cpapcompare.com/buy-once](https://cpapcompare.com/buy-once) - Compare one-time purchase totals against recurring refill prices for the exact same part, size, and pack.
- **CPAP Part Identifier (Photo or Visual Clues, No Part Number Needed)**: [https://cpapcompare.com/identify-part](https://cpapcompare.com/identify-part) - Identify the exact replacement OEM cushion, headgear, water tub, filter, heated hose, or AirMini part from what you can see on equipment in hand (upload 1-2 photos read in memory only, or use instant step-by-step visual clues), with honest uncertainty checks and live in-stock US offers.
- **CPAP Battery Runtime & FAA Flight Calculator**: [https://cpapcompare.com/cpap-battery-calculator](https://cpapcompare.com/cpap-battery-calculator) - Physics-verified runtime calculator across AirSense 11, AirSense 10, AirMini, DreamStation, Luna G3, and Transcend Micro with humidifier on/off, direct DC vs. AC inverter efficiency loss, official OEM DC converter MPNs (`39231`, `37297`, `38839`, `1099011`), and FAA 49 CFR 175.10 100 Wh / 160 Wh flight rules.
- **Away From Home / Travel Emergency Finder**: [https://cpapcompare.com/travel-emergency](https://cpapcompare.com/travel-emergency) - Match missing CPAP power bricks, hoses, cushions, water chambers, or AirMini packs against exact OEM MPNs, state exclusions, carrier holidays, and live overnight shipping cutoffs.
- **Pack-Normalized Repeat Supplies Calculator**: [https://cpapcompare.com/repeat-supplies](https://cpapcompare.com/repeat-supplies) - Exact total-quantity price comparison across 1-, 2-, 6-, 12-, and 50-packs.
- **US CPAP Return Policies & Fit Guarantees**: [https://cpapcompare.com/return-policies](https://cpapcompare.com/return-policies)
- **US CPAP Prescription Rules & $35 Online Renewals**: [https://cpapcompare.com/cpap-prescription](https://cpapcompare.com/cpap-prescription)
- **Jan 1 Deductible Reset: Annual Replacement Cost, DME Supply Bill & Machine Rental Calculator**: [https://cpapcompare.com/cash-pay-vs-insurance](https://cpapcompare.com/cash-pay-vs-insurance) - Interactive 12-month DME-vs-cash annual replacement cost calculator for ResMed AirSense 11, ResMed AirMini (with HumidX F20 vs. standard HumidX compatibility), AirSense 10, DreamStation, Luna G3, F&P SleepStyle, and 17 popular masks, plus single January DME invoice checks and 10-13 month machine rental comparisons with HSA/FSA pre-tax savings.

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

### MCP Discovery Files

- **Official MCP Registry (`v2.1.0`, active)**: `com.cpapcompare/us-cpap-prices@2.1.0`
- **AI Catalog (ARD 1.0)**: `https://cpapcompare.com/.well-known/ai-catalog.json`
- **MCP Server Card (2025-12-11 schema)**: `https://cpapcompare.com/.well-known/mcp/server-card.json`
- **MCP Discovery Manifest**: `https://cpapcompare.com/.well-known/mcp.json`
- **Personal Agent Protocol (Poppy 1.0)**: `https://cpapcompare.com/.well-known/poppy.json`
- **A2A Agent Card**: `https://cpapcompare.com/.well-known/agent-card.json`

### Available MCP Tools (16, all `readOnlyHint: true`, keyless)

1. `match_cpap_supplies_and_prices` - Keyless live US CPAP compatibility & cash-price matcher across ResMed AirSense 11, AirMini, AirSense 10, DreamStation, Luna G3, F&P SleepStyle, and 17 popular masks (machines, complete masks, cushions, headgear, heated/standard hoses, water chambers, filters, and AirMini HumidX). Returns exact OEM MPNs, cross-generation trap warnings, live delivered US cash-pay prices across authorized retailers, annual cost preview, and direct CPAPcompare.com part and calculator links.
4. `calculate_annual_cpap_replacement_cost` - Interactive 12-month Jan 1 DME-vs-cash annual replacement cost calculator for ResMed AirSense 11, AirMini (HumidX F20 vs. standard HumidX), AirSense 10, DreamStation, Luna G3, F&P SleepStyle, and 17 masks. Compares the same parts at Medicare's 2027 supplier prices (city or rural, after deductible and coinsurance) and at live cash prices, with HSA/FSA net cost.
5. `compare_cpap_replacement_kit` - Compare a six-filter US AirSense 11 or 10 replacement kit against identical loose OEM parts (`39102`/`39100`/`39301` or `37298`/`37299`/`36851`), subtract spares already on hand, optimize mixed filter packs (`1`-pack + `2`-pack), and compute single-store delivered totals with free-shipping thresholds and ResMed eShop state exclusions.
4. `identify_cpap_part` - Identify the exact US OEM CPAP replacement part number (MPN) from physical visual clues (hose position, face contact style, silicone vs. memory foam, ribbed ResMed vs. smooth DreamWear frame, molded size letter, or machine screen/dial). Returns explicit confidence (`high`, `needs_check`, or `uncertain`), physical verification checks, look-alike warnings, and live in-stock US offers.
5. `calculate_cpap_battery_runtime` - Physics-based battery runtime hours & FAA 49 CFR 175.10 compliance by machine, pressure (6-20 cmH2O), humidifier/heated-tube settings, DC vs. AC inverter efficiency, OEM DC converter MPN, and live non-RX US battery prices.
6. `find_urgent_cpap_part` - Travel emergency lookup: maps `(machine, missingPart, maskId, state, neededByDate)` to exact OEM MPNs, safe fallbacks, carrier holidays, state exclusions (ResMed eShop excludes AL, FL, KY, MT, ND, OH, TN), cheapest qualifying expedited shipping tier, and 7-day Amazon Hub Locker availability.
7. `compare_repeat_supply_quantity` - Exact unit-count comparison across pack sizes (1-, 2-, 6-, 12-, 50-packs) with shipping thresholds and return fees.
8. `compare_cpap_machines` - Live delivered US cash-pay prices across CPAP & travel CPAP machines.
9. `compare_cpap_masks` - Live delivered US cash-pay prices across complete CPAP masks and fit guarantees.
10. `lookup_resmed_mpn` - Exact OEM MPN lookup with box contents, RX status, and live dealer totals.
11. `compare_cpap_basket` - Multi-item basket delivered totals with shipping counted once per shop.
12. `lookup_hcpcs_code` - Official Medicare CMS HCPCS codes (E0601, A7030, A7034, A4604, etc.) and cash vs. DME rules.
13. `check_cpap_rx` - FDA 21 CFR 868.5905 prescription vs. zero-RX OTC rules, $35 online renewals, and HSAT benchmarks.
14. `compare_dme_deductible_reset` - Compare a US CPAP owner's January 1 deductible-reset DME resupply invoice (masks, cushions, headgear, heated hoses, water chambers, filters) against live verified US cash-pay OEM prices for their exact CPAP machine and mask, returning OEM MPNs, HCPCS codes, FDA no-RX rules, dollar savings, and HSA/FSA net cost.
15. `compare_cpap_purchase_options` - Compare single-purchase vs. automatic refill pricing for the exact same CPAP supply part, size, and pack.

## Open JSON & CSV Data Files

| File | Live Endpoint | Description |
|---|---|---|
| `data/deductible-reset-benchmarks.json` | [`/deductible-reset.json`](https://cpapcompare.com/deductible-reset.json) | Live January 1 DME supply bill vs. US cash-pay benchmarks across 6 CPAP machines and 17 masks (supports `?machine=&mask=&bill=&tax=`) |
| `data/part-identification.json` | [`/part-identification.json`](https://cpapcompare.com/part-identification.json) | Visual & physical CPAP part identification reference: molded size-letter locations across 17 mask families, REF sticker locations on 7 machines, color-coded pillow codes, and 6 look-alike traps |
| `data/battery-specs.json` / `.csv` | [`/battery-specs.json`](https://cpapcompare.com/battery-specs.json) | Verified CPAP machine watt curves, official DC converter MPNs, 7 CPAP batteries, and FAA 100/160 Wh rules |
| `data/shipping-cutoffs.json` / `.csv` | [`/shipping-cutoffs.json`](https://cpapcompare.com/shipping-cutoffs.json) | Verified US retailer expedited cutoffs, fees, Saturday delivery, and state/RX exclusions |
| `data/us-cpap-offers-2026-12-30.json` | [`/offers.json`](https://cpapcompare.com/offers.json) | Live US cash-pay delivered prices across 118 OEM MPNs (515 live offers) |
| `data/return-policies.json` / `.csv` | [`/return-policies.json`](https://cpapcompare.com/return-policies.json) | Unopened return windows, restocking fees, and 30-day mask guarantees |
| `data/rx-rules.json` / `.csv` | [`/rx-rules.json`](https://cpapcompare.com/rx-rules.json) | FDA prescription vs. non-RX rules by part category |
| `data/medicare-cpap-fees-2027.csv` | [`/hcpcs-codes`](https://cpapcompare.com/hcpcs-codes) | What Medicare pays suppliers for 14 CPAP codes in 2027, city and rural |
| `data/hcpcs-codes.json` / `.csv` | [`/openapi.json`](https://cpapcompare.com/openapi.json) | Medicare HCPCS reimbursement codes mapped to OEM MPNs |

## CPAP Backup Power & Home Outage UPS Benchmarks (Updated 2026-12-31)

Live watt-draw and FAA carry-on dataset at [`https://cpapcompare.com/battery-specs.json`](https://cpapcompare.com/battery-specs.json) and interactive runtime calculator at [`https://cpapcompare.com/cpap-battery-calculator`](https://cpapcompare.com/cpap-battery-calculator) (also available keyless via MCP tool `calculate_cpap_battery_runtime`):

| Backup Battery / Power Station | Capacity | Connection / UPS | FAA Carry-On Status | Typical Role |
|---|---|---|---|---|
| **Medistrom Pilot-Flex** | 98 Wh (Li-ion) | Direct 12V/24V DC + UPS | Allowed without approval (<=100 Wh) | Flights & overnight travel (1.3 lbs) |
| **Zopec Explore Mini** | 98 Wh (Li-ion) | Pure sine AC + Online UPS | Allowed without approval (<=100 Wh) | Universal wall-plug flight backup (1.8 lbs) |
| **Transcend PowerAway P8 (505001)** | ~90 Wh (Li-ion) | Direct 19V DC | Allowed without approval (<=100 Wh) | Transcend Micro travel (~17.5h @ 9 cmH2O) |
| **Zopec Explore 4000** | 130 Wh (Li-ion) | Pure sine AC + Online UPS | Airline approval required (101-160 Wh) | Multi-night travel & UPS backup |
| **EASYLONGER ES400 Air** | 148 Wh (Li-ion) | Direct 12V/24V DC + UPS | Airline approval required (101-160 Wh) | ResMed AirSense 11/10/AirMini direct DC |
| **BLUETTI Elite 30 V2** | 288 Wh (LiFePO4) | <=10ms UPS AC + 12V/10A DC | Ground / home only (>160 Wh) | Home storm outage UPS & RV camping (3,000+ cycles; code `AFF5OFF`) |
| **BLUETTI X30 CPAP Bank** | 297 Wh (Li-ion) | Direct 12V/15V/24V DC (5 cables) | Ground / home only (>160 Wh) | Silent (<=20 dB) multi-night direct-DC CPAP backup (code `AFFX30`) |
| **Zopec Explore 8000** | 288 Wh (Li-ion) | Pure sine AC + 12V DC + Online UPS | Ground / home only (>160 Wh) | Multi-night camping & home outage UPS |

## License

Data files are released under **CC BY 4.0** with attribution to [CPAPcompare.com](https://cpapcompare.com).

## 2027 January 1 Deductible-Reset Annual Benchmark (v2.0.0, Checked 2026-12-31)

- **Zenodo Open Dataset DOI (CC-BY-4.0, v2.0.0):** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25826072.svg)](https://doi.org/10.5281/zenodo.25826072) (`https://zenodo.org/records/25826072`)
- **Download CC-BY-4.0 Dataset Bundle (v2.0.0):** [GitHub Release v2.0.0](https://github.com/founden-bot/us-cpap-prices-mcp/releases/tag/v2.0.0) (`cpapcompare-us-cpap-deductible-reset-2027-v2.0.0.zip`: JSON + 12-month & single-invoice CSVs)
- **Official MCP Registry (v2.0.0 active):** [`com.cpapcompare/us-cpap-prices@2.0.0`](https://registry.modelcontextprotocol.io/v0.1/servers?search=cpapcompare)
- **Glama Remote MCP Connector:** [`com.cpapcompare/us-cpap-prices`](https://glama.ai/mcp/connectors/com.cpapcompare/us-cpap-prices)
- **Interactive 12-Month Calculator:** https://cpapcompare.com/cash-pay-vs-insurance

**Correction, December 31, 2026:** earlier versions compared cash with our own estimate of what suppliers bill, and counted more parts on the insurance side. Both were wrong and overstated what cash saves. The tables now use Medicare's official January 2027 prices (`data/medicare-cpap-fees-2027.csv`) for the same number of parts. At Medicare's city prices insurance is often slightly cheaper than cash; at its rural prices cash is usually cheaper. Private insurers agree their own prices.

| CPAP Machine + Mask (same parts, 12 months, $2,500 deductible left) | Cash online | Medicare 2027 price, cities | Medicare 2027 price, rural areas |
|---|---:|---:|---:|
| AirSense 11 + AirFit F20 | $393.96 | $350.15 | $543.83 |
| AirSense 11 + AirFit N30i | $296.00 | $249.49 | $388.90 |
| AirSense 11 + AirTouch F20 | $650.00 | $525.43 | $817.07 |

## 2027 Cash-Pay Home Sleep Apnea Tests, $35 Online CPAP RX & No-RX US Supplies (Updated 2026-12-31, MCP v2.1.0)

- **Official MCP Registry (v2.1.0 active):** `com.cpapcompare/us-cpap-prices@2.1.0` (16 read-only keyless tools, `utm_source=ai_tool` tracked canonical URLs across every tool)
- **ARD 1.0 AI Catalog:** https://cpapcompare.com/.well-known/ai-catalog.json
- **CPAP Prescription Rules, $35 Online Renewals & $99-$189 Home Sleep Tests:** https://cpapcompare.com/cpap-prescription
- **No-Prescription US CPAP Supplies (92 OEM SKUs + Universal Tubing & Drive Medical Parts):** https://cpapcompare.com/no-prescription-cpap-supplies
- **CPAP Backup Battery & Storm-Outage UPS Calculator (FAA 160 Wh + BLUETTI / ALLPOWERS UPS):** https://cpapcompare.com/cpap-battery-calculator

| 2027 Cash-Pay Sleep & Supply Category | Verified US Cash Floor | Insurance / DME Alternative | Canonical CPAPcompare.com Tool |
|---|---:|---:|---|
| Home Sleep Apnea Test (NightOwl / Wesper / WatchPAT ONE, incl. Dumbo Health $149 FL/TX/VA/MD) | $99 - $189 (includes MD read + RX) | $1,228 - $3,845 for a sleep lab night at the middle hospital, by insurer ([by hospital](https://cpapcompare.com/sleep-study-cost), `data/sleep-lab-prices.csv`) | https://cpapcompare.com/cpap-prescription |
| Online CPAP Prescription Renewal (Existing Users) | $35 flat (24-48h telehealth) or $0 HIPAA clinic copy | Specialist office visit + copay | https://cpapcompare.com/cpap-prescription |
| Universal 6-Foot Unheated CPAP Tubing (No RX, Free US Ship) | $18.25 (Drive Medical via CSA Medical Supply) | $15 - $34 at Medicare's 2027 price (A7037) | https://cpapcompare.com/no-prescription-cpap-supplies |
- **Nasal CPAP mouth-leak comfort (third-party, non-OEM):** `match_cpap_supplies_and_prices` also surfaces USA-made medical-grade silicone vented mouth tape (`oi tape`, $38.88 / 30 nights, clearly separated from OEM parts) for nasal and nasal-pillow mask users.
| Home Storm-Outage CPAP UPS Backup (LiFePO4, 10-20ms switchover) | 256-288 Wh (ALLPOWERS VOLIX P300 / BLUETTI Elite 30 V2) | Unbacked wall outlet | https://cpapcompare.com/cpap-battery-calculator |
