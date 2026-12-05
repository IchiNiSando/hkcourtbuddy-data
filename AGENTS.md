# hkcourtbuddy-data: agent notes

- Data feed: `publish-feed` (.github/workflows/publish.yml) self-chains every ~10 min; `watchdog.yml` restarts it if the feed is stale.
- Failure alerts: the workflow posts to ntfy.sh topic `sandolife-hkcourtbuddy-dfcaf1c5bb` on the first failure of an outage (no secrets; the topic name is the secret, do not publish it).
- When you finish or hit a failure while working on this repo, notify the owner at the same ntfy topic (`curl -d "msg" https://ntfy.sh/sandolife-hkcourtbuddy-dfcaf1c5bb`). Telegram secrets live only in `sandolife-rss` and the chat there is the public channel: do not use it for alerts.
- VPN exit: the `WG_CONFIG` secret is the Surfshark **Macau** (`mo-mfm`) config. Since 2026-12-03 LCSD (smartplay.lcsd.gov.hk) resets TLS (`SSLEOFError`) from the Surfshark Hong Kong exit range (`hk-hkg`) and returns `code=error` to the plain GitHub runner IP; Macau exits are accepted. If the feed goes stale again, test another exit with a `WG_CONFIG_TEST` secret and a temporary diag workflow. Do not remove the VPN step. Surfshark downloads have a placeholder `PrivateKey`: fill it in yourself, never print it.
