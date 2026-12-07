# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-07 18:42:39 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `102.07 ms` | `91.85 ms` | `180.21 ms` | `96.43%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `54.28 ms` | `39.91 ms` | `66.74 ms` | `98.21%` |
| **HuggingFace API** | `200 OK` | `110.99 ms` | `96.54 ms` | `148.61 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `139.61 ms` | `199.47 ms` | `293.24 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796668960)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
