# Splunk SOC Lab

SIEM analysis lab using **Splunk Enterprise**, built to practice the core search skills a SOC Analyst L1 uses every day: finding events, filtering noise, aggregating by host, correlating sources, and visualizing trends.

**Author:** Libiane Danielle — CompTIA Security+ (December 2026, score 765)

## Objective

Learn to answer basic triage questions from log data:

- What events exist, and where do they come from?
- Which hosts generate the most activity?
- How does event volume change over time?
- Can I correlate two log sources in a single search?

## Queries

Full file: [`queries/01-basic-queries.spl`](queries/01-basic-queries.spl)

### 1. Basic search
```spl
index=_internal | head 10
```
**SOC question:** What does raw event data look like in this index?
First step in any investigation: confirm data is flowing and understand its fields.

### 2. Filter by source
```spl
index=_internal source=*splunkd.log*
```
**SOC question:** Can I isolate one log source from the noise?
Filtering by source is how an analyst narrows an alert to the relevant system.

### 3. Aggregate by host
```spl
index=_internal | stats count by host
```
**SOC question:** Which hosts are the noisiest?
A host generating far more events than its peers can indicate misconfiguration, a failing service, or suspicious activity worth triaging.

### 4. Correlate sources with Boolean logic
```spl
index=_internal (source=*splunkd.log* OR source=*metrics.log*)
```
**SOC question:** What do two related sources show together?
Correlation across sources is how isolated events become a confirmed signal or a dismissed false positive.

### 5. Visualize volume over time
```spl
index=_internal | timechart count by source
```
**SOC question:** When did activity spike, and in which source?
Time-based visualization reveals bursts, gaps in logging, and the start of an incident window.

## Screenshots

See the [`screenshots/`](screenshots/) folder for the lab environment and query results.

## Skills Practiced

- SPL search syntax: index, source filtering, Boolean operators
- Aggregation with `stats` and visualization with `timechart`
- Reading event fields and identifying hosts and sources
- Documenting each query with the triage question it answers

## Next Steps

- Ingest Windows Event Logs and hunt for failed logons (Event ID 4625)
- Build a brute-force detection search with thresholds
- Write a full triage report from a simulated alert

---

**Last updated:** December 2026
