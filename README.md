# JustDNS Home Assistant Dashboard Template

Lovelace-Dashboard-Template für die [JustDNS Home-Assistant-Integration](https://github.com/bonderaustriaAT/justdns-homeassistant).

Alle privaten Entity-Namen wurden entfernt. Das YAML ist bereit zum Anpassen und Teilen.

## Design

Dunkles Panel mit Status-Banner, KPI-Kacheln, Steuerungs-Buttons, ApexCharts für 48-Stunden-Verlauf und Info-Karten.

## Voraussetzungen

Über HACS installieren:

- [button-card](https://github.com/custom-cards/button-card)
- [layout-card](https://github.com/thomasloven/lovelace-layout-card)
- [apexcharts-card](https://github.com/RomRider/apexcharts-card)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod)

## Einrichtung

1. JustDNS-Integration aus HACS installieren (Custom Repository: `https://github.com/bonderaustriaAT/justdns-homeassistant`).
2. Deine JustDNS-Instanz hinzufügen und die echten Entity-IDs notieren (Entwicklerwerkzeuge → Zustände). Sie enthalten meist einen Prefix basierend auf dem Eintrags-/Gerätenamen.
3. In `justdns-dashboard.yaml` jeden Vorkommen des Platzhalter-Prefix `justdns_` durch deinen echten Prefix ersetzen.
4. Die button-card-Templates `pn_kpi`, `pn_btn` und `pn_info` definieren (oder `template:` entfernen und die Karten direkt stylen).
5. Das Dashboard-YAML zu deiner Lovelace-Konfiguration hinzufügen (oder die Karten in eine bestehende Ansicht einfügen).

## Entity-Zuordnung (Beispiele)

| Original (Beispiel) | Template-Platzhalter |
|---|---|
| `sensor.netzwerk_justdns_polster_anfragen_24_h` | `sensor.justdns_anfragen_24_h` |
| `switch.netzwerk_justdns_polster_schutz` | `switch.justdns_schutz` |
| `button.netzwerk_justdns_polster_5_min_pausieren` | `button.justdns_5_min_pausieren` |
| … | … |

Die Status-Banner-Logik, Charts und Buttons nutzen alle denselben Prefix, sodass ein einfaches Suchen-und-Ersetzen ausreicht.

## Farben

Alle Theme-Farben sind einmalig im `mod-card`-Style-Block definiert (`--pn-bg`, `--pn-accent` usw.). Dort ändern, um das ganze Dashboard umzugestalten.

## Autor

Erstellt von Kevin Polster (Polster Network).

## Lizenz

Frei nutzbar, anpassbar und teilbar.
