# Retail People Counting & Queue Analytics

> Real-time computer-vision analytics on live store cameras for a major retail chain.

| | |
|---|---|
| **When** | Jul – Aug 2026 |
| **Context** | AI Intern — Upstra Communications |
| **My role** | Developer; wrote the technical handover documentation. |
| **Tech** | `Python` `YOLOv8 / TensorRT` `ByteTrack` `InsightFace` `FastAPI` `PostgreSQL` `WebSocket` |
| **Code** | 🔒 Source code is private (company / academic work). This page describes the project only. |

## Key features
- Directional footfall counting (IN / OUT) with line-crossing geometry
- Queue occupancy, dwell time and throughput in user-drawn zones
- Live gender analytics with InsightFace; purchase-zone conversion tracking
- Multi-threaded GPU pipeline (NVDEC decode → TensorRT inference → tracking → encode) with a live web dashboard, reports API and automated database backups


---
[← Back to all projects](../../README.md)
