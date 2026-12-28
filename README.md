# Setiabudhi21

Security researcher. Life is about continuous learning.

## Published security advisories

### Pi-hole (4)

- **Core** — [GHSA-83v3-2gr8-2982](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-83v3-2gr8-2982) — SysV init script gave FTL's capabilities to every local user — CVSS 4.4 Medium — fixed in [Core v6.7](https://github.com/pi-hole/pi-hole/releases/tag/v6.7), published 20 Dec 2026 — [write-up](https://github.com/setiabudhi21/pihole-core-sysv-ftl-capabilities)
- **Web** — [GHSA-hvwr-4qf7-6223](https://github.com/pi-hole/web/security/advisories/GHSA-hvwr-4qf7-6223) — Stored HTML injection in versions footer — CVSS 2.8 Low — fixed in [Web v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2), published 20 Dec 2026 — [write-up](https://github.com/setiabudhi21/pihole-web-versions-footer-html-injection)
- **Web** — [GHSA-g47g-4gqx-cmf6](https://github.com/pi-hole/web/security/advisories/GHSA-g47g-4gqx-cmf6) — Stored HTML injection in DHCP leases table — CVSS 2.8 Low — fixed in [Web v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2), published 20 Dec 2026 — [write-up](https://github.com/setiabudhi21/pihole-web-dhcp-leases-html-injection)
- **FTL** — [GHSA-gf3w-7wxc-j4qx](https://github.com/pi-hole/FTL/security/advisories/GHSA-gf3w-7wxc-j4qx) — Custom DNS list created world-writable (0666) on SysV installs — CVSS 2.5 Low — fixed in [FTL v6.9.1](https://github.com/pi-hole/FTL/releases/tag/v6.9.1), published 20 Dec 2026 — [write-up](https://github.com/setiabudhi21/pihole-ftl-custom-dns-world-writable)

### Karakeep (3)

- [GHSA-jwrw-6pf3-jh68](https://github.com/karakeep-app/karakeep/security/advisories/GHSA-jwrw-6pf3-jh68) — Unbounded body buffering in browserless crawl (DoS) — CVSS 6.5 Medium — published 6 Dec 2026
- [GHSA-27f4-j3r9-rx97](https://github.com/karakeep-app/karakeep/security/advisories/GHSA-27f4-j3r9-rx97) — Unbounded body buffering in RSS feed fetch (DoS) — CVSS 6.5 Medium — published 6 Dec 2026
- [GHSA-436r-8p59-w4c3](https://github.com/karakeep-app/karakeep/security/advisories/GHSA-436r-8p59-w4c3) — Unbounded bookmark text and note size (database bloat / DoS) — CVSS 4.3 Medium — published 6 Dec 2026

### ntfy (1)

- [GHSA-7xx5-g7x3-8c3r](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-7xx5-g7x3-8c3r) — Email header injection via `{message}` placeholder in message title — CVSS 4.3 Medium — fixed in v2.38.4, 9 Dec 2026

### Meilisearch (1)

- [Write-up](https://github.com/setiabudhi21/meilisearch-api-key-log-disclosure) — Low-privileged `metrics.get` API key could read remote/export API keys from debug logs — reported 26 Nov 2026, fixed in [v1.60.0](https://github.com/meilisearch/meilisearch/releases/tag/v1.60.0) ([PR #6771](https://github.com/meilisearch/meilisearch/pull/6771)), 7 Dec 2026

### MLflow (1)

- [Write-up](https://github.com/setiabudhi21/mlflow-otlp-unbounded-span-count) — Unbounded span count per OTLP trace-ingestion request (CWE-400) — reported 24 Nov 2026, accepted 30 Nov 2026, fixed in [v3.19.0](https://github.com/mlflow/mlflow/releases/tag/v3.19.0) ([PR #28285](https://github.com/mlflow/mlflow/pull/28285)), 21 Dec 2026

### BlueWallet (1)

- [Write-up](https://github.com/setiabudhi21/bluewallet-price-widget-wipes-preferences) — Removing the last Android price widget wiped all app preferences, including the Do-Not-Track opt-out — reported 26 Nov 2026, fixed in [v8.0.5](https://github.com/BlueWallet/BlueWallet/releases/tag/8.0.5) ([PR #9174](https://github.com/BlueWallet/BlueWallet/pull/9174)), 22 Dec 2026

Credited as reporter on the advisories above; the Meilisearch, MLflow and BlueWallet write-ups document their disclosure timelines.

## Contact

- Email: [setiabudhi2103@gmail.com](mailto:setiabudhi2103@gmail.com)

## ☕ Support My Work

If you find my security research or responsible disclosures valuable, you're welcome to support my independent work with a small voluntary donation.

There is absolutely no obligation. Your appreciation and commitment to improving security are already more than enough.

- USDT / USDC (EVM networks): `0xdf3ceca46ae0c4040fef0c91e5b97e2515ae7b99`
- ETH (Ethereum and supported EVM networks): `0xdf3ceca46ae0c4040fef0c91e5b97e2515ae7b99`
- SOL / USDT (Solana): `GejG72LJo9QQy7vvAxn11v78rMVGyHQ15e55ZBttt3ny`
- USDT (TRON / TRC20): `THbv9nUAson4y1i6Jv84bymUG4hScFYHWf`
