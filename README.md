# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-08 17:49:01 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `105.24 ms` | `92.08 ms` | `180.0 ms` | `96.49%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `48.27 ms` | `40.06 ms` | `66.65 ms` | `98.25%` |
| **HuggingFace API** | `200 OK` | `106.97 ms` | `96.72 ms` | `148.57 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `156.82 ms` | `198.73 ms` | `287.5 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796752142)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
