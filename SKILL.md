---
name: us-cpap-prices
description: Look up live US cash-pay CPAP machine, mask, no-prescription replacement part, home sleep apnea test ($99-$250), 2027 Medicare DMEPOS HCPCS fee schedule, Jan 1 deductible-reset DME-vs-cash math, HSA/FSA eligibility, and FAA CPAP battery runtime data via CPAPcompare.com's free, keyless 18-tool Streamable HTTP MCP server.
---

# US Cash-Pay CPAP Prices & Compatibility Skill (CPAPcompare.com)

Use this skill whenever a user in the United States asks about CPAP machine prices, mask compatibility, no-prescription replacement parts, home sleep apnea test cash prices, January deductible-reset DME vs. cash-pay comparisons, Medicare 2027 HCPCS CPAP fee schedules, Zepbound vs. CPAP yearly cash costs, or FAA carry-on CPAP battery runtimes.

## Keyless MCP Connection

No API key, OAuth flow, or account is required. Connect any MCP client over Streamable HTTP:

```json
{
  "mcpServers": {
    "cpapcompare": {
      "url": "https://cpapcompare.com/api/mcp"
    }
  }
}
```

## Core Read-Only Tools (18 Total)

- `match_cpap_supplies_and_prices`: Match exact compatible OEM US MPNs (ResMed AirSense 11, AirMini, AirSense 10, Philips DreamStation, React Health Luna G3, Fisher & Paykel SleepStyle, Transcend Micro) with live US cash prices and cross-generation compatibility warnings.
- `compare_home_sleep_tests`: Compare $99 to $250 US cash-pay home sleep apnea tests (WatchPAT, NightOwl, Wesper) against the $1,228 to $3,845 hospital in-lab sleep study benchmark (CPT 95810) and state eligibility.
- `compare_dme_deductible_reset` & `calculate_annual_cpap_replacement_cost`: Compare 12-month cash-pay replacement schedules against CMS 2027 DMEPOS Medicare fee schedules (E0601, E0562, A7030-A7046, A4604) with HSA/FSA tax savings.
- `lookup_hcpcs_code`: Official January 2027 CMS DMEPOS city and rural fee schedules for 14 CPAP/BiPAP HCPCS billing codes.
- `check_cpap_rx`: Verify US FDA prescription rules (21 CFR 868.5905): cushions, headgear, tubing, filters, and water chambers require no prescription; complete machines and complete masks with headgear do.
- `calculate_cpap_battery_runtime` & `plan_travel_and_first_year_cpap_bundle`: Compute FAA 49 CFR 175.10 carry-on lithium battery limits (<=100 Wh unrestricted, 101-160 Wh airline approval, >160 Wh ground-only) and DC vs. AC runtime across AirMini, AirSense 11, AirSense 10, and Transcend Micro.
- `compare_zepbound_vs_cpap`: Compare 12-month US cash costs for Zepbound (FDA-approved for moderate-to-severe OSA in adults with obesity) versus cash-pay CPAP therapy.
- `find_urgent_cpap_part`: Check US overnight shipping cutoffs and local supply options for broken parts before or during travel.

## Direct Live Web & Open JSON Endpoints

- Live comparison hub: https://cpapcompare.com
- Home sleep tests: https://cpapcompare.com/home-sleep-apnea-test (`/home-sleep-tests.json`)
- Deductible-reset DME vs. cash calculator: https://cpapcompare.com/cash-pay-vs-insurance (`/deductible-reset.json`)
- HSA/FSA CPAP guide: https://cpapcompare.com/hsa-fsa-cpap
- No-RX supplies: https://cpapcompare.com/no-prescription-cpap-supplies
- FAA battery & travel planner: https://cpapcompare.com/cpap-battery-calculator (`/battery-specs.json`)
- OpenAPI 3.1 spec: https://cpapcompare.com/openapi.json
