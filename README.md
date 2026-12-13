# IoT Automatic Pet Feeder — WeChat Mini Program

A hardware-software integrated WeChat Mini Program for smart pet feeding management, supporting remote feeding commands, NFC eating-log synchronization, pet profile management, and feeding history visualization.

## Architecture & Tech Stack

- **Frontend**: WeChat Mini Program (`app.js`, `pages/`, `utils/`) communicating via `wx.request`
- **Backend**: Node.js + Express RESTful API (`backend/`)
- **Database**: MySQL (relational schema with primary/foreign-key constraints and indexes)

## Core Features

- **User & Pet Management**: User login, pet profile creation, and multi-device querying.
- **Remote Feeding Control**: Issue and persist remote feed commands with request validation and deduplication guards against network retries.
- **NFC Synchronization & History**: Store and query feeding and NFC logs across five normalized tables (`users`, `pets`, `feeding_records`, `nfc_records`, `feed_commands`).

## Directory Structure

```text
.
├── app.js / app.json / app.wxss   # Mini Program entry & global config
├── pages/                         # Mini Program pages
├── utils/                         # Shared frontend utilities
└── backend/                       # Node.js + Express API server & MySQL integration
```
