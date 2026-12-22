# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-22 13:39:07 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `102.87 ms` | `90.25 ms` | `178.72 ms` | `97.18%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `39.66 ms` | `38.71 ms` | `63.39 ms` | `98.59%` |
| **HuggingFace API** | `200 OK` | `109.76 ms` | `96.3 ms` | `147.36 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `153.45 ms` | `189.83 ms` | `262.02 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1797946748)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
