# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-16 01:59:19 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `41.03 ms` | `88.79 ms` | `179.05 ms` | `96.88%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `34.31 ms` | `39.21 ms` | `65.39 ms` | `98.44%` |
| **HuggingFace API** | `200 OK` | `81.53 ms` | `96.71 ms` | `148.11 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `163.95 ms` | `192.96 ms` | `263.78 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797386359)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
