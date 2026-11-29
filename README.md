# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-11-29 15:14:58 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `403 FAIL` | `52.09 ms` | `92.71 ms` | `181.63 ms` | `95.92%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `28.67 ms` | `40.86 ms` | `67.44 ms` | `97.96%` |
| **HuggingFace API** | `200 OK` | `105.08 ms` | `96.9 ms` | `147.15 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `179.9 ms` | `206.96 ms` | `333.43 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1795965298)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
