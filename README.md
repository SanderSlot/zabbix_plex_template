# Plex Media Server – Zabbix Template

A Zabbix 7.0 template that monitors Plex Media Server over its HTTP API
(streams, transcodes, libraries, watch history, and more).

I built this just for fun and as a Zabbix exercise to learn more about
HTTP agent items, dependent items, preprocessing, and dashboards. Not
polished or production-grade — expect rough edges.

## Use it
1. Import `template_plex_media_server.yaml` via **Data collection → Templates → Import**.
2. Link it to a host and set two macros: `{$PLEX.URL}` (e.g. `http://192.168.1.10:32400`)
   and `{$PLEX.TOKEN}` (your `X-Plex-Token`).

Tweak, break, and learn. 🙂
