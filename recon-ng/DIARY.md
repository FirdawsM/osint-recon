# Recon-ng diary

Commands, results and fixes from my Recon-ng sessions, kept so I can repeat them.
Only run against domains I own or have written permission (RoE) to test.

## Setup (one time)

```
recon-ng
marketplace refresh
marketplace install recon/domains-hosts/certificate_transparency
marketplace install recon/domains-hosts/hackertarget
marketplace install recon/domains-hosts/netcraft
marketplace install recon/domains-hosts/mx_spf_ip
marketplace install recon/hosts-hosts/resolve
marketplace install reporting/html
```

## Each target

```
workspaces create <target-name>
db insert domains target.com~        # the trailing ~ leaves the notes column empty
show domains
modules load recon/domains-hosts/hackertarget
run
show hosts
```

Order: find hosts (hackertarget, netcraft, mx_spf_ip, certificate_transparency), then `resolve`, then report.

## Report

```
shell mkdir -p /home/kali/recon
modules load reporting/html
options set CREATOR <name>
options set CUSTOMER <client>
options set FILENAME /home/kali/recon/report.html
run
```

Open with `firefox /home/kali/recon/report.html`.

## Reproduce a whole run

`recon-ng -r recon-ng/practice.rc`

## Problems and fixes

| Symptom | Cause | Fix |
|---|---|---|
| `Columns and values length mismatch` | `domains` table has several columns | `db insert domains example.com~` |
| `Source contains no input` | domains table empty | insert the domain first |
| crt.sh `Read timed out` | crt.sh is slow or overloaded | `back`, `options set TIMEOUT 30`, retry later |
| `Expecting value: line 1 column 1` (ssl_san, whois_pocs) | service returned non-JSON; module is old | skip the module |
| Report: `No such file or directory` | output folder missing | `shell mkdir -p /home/kali/recon` |
| `bing_domain_web` returns nothing | scraper broken by Bing changes | use CT-based modules instead |
| `run` hit the wrong module | prompt shows the loaded module | check the prompt before `run` |
| `dig` times out to 10.0.2.3 | VirtualBox NAT resolver not answering | `nmcli connection modify "Wired connection 1" ipv4.dns "1.1.1.1 8.8.8.8" ipv4.ignore-auto-dns yes`, then `nmcli connection up "Wired connection 1"` |

## Notes

- `whois_pocs` queries ARIN (North America). On example.com it returned placeholder contacts, not real findings. Don't report them. For Kenyan targets use `whois` (AFRINIC) instead.
- Modules marked K in `marketplace search` need API keys: `keys add shodan_api <key>`.
- Hosts on 185.199.108-111.153 are GitHub Pages: check CNAMEs for takeover risk.
- Report timestamps are UTC, not Nairobi time. Note the time zone in the evidence log.

## Session log

### 2026-12-17 - practice (h4cker.org, example.com)
- hackertarget: 19 hosts for h4cker.org
- netcraft: 3 hosts
- mx_spf_ip: Mailgun MX; SPF `include:mailgun.org ~all` (softfail)
- certificate_transparency: worked after TIMEOUT 30 for example.com; failed for h4cker.org
- ssl_san and whois_pocs (h4cker.org): non-JSON errors
- Report generated: 25 hosts, 37 contacts (contacts were placeholder noise)

### 2026-12-17 (later) - practice rerun
- certificate_transparency worked for h4cker.org: 1570 raw hits, only github.h4cker.org and www.h4cker.org were new
- resolve: apex h4cker.org maps to GitHub Pages IPs 185.199.108-111.153; the two new hosts had no A record (check CNAMEs with dig)
- mx_spf_ip leaves empty host rows; remove with `db delete hosts <rowid>`
- github.h4cker.org / www.h4cker.org: checked with dig @8.8.8.8 (result: NXDOMAIN), not a takeover candidate
