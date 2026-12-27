# JustDNS Dashboard Vorlage

Fertiges Dashboard für die JustDNS-Integration in Home Assistant: Statusbalken, Kennzahlen,
Schutz und Pausen, Verlaufsdiagramme und Updates.

## Voraussetzungen

JustDNS-Integration und diese Karten aus HACS:

- button-card
- card-mod
- layout-card
- apexcharts-card

## Einrichtung

1. `justdns-dashboard-voll.yaml` in einem Texteditor öffnen.
2. Dein Präfix unter **Entwicklerwerkzeuge → Zustände** nachsehen.
   Beispiel: Aus `switch.netzwerk_zuhause_schutz` wird `netzwerk_zuhause_`.
3. Überall `justdns_` durch dieses Präfix ersetzen. `update.justdns` (ohne Unterstrich) bleibt.
4. Neues Dashboard anlegen, Raw-Konfigurationseditor öffnen, **alles** durch die ganze Datei ersetzen.
   Der Abschnitt `button_card_templates` muss mit dabei sein.

## Hinweise

Dies ist eine YAML-Vorlage, keine HACS Custom Card. Sie wird nicht über HACS installiert.
Die Entitätsnamen entsprechen einer deutschsprachigen Einrichtung; bei anderer Sprache ggf. anpassen.
