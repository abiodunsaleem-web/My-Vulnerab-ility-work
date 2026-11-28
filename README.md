# Vulnerability Assessment of Northbridge Fintech Host

This project documents an unauthenticated vulnerability assessment of one internal Northbridge Fintech host, `10.0.2.3`, conducted with Tenable Nessus Essentials from a Kali Linux workstation. The report prioritises identified risks and recommends remediation; no exploitation or manual verification was performed.

## Table of Contents
- Project Overview
- Network Topology
- Tools and Technologies
- Configuration Steps
- Results and Findings
- Author

## Project Overview
The assessment aimed to identify and prioritise security weaknesses on the in-scope host and provide actionable remediation guidance. The scan ran on **16 October 2026** from 10:56 to 11:11. Credentialed checks failed, so results came from remote scanner detection only.

## Network Topology
- **Environment:** Internal network
- **Host:** `10.0.2.3`
- **Operating system:** Ubuntu 8.04 “Hardy,” kernel 2.6
- **MAC address:** `08:00:27:5C:6E:07`
- The report identified services commonly associated with ports including IRC (`6667`), AJP (`8009`), a bind shell (`1524`), rlogin (`513`), rsh (`514`), NFS (`2049`), RPC portmapper (`111`), Telnet (`23`), and X11 (`6000`). Reachability from outside the internal network was not established.

## Tools and Technologies
- **Tenable Nessus Essentials** — unauthenticated basic network scan
- **Kali Linux** — assessment workstation
- **Ubuntu 8.04** — assessed host

## Configuration Steps
1. Defined `10.0.2.3` as the sole in-scope asset; no other hosts or services were assessed.
2. Ran the Nessus scan **“Assignment world”** on 16 October 2026. Credentialed checks failed.
3. Reviewed and prioritised the scanner’s rated findings. The report states that 73 entries included **49 rated results**: 10 Critical, 7 High, 23 Medium, and 9 Low.
4. Documented remediation recommendations, including removing unnecessary services, replacing legacy cleartext protocols with SSH, restricting network access, and upgrading unsupported software.
5. Recommended treating suspected backdoors as potential indicators of compromise, reviewing the host, rotating credentials, and considering a rebuild from trusted media.
6. Recommended a follow-up vulnerability scan to confirm remediation; the report states that no rescan had been run.

## Results and Findings
The report analyses eight findings in detail:

- **Critical:** UnrealIRCd backdoor detection; Apache Tomcat AJP “Ghostcat” exposure; unauthenticated bind shell.
- **High:** rlogin and rsh enabled; world-readable NFS shares.
- **Medium:** Weak SSL/TLS configuration; unencrypted Telnet.
- **Low:** X11 exposure and ICMP timestamp disclosure.

The report identifies unsupported Ubuntu 8.04, legacy services, and weak TLS settings as underlying risk factors. It recommends addressing Critical findings immediately, followed by High, Medium, and Low findings according to the stated remediation targets.

**Validation caveat:** The report’s detailed findings section says results were **not validated** because credentialed checks failed and no manual verification was performed. However, its findings table labels them **Confirmed**. This discrepancy should be resolved before treating the findings as independently verified.

## Author
**Salim A. Muftau**
- **LinkedIn:** [linkedin.com/in/salim-muftau-632a261bb](https://www.linkedin.com/in/salim-muftau-632a261bb)
- **Email:** [abiodunsaleem@gmail.com](mailto:abiodunsaleem@gmail.com)
