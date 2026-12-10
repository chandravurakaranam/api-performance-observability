# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-10 22:06:37 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `20.11 ms` | `90.36 ms` | `179.6 ms` | `96.61%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `29.78 ms` | `39.71 ms` | `66.45 ms` | `98.31%` |
| **HuggingFace API** | `200 OK` | `146.29 ms` | `96.65 ms` | `148.5 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `255.81 ms` | `198.5 ms` | `276.01 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796940398)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
