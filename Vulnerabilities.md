# Vulnerabilities

**English** · [Deutsch](Schwachstellen-de)

Infravo matches two sources against the installed software and shows the matches together under **Software → Vulnerabilities** and in the dashboard widget.

## BSI security advisories

- `advisories:sync` loads the CERT-Bund (WID) advisories every 15 minutes and links them to the software by fuzzy matching of product names.
- The advisories are enriched with exploitation data: actively exploited according to CISA KEV, and exploitation probability according to FIRST EPSS.
- A match is **urgent** if it is rated "high" or "critical", has a KEV entry, or has an EPSS of 0.5 or more.

## CVE catalog

**Software → CVE catalog** lists the CVEs with CVSS score, KEV and ransomware flags and EPSS. Tabs: All, Actively exploited, Affects us, Critical. The detail page shows the KEV action and due date, the affected versions and the matches. The catalog is read-only, also via API and MCP.

- **Import:** `vulnerabilities:sync` runs daily at 06:15. The first run loads the last 120 days and every CVE in the KEV catalog; later runs only load changes since the last run. CIRCL adds vendor and product when NVD has not analyzed a CVE yet; EPSS adds the exploitation probability.
- **Retention:** CVEs older than one year are removed unless they are exploited or have matches.
- **Matching:** by vendor and product (stricter than for the BSI names) and, where the version data allows it, against the installed versions. Matches already covered by a BSI advisory are skipped.
- **Unclear version:** if it cannot be determined whether the installed version is affected, a match is only created for urgent CVEs (KEV, CVSS 9.0 or higher, or EPSS 0.5 or higher). Open matches with an unclear version and no task disappear again once the CVE is no longer urgent.
- **Settings:** **Settings → Software** with "Load CVEs from NVD and CIRCL" and an optional NVD API key (free at nvd.nist.gov; without a key, loading is slower). The key is stored encrypted.

## Tasks and notifications

Urgent matches from both sources create a task "Check vulnerability" with the affected devices and an e-mail to the IT role. Actively exploited or critical matches get priority "urgent" and a three-day deadline, the others priority "high" and 14 days. This also applies to old CVEs that are newly added to the KEV catalog. The automatic tasks can be turned off in the settings. KEV deadlines also appear in the [calendar](Calendar).
