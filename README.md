# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-21 14:30:04 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `67.71 ms` | `90.07 ms` | `178.76 ms` | `97.14%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `39.6 ms` | `38.7 ms` | `63.68 ms` | `98.57%` |
| **HuggingFace API** | `200 OK` | `61.07 ms` | `96.11 ms` | `147.47 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `110.92 ms` | `190.35 ms` | `262.28 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797863405)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
