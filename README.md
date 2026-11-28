# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-11-28 15:11:52 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `162.04 ms` | `93.56 ms` | `181.84 ms` | `97.92%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `39.61 ms` | `41.11 ms` | `67.54 ms` | `97.92%` |
| **HuggingFace API** | `200 OK` | `93.59 ms` | `96.73 ms` | `147.4 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `188.64 ms` | `207.52 ms` | `339.17 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1795878713)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
