# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-05 15:19:21 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `176.92 ms` | `91.93 ms` | `180.61 ms` | `96.3%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `41.94 ms` | `40.01 ms` | `66.94 ms` | `98.15%` |
| **HuggingFace API** | `200 OK` | `84.26 ms` | `96.64 ms` | `148.68 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `194.51 ms` | `201.79 ms` | `304.72 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796483962)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
