# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-09 20:09:11 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `62.53 ms` | `91.57 ms` | `179.8 ms` | `96.55%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `29.49 ms` | `39.88 ms` | `66.55 ms` | `98.28%` |
| **HuggingFace API** | `200 OK` | `42.67 ms` | `95.79 ms` | `148.54 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `128.04 ms` | `197.51 ms` | `281.75 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796846951)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
