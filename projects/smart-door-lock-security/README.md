# Smart Door Lock & Security System

> Telegram-controlled door access with hardware integration, video alerts and audit logging.

| | |
|---|---|
| **When** | Aug 2026 |
| **Context** | AI Intern — Upstra Communications |
| **My role** | Designed the architecture and built the system. |
| **Tech** | `Python` `FastAPI` `Telegram Bot API` `ZKTeco access control` `OpenCV` `TCP/UDP sockets` |
| **Code** | 🔒 Source code is private (company / academic work). This page describes the project only. |

## Key features
- Doors unlocked only through authenticated Telegram commands and inline buttons (no exposed REST unlock route)
- Direct socket control of a ZKTeco access-control panel driving the door relay
- Each trigger records a 30-second camera clip and posts it to a Telegram alert group
- Audit log of every access event; background workers orchestrated by FastAPI


---
[← Back to all projects](../../README.md)
