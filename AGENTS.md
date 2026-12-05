# hkcourtbuddy-data: agent notes

- Data feed: `publish-feed` (.github/workflows/publish.yml) self-chains every ~10 min; `watchdog.yml` restarts it if the feed is stale.
- Failure alerts: the workflow posts to ntfy.sh topic `sandolife-hkcourtbuddy-dfcaf1c5bb` on the first failure of an outage (no secrets; the topic name is the secret, do not publish it).
- When you finish or hit a failure while working on this repo, notify the owner at the same ntfy topic (`curl -d "msg" https://ntfy.sh/sandolife-hkcourtbuddy-dfcaf1c5bb`). Telegram secrets live only in `sandolife-rss` and the chat there is the public channel: do not use it for alerts.
- Known failure mode: LCSD (smartplay.lcsd.gov.hk) resets TLS (`SSLEOFError`) from the WireGuard exit IP, and returns `code=error` to the plain GitHub runner IP. Fix = new HK `WG_CONFIG` secret. Do not remove the VPN step.
