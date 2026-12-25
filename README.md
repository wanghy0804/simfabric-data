# simfabric-data

Public JSON datasets consumed by SimFabric for carrier balance queries (SMS & USSD/USSI), global country number prefixes, VoWiFi ePDG/IMS carrier profiles, call failure attribution rules, emergency numbers, and VoWiFi smartphone TACs.

## Datasets (`manifest.json`)

Base raw URL: `https://raw.githubusercontent.com/wanghy0804/simfabric-data/main`

| Dataset | File | Entries | Description |
| --- | --- | ---: | --- |
| Manifest | `manifest.json` | 6 | Versioned index and SHA-256 checksums for all datasets |
| Balance & MSISDN Catalog | `balance_catalog.json` | 95 | Carrier balance and MSISDN query rules (`sms` and `ussd` only) |
| Country Number Prefixes | `country_number_prefixes.json` | 245 | Global E.164 calling codes, mobile/fixed/toll-free/premium/VoIP prefixes, and carrier allocations |
| VoWiFi Carrier Profiles | `carriers_iwlan.json` | 190 | Global carrier ePDG FQDN, IMS domain, MTU, and IKEv2 profiles |
| Call Failure Rules | `call_failure_rules.json` | 63 | SIP / Q.850 / Reason / Warning / SMS / USSD attribution rules (insufficient balance, suspended/barred, unprovisioned, callee issue, network fault) |
| Emergency & Service Codes | `emergency_numbers.json` | 51 | Global and per-country emergency numbers and carrier service short codes |
| IMEI TACs | `imei_tac.json` | 20 | VoWiFi-capable smartphone GSMA TAC prefixes |

## Current Version

- Version: `2026.12.25.1`
- Updated: `2026-12-25T07:30:00Z`
