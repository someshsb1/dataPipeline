# Week 5: Data Pipeline Maintenance

## 🚀 Pipeline Overview & Responsibilities

| Business Area | Pipeline Purpose                                | Primary Owner | Secondary Owner |
|---------------|--------------------------------------------------|---------------|------------------|
| **Profit**    | Unit-level profit for experiments                | Alice         | Bob              |
| **Profit**    | Aggregate profit reporting to investors          | Bob           | Alice            |
| **Growth**    | Aggregate growth reporting to investors          | Charlie       | Dana             |
| **Growth**    | Daily growth metrics for experiments             | Dana          | Charlie          |
| **Engagement**| Aggregate engagement reporting to investors      | Alice         | Dana             |

---

## 📅 On-Call Schedule (4-Person Rotation)

- **Team Members**: Alice, Bob, Charlie, Dana
- **Rotation Cadence**: Weekly
- **Holidays**:
  - Use [US Federal Holidays](https://www.opm.gov/policy-data-oversight/pay-leave/federal-holidays/) as the basis
  - Swap or skip weeks during major holidays (e.g. Thanksgiving, Christmas)

| Week            | On-Call Person |
|-----------------|----------------|
| July 7–13       | Alice          |
| July 14–20      | Bob            |
| July 21–27      | Charlie        |
| July 28–Aug 3   | Dana           |
| Aug 4–10        | Alice          |
| *... continues in cycle* |

- **Escalation**: Primary handles issues first. If unreachable after 30 mins, secondary owner steps in.

---

## 📘 Runbooks

### 1. 📈 Aggregate Profit Reporting Pipeline

**Description**: Reports total profit to stakeholders & investors. Runs daily and rolls up unit-level data.

**Potential Issues**:
- Downstream DB outages (Postgres, Redshift, etc.)
- Data skew or delayed batch arrivals
- Missing dimension joins (e.g., product pricing)
- Unexpected nulls due to upstream schema changes

---

### 2. 💰 Unit-Level Profit (Experimental)

**Description**: Used by data scientists for fine-grained analysis. Updated hourly.

**Potential Issues**:
- Kafka topic delay or malformed payloads
- Inconsistent currency/FX mappings
- Incomplete product catalog ingestion
- Timezone confusion leading to negative profits

---

### 3. 📊 Aggregate Growth Reporting

**Description**: Daily snapshot of company’s growth sent to executive dashboards.

**Potential Issues**:
- Out-of-sync user activity tracking (event time drift)
- Deduplication errors leading to overcounts
- Bugs in customer segmentation logic
- Slow materialization of daily partitions

---

### 4. 📈 Daily Growth for Experiments

**Description**: Provides granular growth metrics for AB tests and experimentation platform.

**Potential Issues**:
- High-volume experiment arms might cause pipeline retries
- Sampling logic misconfigurations
- Missing traffic source attribution fields

---

### 5. 🧠 Aggregate Engagement Reporting

**Description**: Measures DAU, retention, and time-on-site. Delivered to investor-facing dashboards.

**Potential Issues**:
- Clickstream ingestion failure (e.g., broken tracking pixel)
- Session stitching errors (cross-device handling)
- Anomalous spikes due to bot traffic
- Time-series aggregation lag due to long lookback windows

---

## ✅ Summary

- Owners are assigned with backups for all pipelines
- On-call rotation covers weekends and holidays fairly
- Runbooks detail expected pipeline failures to aid diagnosis

