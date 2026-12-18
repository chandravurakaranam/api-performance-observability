# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-18 12:09:14 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `118.68 ms` | `89.27 ms` | `178.9 ms` | `97.01%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `48.66 ms` | `38.77 ms` | `64.53 ms` | `98.51%` |
| **HuggingFace API** | `200 OK` | `128.45 ms` | `97.19 ms` | `147.79 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `160.73 ms` | `191.74 ms` | `263.03 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797595755)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
