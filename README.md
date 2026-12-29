# SOC & Cybersecurity Portfolio

Hands-on Security Operations Center (SOC) lab work by **Libiane Danielle**, focused on SIEM analysis, alert triage, log investigation, and clear incident documentation.

**Certification:** CompTIA Security+ (passed December 2026, score 765)
**Background:** Law degree with GRC, privacy, and compliance experience
**Target roles:** SOC Analyst L1 · Security Analyst Junior · GRC / Compliance Analyst

## Projects

### 1. Splunk SOC Lab

SIEM analysis using Splunk Enterprise: searching and filtering events, aggregating with `stats`, correlating sources with Boolean logic, and visualizing event volume over time with `timechart`.

**Location:** [`01-splunk-soc-lab/`](01-splunk-soc-lab/)

**Content:**
- 5 documented SPL queries with explanations
- Screenshots of the lab environment and results
- Investigation notes: what each query answers and why it matters in triage

## Skills Demonstrated

| Skill | Evidence in this repository |
| --- | --- |
| SIEM search and filtering | SPL queries against Splunk internal indexes |
| Event aggregation | `stats count by host` to identify noisy or anomalous hosts |
| Source correlation | Boolean OR across `splunkd.log` and `metrics.log` |
| Trend visualization | `timechart count by source` to spot spikes over time |
| Alert triage mindset | Each query documented with the SOC question it answers |
| Security fundamentals | CompTIA Security+ concepts applied to log analysis |

## How I Approach an Alert

1. **Validate** — Is the event real, expected, or a false positive?
2. **Scope** — Which hosts, users, and time window are involved?
3. **Correlate** — Do other sources confirm or contradict the signal?
4. **Classify** — Map the behavior to MITRE ATT&CK where applicable.
5. **Document** — Record evidence, conclusion, and recommended action.
6. **Escalate** — Hand over with context when severity or scope requires it.

## Roadmap

- [ ] Windows Event Log investigation: failed logons and account lockouts
- [ ] Phishing email triage case with headers and indicators
- [ ] Microsoft Sentinel / Defender XDR lab with KQL queries
- [ ] Full incident report from detection to recommendation

## Related Portfolios

- Help Desk / IT Support: Active Directory, ticketing, troubleshooting
- Privacy & Compliance Toolkit: LGPD, GDPR, and CCPA checklists and templates

---

**Author:** Libiane Danielle
**Last updated:** December 2026
