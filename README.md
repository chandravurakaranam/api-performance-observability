# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-12 21:44:04 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `81.38 ms` | `89.33 ms` | `179.19 ms` | `96.72%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `28.1 ms` | `39.42 ms` | `66.25 ms` | `98.36%` |
| **HuggingFace API** | `200 OK` | `96.99 ms` | `96.18 ms` | `148.43 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `156.13 ms` | `195.47 ms` | `264.53 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797111844)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
