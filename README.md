# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-12-06 15:22:15 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `77.33 ms` | `91.66 ms` | `180.41 ms` | `96.36%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `20.18 ms` | `39.65 ms` | `66.84 ms` | `98.18%` |
| **HuggingFace API** | `200 OK` | `76.9 ms` | `96.28 ms` | `148.64 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `134.15 ms` | `200.56 ms` | `298.98 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796570536)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
