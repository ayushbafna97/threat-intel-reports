# Threat Intelligence Reports · Ayush Bafna

Independent threat intelligence research on phishing, brand-impersonation and scam infrastructure.
All work is **passive OSINT**: no suspicious domain was visited directly, and every indicator is **defanged** (`example[.]com`, `1.2.3[.]4`, `user[@]domain`).

**Focus:** malicious domain infrastructure · phishing kits · lookalike domains · WHOIS / passive DNS / certificate transparency pivoting · MITRE ATT&CK mapping

## Reports

| Date | Report | What it found |
|---|---|---|
| Nov 2026 | [Immortal: Roblox Account-Theft Phishing Service](01-immortal-roblox-phishing-service.pdf) | A phishing-as-a-service panel and sister brand stealing Roblox accounts; 26 lookalike domains, 2 panels and their short-link and hosting infrastructure mapped, a "Revoke Login" trap and login tickets decoded, hosting traced to one AS |
| Nov 2026 | [Multi-Brand Crypto Wallet Phishing](02-multi-brand-crypto-wallet-phishing.pdf) | One phishing kit across 15 domains impersonating 12 wallet and exchange brands; keystroke logging of recovery phrases, live operator chat, detection rules for future domains |
| Nov 2026 | [GLS Courier-Lure Infrastructure on Tencent Cloud](03-gls-courier-lure-infrastructure.pdf) | 156 courier, parking and tax lookalike domains on one Tencent Cloud server; identical phishing kit confirmed by script hash |
| Apr 2026 | [Zorvyn: Fake-Internship Recruitment Scam](04-zorvyn-recruitment-scam.pdf) | Multi-domain fake-internship scam targeting Indian students: advance-fee fraud plus KYC data theft, domain rotation and 100+ keyword domains |
| May 2026 | [IPL-Themed Scam Infrastructure](05-ipl-themed-scam-infrastructure.pdf) | 400+ IPL domains reviewed, ~40 shortlisted: fake ticketing (incl. BookMyShow impersonation), betting IDs, prediction scams and streaming APKs |

## Method

- **Sources:** URLScan, VirusTotal, WHOIS / reverse-WHOIS, passive DNS, certificate transparency (crt.sh), Shodan, AbuseIPDB, Google Safe Browsing
- **Linking rule:** domains are linked only on signals that are hard to share by chance (same rented server, same certificate, identical kit files, same registrant). Shared registrar, CDN or ASN is treated as context, never as proof.
- **Confidence:** every judgement carries a confidence level and its basis; what is *not* established is stated explicitly.

## Disclaimer

Published for defensive research and awareness (**TLP:CLEAR**). Indicators were accurate at the time of each report; infrastructure changes quickly, so re-verify before acting. Brand names belong to their owners and are mentioned only to describe impersonation.

## Contact

[LinkedIn](https://www.linkedin.com/in/ayush-bafna-319b37169)
