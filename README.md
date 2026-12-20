# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-20 11:45:25 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `166.85 ms` | `90.4 ms` | `178.81 ms` | `97.1%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `34.87 ms` | `38.69 ms` | `63.96 ms` | `98.55%` |
| **HuggingFace API** | `200 OK` | `90.22 ms` | `96.61 ms` | `147.57 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `195.9 ms` | `191.5 ms` | `262.53 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797767125)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
