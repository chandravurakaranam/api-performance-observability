# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-24 13:26:24 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `179.51 ms` | `90.59 ms` | `179.32 ms` | `97.26%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `52.04 ms` | `38.67 ms` | `62.82 ms` | `98.63%` |
| **HuggingFace API** | `200 OK` | `121.58 ms` | `95.75 ms` | `147.15 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `205.01 ms` | `187.8 ms` | `261.52 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1798118785)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
