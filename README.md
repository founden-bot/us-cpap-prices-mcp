# US CPAP Cash-Pay Prices, Visual Part Identifier, Battery Runtime, Shipping Cutoffs & MCP Server


**Live 2027 US Cash-Pay CPAP & Home Sleep Test Price Index (HTML):** https://founden-bot.github.io/us-cpap-prices-mcp/

**2027 Zepbound for Sleep Apnea, Medicare Part D ($2,400 Cap) & Cash CPAP Reference:** [ZEPBOUND-VS-CPAP-2027.md](./ZEPBOUND-VS-CPAP-2027.md) ([JSON](./data/zepbound-vs-cpap-2027.json) | [CSV](./data/zepbound-vs-cpap-2027.csv))

Open data and a remote Model Context Protocol (MCP) server from **[CPAPcompare.com](https://cpapcompare.com)** for comparing US cash prices, identifying replacement parts and estimating CPAP battery life.

The files in this repository are snapshots. Check the observation dates and use the [live offer feed](https://cpapcompare.com/offers.json) for current stock and prices. Machine power draw and runtime are planning estimates.

## January 2027 Deductible Reset: Medicare DMEPOS vs. Cash-Pay & HSA/FSA

Verified live on 2027-01-01 beside official CMS January 2027 DMEPOS fees (`DMEPOS27_JAN`, read 2026-12-31). Interactive calculator: [https://cpapcompare.com/cash-pay-vs-insurance](https://cpapcompare.com/cash-pay-vs-insurance) · HCPCS code lookup: [https://cpapcompare.com/hcpcs-codes](https://cpapcompare.com/hcpcs-codes) · HSA/FSA guide: [https://cpapcompare.com/hsa-fsa-cpap](https://cpapcompare.com/hsa-fsa-cpap) · CSV: [`data/january-2027-dme-vs-cash-hsa.csv`](data/january-2027-dme-vs-cash-hsa.csv).

| Setup (Single Resupply Box) | Exact OEM MPNs (HCPCS) | 2027 Medicare City / Rural | Live US Cash Floor | Net After 22% HSA/FSA |
| --- | --- | --- | --- | --- |
| AirSense 11 + AirFit F20 (cushion + heated hose + filters) | `63468` (A7031), `39102` (A4604), `39302` (A7038) | $127.65 / $197.97 | $123.99 | $96.71 |
| AirSense 11 + AirFit N30i (cushion + heated hose + filters) | `63811` (A7032), `39102` (A4604), `39302` (A7038) | $108.43 / $168.81 | $108.00 | $84.24 |
| AirSense 11 + AirFit N20 (cushion + headgear + heated hose + tub + filters) | `63551` (A7032), `63561` (A7035), `39102` (A4604), `39100` (A7046), `39302` (A7038) | $149.70 / $228.96 | $164.99 | $128.69 |
| AirSense 11 + AirFit P10 (pillow + heated hose + filters) | `62931` (A7033), `39102` (A4604), `39302` (A7038) | $103.93 / $158.72 | $96.00 | $74.88 |
| AirSense 10 + AirFit F20 (cushion + heated hose + tub + filters) | `63468` (A7031), `37298` (A4604), `37299` (A7046), `36852` (A7038) | $145.14 / $219.83 | $151.98 | $118.54 |
| DreamStation + DreamWear Nasal (cushion + headgear + tub + filters) | `1116741` (A7032), `1116751` (A7035), `1122520` (A7046), `1122447` (A7038) | $68.56 / $104.21 | $93.25 | $72.73 |

Note: Individual replacement supplies (cushions, pillows, headgear, tubing, water chambers, filters) ship cash-pay in the US with no prescription required under FDA 21 CFR 868.5905. Private insurers negotiate separate DME rates from Medicare.
## Live Tools on CPAPcompare.com

- **Zepbound vs. CPAP Yearly Cash Cost Comparison (2027)**: [https://cpapcompare.com/zepbound-vs-cpap](https://cpapcompare.com/zepbound-vs-cpap) - Compare live US out-of-pocket cash cost of a CPAP machine, mask, and annual supplies (~$1,397 Year 1 / ~$394 after) against Eli Lilly's Zepbound KwikPen self-pay schedule ($5,637 Year 1 / $5,837 after; 3-year $2,185 vs. $17,311), plus FDA SURMOUNT-OSA 52-week trial results and HSA/FSA rules.
- **AirSense 11 & 10 Replacement Kit vs. Individual Parts**: [https://cpapcompare.com/kit-vs-parts](https://cpapcompare.com/kit-vs-parts) - Identify which items in a 6-filter or 12-filter AirSense supply kit duplicate spares you already own and compare delivered US ground prices for only the missing OEM parts ([checklist](kit-vs-parts-checklist.md)).
- **Buy Once vs. Auto-Ship Comparison**: [https://cpapcompare.com/buy-once](https://cpapcompare.com/buy-once) - Compare one-time purchase totals against recurring refill prices for the exact same part, size, and pack.
- **CPAP Part Identifier (Photo or Visual Clues, No Part Number Needed)**: [https://cpapcompare.com/identify-part](https://cpapcompare.com/identify-part) - Identify the exact replacement OEM cushion, headgear, water tub, filter, heated hose, or AirMini part from what you can see on equipment in hand (upload 1-2 photos read in memory only, or use instant step-by-step visual clues), with honest uncertainty checks and live in-stock US offers.
- [CPAP battery and flight calculator](https://cpapcompare.com/cpap-battery-calculator) estimates runtime by machine, pressure, humidifier and heated tube settings. Check the exact cable before ordering.
- [CPAP power stations for camping and outages](https://cpapcompare.com/cpap-power-stations) compares US wall-plug options by price, usable energy and nights per charge.
- [Mask cushion and nasal pillow finder](https://cpapcompare.com/cpap-mask-cushions) matches the model and size marking to a replacement part number.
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

### Available MCP Tools (18, all `readOnlyHint: true`, keyless)

- `plan_travel_and_first_year_cpap_bundle` - Live Day-1 ready-to-fly and total 12-month US cash cost (plus HSA/FSA estimate) for FAA travel CPAPs (AirMini 38113, Transcend Micro 506001) and first-year cash starter kits (AirSense 11, AirSense 10, Luna G3) with FAA <=100 Wh / 101-160 Wh batteries, 12V/24V DC cords, or camping power stations.

1. `match_cpap_supplies_and_prices` - Keyless live US CPAP compatibility & cash-price matcher across ResMed AirSense 11, AirMini, AirSense 10, DreamStation, Luna G3, F&P SleepStyle, and 17 popular masks (machines, complete masks, cushions, headgear, heated/standard hoses, water chambers, filters, and AirMini HumidX). Returns exact OEM MPNs, cross-generation trap warnings, live delivered US cash-pay prices across authorized retailers, annual cost preview, and direct CPAPcompare.com part and calculator links.
4. `calculate_annual_cpap_replacement_cost` - Interactive 12-month Jan 1 DME-vs-cash annual replacement cost calculator for ResMed AirSense 11, AirMini (HumidX F20 vs. standard HumidX), AirSense 10, DreamStation, Luna G3, F&P SleepStyle, and 17 masks. Compares the same parts at Medicare's 2027 supplier prices (city or rural, after deductible and coinsurance) and at live cash prices, with HSA/FSA net cost.
5. `compare_cpap_replacement_kit` - Compare a six-filter US AirSense 11 or 10 replacement kit against identical loose OEM parts (`39102`/`39100`/`39301` or `37298`/`37299`/`36851`), subtract spares already on hand, optimize mixed filter packs (`1`-pack + `2`-pack), and compute single-store delivered totals with free-shipping thresholds and ResMed eShop state exclusions.
4. `identify_cpap_part` - Identify the exact US OEM CPAP replacement part number (MPN) from physical visual clues (hose position, face contact style, silicone vs. memory foam, ribbed ResMed vs. smooth DreamWear frame, molded size letter, or machine screen/dial). Returns explicit confidence (`high`, `needs_check`, or `uncertain`), physical verification checks, look-alike warnings, and live in-stock US offers.
5. `calculate_cpap_battery_runtime` estimates hours and reports compatible battery kits. Set `flyingOnCommercialAirline` to `false` for ground trips. The `homeUpsPowerStations` field includes only currently priced stations that meet the requested hours plus 15%. It does not certify automatic failover.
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
| `data/battery-specs.json` / `.csv` | [`/battery-specs.json`](https://cpapcompare.com/battery-specs.json) | Battery capacity, connector options and flight categories. JSON also includes machine load estimates and ground station assumptions. |
| `data/shipping-cutoffs.json` / `.csv` | [`/shipping-cutoffs.json`](https://cpapcompare.com/shipping-cutoffs.json) | Verified US retailer expedited cutoffs, fees, Saturday delivery, and state/RX exclusions |
| `data/us-cpap-offers-2026-12-30.json` | [`/offers.json`](https://cpapcompare.com/offers.json) | Historical US cash prices on December 30, 2026. Use the live endpoint to check availability. |
| `data/return-policies.json` / `.csv` | [`/return-policies.json`](https://cpapcompare.com/return-policies.json) | Unopened return windows, restocking fees, and 30-day mask guarantees |
| `data/rx-rules.json` / `.csv` | [`/rx-rules.json`](https://cpapcompare.com/rx-rules.json) | FDA prescription vs. non-RX rules by part category |
| `data/medicare-cpap-fees-2027.csv` | [`/hcpcs-codes`](https://cpapcompare.com/hcpcs-codes) | What Medicare pays suppliers for 14 CPAP codes in 2027, city and rural |
| `data/hcpcs-codes.json` / `.csv` | [`/openapi.json`](https://cpapcompare.com/openapi.json) | Medicare HCPCS reimbursement codes mapped to OEM MPNs |

## CPAP power for a trip or outage

For [two eight-hour nights at an average of 25 W](https://cpapcompare.com/cpap-power-stations?watts=25&hours=8&nights=2), the target is 18.4 hours including 15% extra time. Use the average wall draw of your own setup. For example, 200 Wh over eight hours is 25 W. A power supply rating describes its capacity.

Each station's estimated hours equal rated watt-hours × discharge fraction × conversion efficiency ÷ (average wall watts + station overhead in watts). The [JSON file](data/battery-specs.json) gives the assumptions for each model under `groundPowerStations`. The comparison assumes a full charge and the station turned off between nights. Check 120 V compatibility and low-load shutoff, and test the setup before relying on it. Runtime estimates cannot guarantee uninterrupted power.

### Matching a battery or cable

- The [Transcend Micro PowerAway](https://www.mytranscend.com/products/transcend-micro-poweraway-battery) is a 71 Wh battery, part 505001.
- The [Zopec Explore Mini](https://www.zopec.com/products/zopec-explore-mini-battery-system) is a 99.5 Wh DC battery. Check the specific cable for AirMini or AirSense 11. It has no AC outlet.
- The [DreamStation 12 V cord](https://cpapcompare.com/parts/1120746) is 1120746. Part [1099011](https://cpapcompare.com/parts/1099011) is for System One 60 Series.
- For [Pilot-Flex](https://cpapcompare.com/parts/PILOT-FLEX), choose the machine to compare kits that include its cable.

### Flying with a spare lithium-ion battery

The [FAA passenger rules](https://www.faa.gov/hazmat/packsafe/airline-passengers-and-batteries) require spares in the cabin with terminals protected. Up to 100 Wh normally needs no size approval. Above 100 through 160 Wh, get airline approval and carry at most two spares in that range. The ground stations exceed 160 Wh and cannot fly as passenger baggage. Ask your airline separately about using the device on board.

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
- [CPAP battery calculator](https://cpapcompare.com/cpap-battery-calculator) and [ground power stations](https://cpapcompare.com/cpap-power-stations)

| 2027 Cash-Pay Sleep & Supply Category | Verified US Cash Floor | Insurance / DME Alternative | Canonical CPAPcompare.com Tool |
|---|---:|---:|---|
| Home Sleep Apnea Test (NightOwl / Wesper / WatchPAT ONE, incl. Dumbo Health $149 FL/TX/VA/MD) | $99 - $189 (includes MD read + RX) | $1,228 - $3,845 for a sleep lab night at the middle hospital, by insurer ([by hospital](https://cpapcompare.com/sleep-study-cost), `data/sleep-lab-prices.csv`) | https://cpapcompare.com/cpap-prescription |
| Online CPAP Prescription Renewal (Existing Users) | $35 flat (24-48h telehealth) or $0 HIPAA clinic copy | Specialist office visit + copay | https://cpapcompare.com/cpap-prescription |
| Universal 6-Foot Unheated CPAP Tubing (No RX, Free US Ship) | $18.25 (Drive Medical via CSA Medical Supply) | $15 - $34 at Medicare's 2027 price (A7037) | https://cpapcompare.com/no-prescription-cpap-supplies |
- **Nasal CPAP mouth-leak comfort (third-party, non-OEM):** `match_cpap_supplies_and_prices` also surfaces USA-made medical-grade silicone vented mouth tape (`oi tape`, $38.88 / 30 nights, clearly separated from OEM parts) for nasal and nasal-pillow mask users.

## FAA Travel CPAP, Carry-On Batteries & First-Year Cash Bundles (MCP v2.3.0, Checked 2027-01-01)

Interactive planner: [https://cpapcompare.com/cpap-travel-and-power](https://cpapcompare.com/cpap-travel-and-power) · Live JSON: [https://cpapcompare.com/travel-cpap-bundles.json](https://cpapcompare.com/travel-cpap-bundles.json) · Battery Calculator: [https://cpapcompare.com/cpap-battery-calculator](https://cpapcompare.com/cpap-battery-calculator) · MCP tool: `plan_travel_and_first_year_cpap_bundle` · CSV: [`data/travel-cpap-first-year-cash-bundles-2027.csv`](data/travel-cpap-first-year-cash-bundles-2027.csv).

| Setup | Machine MPN | Weight | Power Option | FAA Carry-On | Day-1 Cash | 12-Mo All-In Cash | Est. After 22% HSA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ResMed AirMini + N20 Setup Pack | 38113 | 0.66 lb | Zopec Explore Mini (99.5 Wh) | Yes (<=100 Wh) | $1330.00 | $1490.00 | $1162.20 |
| Transcend Micro (with existing 22mm mask) | 506001 | 0.48 lb | Transcend PowerAway (71 Wh) | Yes (<=100 Wh) | $999.94 | $1013.84 | $790.80 |
| ResMed AirSense 11 + N20 Mask | 39000 | 2.5 lb | Zopec Explore Mini (99.5 Wh) | Yes (<=100 Wh) | $1333.00 | $1568.00 | $1223.04 |
| ResMed AirSense 10 + N20 Mask | 37208 | 2.75 lb | Medistrom Pilot-Flex (98 Wh) | Yes (<=100 Wh) | $1424.00 | $1657.00 | $1292.46 |
| React Health Luna G3 / G3 X + N20 Mask | G4600 | 3.75 lb | Medistrom Pilot-Flex (98 Wh) | Yes (<=100 Wh) | $1337.00 | $1524.21 | $1188.88 |
| AirSense 11 + P10 + Camping Station | 39000 | 2.5 lb | BLUETTI Elite 30 V2 Blush Pink (288 Wh) | No (>160 Wh ground only) | $1283.99 | $1482.99 | $1156.73 |
