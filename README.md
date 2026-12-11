# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-11 22:58:59 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `36.52 ms` | `89.47 ms` | `179.39 ms` | `96.67%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `34.05 ms` | `39.61 ms` | `66.35 ms` | `98.33%` |
| **HuggingFace API** | `200 OK` | `67.7 ms` | `96.16 ms` | `148.46 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `56.12 ms` | `196.12 ms` | `270.27 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797029939)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
