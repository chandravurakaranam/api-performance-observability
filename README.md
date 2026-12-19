# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-19 11:37:25 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `89.13 ms` | `89.27 ms` | `178.86 ms` | `97.06%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `37.06 ms` | `38.74 ms` | `64.25 ms` | `98.53%` |
| **HuggingFace API** | `200 OK` | `64.61 ms` | `96.71 ms` | `147.68 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `171.21 ms` | `191.44 ms` | `262.78 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797680245)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
