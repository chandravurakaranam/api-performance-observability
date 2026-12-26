# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-26 12:36:13 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `176.36 ms` | `90.89 ms` | `179.29 ms` | `97.33%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `21.94 ms` | `38.26 ms` | `62.25 ms` | `98.67%` |
| **HuggingFace API** | `200 OK` | `62.91 ms` | `95.9 ms` | `146.93 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `111.48 ms` | `187.25 ms` | `261.02 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1798288574)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
