# JustDNS Home Assistant Dashboard Template

Lovelace dashboard template for the [JustDNS Home Assistant integration](https://github.com/bonderaustriaAT/justdns-homeassistant).

All private entity names have been removed. The YAML is ready to adapt and share.

## Design

Dark-themed panel with status banner, KPI tiles, control buttons, ApexCharts for 48h history and info cards.

## Requirements

Install via HACS:

- [button-card](https://github.com/custom-cards/button-card)
- [layout-card](https://github.com/thomasloven/lovelace-layout-card)
- [apexcharts-card](https://github.com/RomRider/apexcharts-card)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod)

## Setup

1. Install the JustDNS integration from HACS (custom repository: `https://github.com/bonderaustriaAT/justdns-homeassistant`).
2. Add your JustDNS instance and note the real entity IDs (Developer Tools → States). They usually contain a prefix based on the entry/device name.
3. In `justdns-dashboard.yaml` replace every occurrence of the placeholder prefix `justdns_` with your actual prefix.
4. Define the button-card templates `pn_kpi`, `pn_btn` and `pn_info` (or remove `template:` and style the cards directly).
5. Add the dashboard YAML to your Lovelace configuration (or paste the cards into an existing view).

## Entity mapping (examples)

| Original (example) | Template placeholder |
|---|---|
| `sensor.netzwerk_justdns_polster_anfragen_24_h` | `sensor.justdns_anfragen_24_h` |
| `switch.netzwerk_justdns_polster_schutz` | `switch.justdns_schutz` |
| `button.netzwerk_justdns_polster_5_min_pausieren` | `button.justdns_5_min_pausieren` |
| … | … |

The status banner logic, charts and buttons all use the same prefix so a simple search-and-replace works.

## Colors

All theme colors are defined once in the `mod-card` style block (`--pn-bg`, `--pn-accent`, etc.). Change them there to restyle the whole dashboard.

## License

Feel free to use, adapt and share.
