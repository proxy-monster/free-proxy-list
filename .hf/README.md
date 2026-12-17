---
license: mit
pretty_name: Free Proxy List (HTTP, HTTPS, SOCKS4, SOCKS5), tested
language:
- en
size_categories:
- n<1K
tags:
- proxies
- free-proxy
- proxy-list
- socks5
- socks4
- http-proxy
- web-scraping
- network
configs:
- config_name: all
  default: true
  data_files: all.csv
- config_name: http
  data_files: protocols/http.csv
- config_name: https
  data_files: protocols/https.csv
- config_name: socks4
  data_files: protocols/socks4.csv
- config_name: socks5
  data_files: protocols/socks5.csv
---

# Free Proxy List: HTTP, HTTPS, SOCKS4 and SOCKS5, tested

Public proxies collected from the internet and **tested by [proxy.monster](https://proxy.monster/free-proxy-list/?utm_source=huggingface&utm_medium=dataset&utm_campaign=free-proxy-list)**: only the proxies that answered the last check, with protocol, country, anonymity level, latency and uptime.

> [!WARNING]
> **These proxies are run by strangers, not by proxy.monster.** Whoever runs a public proxy can see, log and change unencrypted traffic. Never send a password, a card number or a login through them. Most stop answering within hours: use the files for research, statistics and quick tests on public pages.

```python
from datasets import load_dataset

ds = load_dataset("proxy-monster/free-proxy-list", "socks5", split="train")
elite = ds.filter(lambda r: r["anonymity"] == "elite")
print(elite[0])  # {'ip': ..., 'port': ..., 'protocol': 'socks5', 'country': ..., 'latency_ms': ..., ...}
```

## Source and freshness

- **Source of truth:** [github.com/proxy-monster/free-proxy-list](https://github.com/proxy-monster/free-proxy-list), rebuilt every few minutes. This dataset is a **daily snapshot** mirrored from it (the Hugging Face commit history keeps the earlier days).
- **Live list and API** (no key, CORS open): [proxy.monster/free-proxy-list](https://proxy.monster/free-proxy-list/?utm_source=huggingface&utm_medium=dataset&utm_campaign=free-proxy-list), e.g. `https://proxy.monster/free-proxy-list/data/all.json`.

## Files and columns

| Config | File | Content |
|---|---|---|
| `all` | `all.csv` | Every working proxy |
| `http`, `https`, `socks4`, `socks5` | `protocols/<protocol>.csv` | One protocol |

`countries/` and `anonymity/` hold the same rows split by ISO country code and anonymity level, in `.csv`, `.json` and `.txt`.

| Column | Meaning |
|---|---|
| `ip`, `port` | Proxy address |
| `protocol` | `http`, `https`, `socks4`, `socks5` |
| `country` | ISO 3166-1 alpha-2 code of the exit IP (empty when unknown) |
| `anonymity` | `elite` (hides that it is a proxy), `anonymous` (hides your IP), `transparent` (forwards your IP) (empty when unknown) |
| `latency_ms` | Response time at the last check |
| `uptime` | Percentage of recent checks the proxy answered |
| `checked_at` | Unix time of the last check |
| `last_seen` | Unix time the proxy was last seen working (may be empty) |

## Need proxies that stay up?

A public proxy is shared with everyone who found it. [proxy.monster](https://proxy.monster/?utm_source=huggingface&utm_medium=dataset&utm_campaign=free-proxy-list) runs private residential, static ISP, datacenter and IPv6 proxies, HTTP(S) and SOCKS5, sign-up with an e-mail only. Also from proxy.monster on Hugging Face: [Proxy Provider KYC Index](https://huggingface.co/datasets/proxy-monster/proxy-provider-kyc-index).

## License

[MIT](https://github.com/proxy-monster/free-proxy-list/blob/main/LICENSE), without any guarantee: the files show what the checker saw at the time of the snapshot.
