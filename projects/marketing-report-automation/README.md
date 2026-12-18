# Marketing Report Email Automation

> Sunday-morning marketing report for four group companies, built as an independent cron service.

| | |
|---|---|
| **When** | Nov 2026 |
| **Context** | AI Engineer — Anwar Group of Industries |
| **My role** | Sole developer. |
| **Tech** | `PHP 8` `MySQL` `Docker` `Cron` `Dokploy` |
| **Code** | [View source](https://github.com/sumaiya-rahman-liza/marketing-report-automation) |

## Key features
- Builds five editions: one management report plus one per company
- Scheduled sends with retries; refuses to send the same week twice
- Every run is logged so a failed Sunday is visible
- Runs as a small PHP CLI container: no web server, no public port


---
[← Back to all projects](../../README.md)
