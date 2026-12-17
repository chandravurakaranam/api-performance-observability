# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-17 12:33:50 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `100.51 ms` | `88.83 ms` | `178.95 ms` | `96.97%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `16.27 ms` | `38.62 ms` | `64.82 ms` | `98.48%` |
| **HuggingFace API** | `200 OK` | `119.57 ms` | `96.71 ms` | `147.9 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `233.28 ms` | `192.21 ms` | `263.28 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797510831)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
