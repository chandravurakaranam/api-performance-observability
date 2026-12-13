# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-13 21:00:40 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `93.5 ms` | `89.4 ms` | `179.14 ms` | `96.77%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `33.11 ms` | `39.32 ms` | `65.96 ms` | `98.39%` |
| **HuggingFace API** | `200 OK` | `111.74 ms` | `96.43 ms` | `148.32 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `141.14 ms` | `194.59 ms` | `264.28 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797195641)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
