# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-02 01:30:56 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `164.89 ms` | `92.91 ms` | `181.22 ms` | `96.08%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `40.52 ms` | `40.69 ms` | `67.24 ms` | `98.04%` |
| **HuggingFace API** | `200 OK` | `113.25 ms` | `96.69 ms` | `146.66 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `198.7 ms` | `204.79 ms` | `321.94 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796175057)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
