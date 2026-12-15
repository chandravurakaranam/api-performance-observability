# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-15 00:51:14 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `98.61 ms` | `89.55 ms` | `179.1 ms` | `96.83%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `36.85 ms` | `39.28 ms` | `65.68 ms` | `98.41%` |
| **HuggingFace API** | `200 OK` | `129.25 ms` | `96.95 ms` | `148.22 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `121.02 ms` | `193.42 ms` | `264.03 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797295875)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
