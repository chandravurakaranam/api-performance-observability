# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-03 06:30:22 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `28.92 ms` | `91.68 ms` | `181.02 ms` | `96.15%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `16.87 ms` | `40.23 ms` | `67.14 ms` | `98.08%` |
| **HuggingFace API** | `200 OK` | `54.61 ms` | `95.88 ms` | `146.41 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `42.97 ms` | `201.68 ms` | `316.2 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796279423)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
