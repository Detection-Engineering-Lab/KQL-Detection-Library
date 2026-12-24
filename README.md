# 🔍 Detection Engineering Lab

**KQL hunting queries and detection rules for Microsoft Sentinel and Defender XDR, mapped to MITRE ATT&CK, with tuning notes.**

---

## 👨‍💻 About the author

**Akshay J. Pol** | Senior Security Analyst | Incident Response · EDR/XDR · SIEM Engineering · AI Security
📍 Navi Mumbai, India (open to remote)
📧 akshaypol65@gmail.com
🔗 LinkedIn: _add your profile URL here_

I have 8+ years in SOC operations, EDR/XDR and SIEM engineering, including IBM QRadar use-case engineering and tuning, SentinelOne MDR incident response, and agentic AI security. This repository is where I build and document KQL detection content as I extend that experience into the Microsoft Sentinel and Defender stack.

> **Transparency note:** content here is developed in a lab environment using synthetic or authorized data only. All queries are currently **untested**: they are written from my understanding of each technique and have not yet been run against real or simulated telemetry. Nothing in this repository comes from client or production environments.

---

## 🎯 Purpose

- Build reusable, documented detection and hunting queries in KQL
- Treat each query as a detection engineering artifact: hypothesis, ATT&CK mapping, expected false positives, tuning guidance
- Translate proven SIEM use-case and tuning practices (QRadar reference sets, exclusions, thresholds) into KQL equivalents (watchlists, allow-lists, summarize thresholds)

## 📂 Repository structure

```
detection-engineering-lab/
├── authentication/     Sign-in abuse, brute force, anomalous logons
├── endpoint/           LOLBin abuse, credential access
├── threat-hunting/     BYOVD and security-tool tampering hunts
├── network/            (planned) suspicious outbound connections, C2 patterns
└── docs/               BYOVD notes and write-ups
```

## 🗺️ MITRE ATT&CK coverage

| Technique | Area | Query | Status |
|---|---|---|---|
| T1105, T1218 LOLBin downloaders (certutil, bitsadmin, curl) | endpoint | `lolbin-downloader-certutil-bitsadmin-curl.kql` | 📝 Untested |
| T1036.003 Renamed system utilities | endpoint | `lolbin-renamed-system-binaries.kql` | 📝 Untested |
| T1566.001, T1218, T1059 Office spawning LOLBins | endpoint | `lolbin-office-spawning-proxy-execution.kql` | 📝 Untested |
| T1003.001 LSASS dump (comsvcs, procdump) | endpoint | `lolbin-lsass-dump-comsvcs-procdump.kql` | 📝 Untested |
| T1218.005 / .010 / .011 Mshta, Regsvr32, Rundll32 | endpoint | `lolbin-regsvr32-mshta-remote-script.kql` | 📝 Untested |
| T1068, T1105 Driver file dropped in user path | threat-hunting | `byovd-sys-file-dropped-user-path.kql` | 📝 Untested |
| T1068, T1543.003 Driver loaded from user path | threat-hunting | `byovd-driver-load-user-writable-path.kql` | 📝 Untested |
| T1543.003, T1068 Kernel service creation | threat-hunting | `byovd-kernel-service-creation.kql` | 📝 Untested |
| T1068 Known vulnerable driver hash match | threat-hunting | `byovd-known-vulnerable-driver-hash-match.kql` | 📝 Untested |
| T1562.001 Security tool tampering commands | threat-hunting | `byovd-security-tool-tampering-commands.kql` | 📝 Untested |
| T1068 + T1562.001 Driver load then tamper (correlation) | threat-hunting | `byovd-driver-load-then-tamper-correlation.kql` | 📝 Untested |

**Status key:** 📝 Untested (written, not yet run in a lab) · ✅ Tested (run against simulated activity) · 🔜 Planned

## 🧾 Query standard

Every query file starts with a header (title, MITRE mapping, hypothesis, data source, known false positives, tuning, status) so it can be reviewed, tuned and reused.

## 🚀 How to use

1. Open **Defender XDR → Advanced Hunting**, or **Microsoft Sentinel → Logs**.
2. Paste a query. In Sentinel, replace `Timestamp` with `TimeGenerated` where needed.
3. Adjust the time window and exclusions for your environment.
4. Validate the results, then decide whether to promote the query to a custom detection or analytics rule.

Check column names against your schema with `<TableName> | getschema`, as they can change. **Always test in a non-production environment first.**

## 📈 Roadmap

- [ ] Test queries in a lab and update their status
- [ ] Identity: Entra ID sign-in anomalies
- [ ] Email: phishing-related hunts using `EmailEvents`
- [ ] Case study: converting a QRadar use case into a KQL analytics rule

## 📌 Disclaimer

For education and knowledge sharing. Queries are provided as-is with no warranty and must be tested and tuned before any production use. Only sanitized, synthetic or explicitly authorized content is published. No client, employer or production data is included.

## 📄 License

MIT. See [LICENSE](LICENSE).
