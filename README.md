# 🌐 Automated Cloud API Observability & Benchmark Suite

*Automated test execution timestamp:* **2026-11-30 18:37:51 UTC**

An automated reliability and performance testing engine that monitors core tech infrastructure APIs, logs round-trip response latencies, tracks P95 response SLA degradation, and records data directly into Git.

## 📈 System SLA & Latency Performance Summary

| Service | Status | Current Latency | Avg Latency | P95 Latency | SLA Uptime |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GitHub API** | `200 OK` | `30.55 ms` | `91.47 ms` | `181.43 ms` | `96.0%` |
| **Cloudflare DNS (1.1.1.1)** | `200 OK` | `32.52 ms` | `40.69 ms` | `67.34 ms` | `98.0%` |
| **HuggingFace API** | `200 OK` | `69.58 ms` | `96.36 ms` | `146.9 ms` | `100.0%` |
| **HTTPBin Echo** | `200 OK` | `104.56 ms` | `204.91 ms` | `327.69 ms` | `100.0%` |

### 📊 Historical Latency Trend
![Latency Trends](latency_trend.png?v=1796063871)

---

### 🗄️ Historical Dataset
All raw performance benchmarks are continuously logged to [`history.csv`](./history.csv) on every automated run.

---
*Built with Python (`requests`, `pandas`, `matplotlib`) and GitHub Actions.*
