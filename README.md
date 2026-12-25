# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-25 13:14:55 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `27.35 ms` | `89.74 ms` | `179.3 ms` | `97.3%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `24.96 ms` | `38.49 ms` | `62.53 ms` | `98.65%` |
| **HuggingFace API** | `200 OK` | `140.31 ms` | `96.35 ms` | `147.04 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `222.81 ms` | `188.28 ms` | `261.27 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1798204496)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
