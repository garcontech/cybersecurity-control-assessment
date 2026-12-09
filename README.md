# Cybersecurity Control Assessment

## Project overview
A hands-on personal cybersecurity assessment completed on December 8, 2026, using Wireshark, Windows security tools and Microsoft Excel. The objective was to evaluate selected security configurations, document evidence, remediate an identified logging gap and validate sampled encryption parameters.

## Tools and methodology
- Wireshark: inspected TLS Server Hello fields, negotiated versions and cipher suites; exported selected packet records for analysis.
- Windows Defender Firewall and `netsh`: reviewed all three firewall profiles, default policies and logging settings; applied and retested logging changes.
- PowerShell (`Get-MpComputerStatus`): reviewed endpoint protection indicators and signature freshness.
- Excel: documented four controls, reconciled record counts, checked duplicate packet IDs and missing values, and summarized cipher suites.

## Control assessment results
| Control | Initial finding | Final outcome |
|---|---|---|
| Encryption in transit | Initial sample: TLS 1.3, AES-256-GCM, X25519 | Pass — sampled parameters |
| Firewall protection | Domain, Private and Public profiles enabled; inbound blocked by default | Pass — configuration |
| Endpoint protection | Protection indicators enabled; signatures updated within 24 hours | Pass — configuration |
| Firewall logging | Allowed and dropped logging disabled; 4,096 KB capacity | Remediated — both logging settings enabled, capacity increased to 16,384 KB, recent ALLOW records observed |

The logging capacity was a proposed personal-lab baseline, not a regulatory requirement. DROP record generation was not verified.

## Expanded TLS analysis
The documented capture contained 50,555 packets. A Server Hello display filter yielded 223 packet records for Excel analysis.

| Metric | Result |
|---|---:|
| TLS 1.3 | 214 (95.96%) |
| TLS 1.2 protocol label | 9 (4.04%) |
| AES-128-GCM | 135 (60.54%) |
| AES-256-GCM | 88 (39.46%) |
| Duplicate packet IDs | 0 |
| Missing cipher suites | 0 |
| Missing supported-version fields | 9, all associated with TLS 1.2 labels |
| Cipher count discrepancy | 0 |
| TLS 1.2 ECDHE/GCM cipher pattern | 9 of 9 |

## Evidence files
- [Control assessment workbook](Cybersecurity_Control_Assessment_Public.xlsx): control objectives, expected configurations, initial evidence, corrective actions, retest results and limitations.
- [Sanitized TLS analysis workbook](TLS_Expanded_Analysis_Sanitized.xlsx): 223 packet records with packet ID, protocol, cipher suite and supported version, plus a formula-based validation summary.

The public TLS workbook was reconstructed from the original analysis to exclude network addresses, hostnames, timing, packet lengths and packet information fields. Raw captures, logs and CSV exports are not published.

## Scope and limitations
This was a point-in-time personal lab, not an enterprise audit or a compliance certification. Packet records are not necessarily unique connections. TLS 1.2 classification relies on protocol labels and cipher suite evidence. Certificate trust, complete session security, actual PII exposure, individual firewall rule enforcement and malware detection effectiveness were not assessed. Configuration changes and observations are documented from the lab; raw captures and logs are not included for independent reproduction.

## Authorship
Hands-on assessment performed by Gibson Garcon with AI-assisted technical guidance, evidence review, sanitization and documentation. The project demonstrates applied foundational cybersecurity and data analysis skills, not professional audit experience or independently assessed mastery.
