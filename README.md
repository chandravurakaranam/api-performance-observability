# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-04 14:28:07 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `19.96 ms` | `90.32 ms` | `180.82 ms` | `96.23%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `26.79 ms` | `39.98 ms` | `67.04 ms` | `98.11%` |
| **HuggingFace API** | `200 OK` | `148.43 ms` | `96.87 ms` | `148.71 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `215.19 ms` | `201.93 ms` | `310.46 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796394488)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
