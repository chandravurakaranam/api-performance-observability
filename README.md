# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-16 16:48:44 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `79.79 ms` | `88.65 ms` | `179.0 ms` | `96.92%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `23.43 ms` | `38.96 ms` | `65.11 ms` | `98.46%` |
| **HuggingFace API** | `200 OK` | `74.16 ms` | `96.36 ms` | `148.0 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `102.93 ms` | `191.58 ms` | `263.53 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797439725)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
