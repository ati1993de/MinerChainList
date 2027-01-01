# MinerChainList

**Discover proof-of-work networks. Compare mining pools. Submit your own infrastructure.**

[![Directory](https://img.shields.io/badge/Website-MinerChainList-35cdb4?style=flat-square)](https://minerchainlist.com/)
[![Pool operators](https://img.shields.io/badge/Pool%20operators-Submit%20a%20pool-ffc46b?style=flat-square)](https://minerchainlist.com/submit/pool)
[![Public API](https://img.shields.io/badge/API-JSON-5599e8?style=flat-square)](https://minerchainlist.com/api/v1/pools)
[![Status](https://img.shields.io/badge/Data%20status-View-13896f?style=flat-square)](https://minerchainlist.com/status)

[English](#english) · [Deutsch](#deutsch) · [API examples](docs/API.md) · [Community feedback](https://github.com/ati1993de/MinerChainList/issues)

## English

[MinerChainList.com](https://minerchainlist.com/) is a public technical directory for miners, pool operators and proof-of-work projects. It aggregates publicly available network and pool endpoint metrics, with sample timestamps and source transparency. It does not rent hashrate, operate your wallet or guarantee mining rewards.

| Explore | What you will find |
|---|---|
| [Coin networks](https://minerchainlist.com/coins) | Algorithms, chain metrics and official project links |
| [Mining pools](https://minerchainlist.com/pools) | Payout models, fees, Stratum endpoints and reported metrics |
| [Data status](https://minerchainlist.com/status) | Availability and freshness of observed data |
| [Widgets](https://minerchainlist.com/widgets) | Embeddable directory widgets |
| [Submit a pool](https://minerchainlist.com/submit/pool) | Official application for pool operators |
| [Submit a coin](https://minerchainlist.com/submit/coin) | Official application for project teams |

### Run a mining pool? Apply for a listing.

1. Open the **[official pool submission form](https://minerchainlist.com/submit/pool)**.
2. Provide the supported network, pool name, website, public Stratum endpoint, payout scheme, fee and region.
3. Include a publicly accessible, read-only JSON statistics API if available. An application can also be reviewed without automatically collected metrics.
4. Review the current submission terms and any applicable fee shown by the site. Submit through the official form, not a public GitHub comment.
5. The directory reviews submissions before listing them. A submission does not guarantee publication, placement, uptime, or a recommendation.

As of 1 January 2027, the site shows a review fee of 1,000 VMESH (six confirmations) or €9.90 via manual PayPal Goods & Services. Check the form for current terms. Payment unlocks manual review, not guaranteed listing.

Never send a private key, seed phrase, RPC password, API token, login link, or private network address. Do not put private contact or payment details into public issues.

### Data you can trust—and limitations

- Actual endpoint observations carry a sampling timestamp. The response-generation time is not the observation time.
- A zero miner count is different from an unavailable or unsupported measurement. Older samples are not proof that a pool is currently online.
- Pool hashrates, fees and payout models are reported or documented by their respective operators; they are not independently audited performance guarantees. Featured/sponsored placement is identified separately from data observations.
- MinerChainList is operated by Varga-Tech; related services, including MiningHashPool and MiningHashRent, are affiliated projects, not independent endorsements. Verify pool details yourself before configuring a miner.

### Developers & community

The [public API guide](docs/API.md) includes read-only endpoints and examples. Use [GitHub Issues](https://github.com/ati1993de/MinerChainList/issues) to report inaccurate public metrics, broken links, accessibility issues, or suggest directory improvements. Operators should submit new listings through the official form.

This repository contains **public documentation and feedback**, not the production server, credentials, data store or payment implementation.

## Deutsch

[MinerChainList](https://minerchainlist.com/) ist ein öffentliches technisches Verzeichnis für Proof-of-Work-Netzwerke und Mining-Pools. Vergleiche Poolgebühren, Auszahlungsmodelle, Stratum-Endpunkte und veröffentlichte Messdaten. Fehlende oder alte Daten sind kein Nachweis für aktuelle Aktivität. Mining-Erträge sind nicht garantiert.

**Betreiber eines Mining-Pools?** Nutze das [offizielle Einreichungsformular](https://minerchainlist.com/submit/pool). Gib Coin/Netzwerk, Poolname, öffentliche Webseite, Stratum-Endpunkt, Auszahlungsmodell, Gebühr, Region und optional eine öffentliche Read-only-JSON-API an. Beachte die auf der Webseite angezeigten Einreichungsbedingungen und gegebenenfalls Gebühren. Jede Aufnahme wird geprüft; eine Bewerbung ist keine automatische Freischaltung.

Coin-Entwickler können ihre Projekte über [Coin einreichen](https://minerchainlist.com/submit/coin) vorstellen. Eine Übersicht über die Aktualität der Daten findest du unter [Datenstatus](https://minerchainlist.com/status). Feedback, Fehler und Ideen sind über [GitHub Issues](https://github.com/ati1993de/MinerChainList/issues) willkommen. Private Kontaktdaten, Schlüssel und Zugangsdaten gehören nicht in öffentliche Issues.

Das Repository dient der Dokumentation und Community. Der produktive Backend-Quellcode, Datenbanken und Zugangsdaten werden hier nicht veröffentlicht.

---

Official website: **[minerchainlist.com](https://minerchainlist.com/)** · Operated by Varga-Tech · Mining data for information, not financial advice.
