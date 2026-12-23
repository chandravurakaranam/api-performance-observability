# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-23 13:16:12 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `25.91 ms` | `89.36 ms` | `178.67 ms` | `97.22%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `22.19 ms` | `38.48 ms` | `63.1 ms` | `98.61%` |
| **HuggingFace API** | `200 OK` | `30.77 ms` | `95.39 ms` | `147.25 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `26.5 ms` | `187.56 ms` | `261.77 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1798031773)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
