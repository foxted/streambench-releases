# Streambench

A local macOS GUI for Apache Kafka, Redpanda, and NATS JetStream. Like TablePlus, but for streams.

**[Download the latest DMG](https://github.com/foxted/streambench-releases/releases/latest/download/Streambench_aarch64.dmg)** (Apple Silicon, free 14-day trial, no account required)

<a href="https://devhunt.org/tool/streambench" target="_blank" title="Streambench on DevHunt"><img src="https://devhunt.org/badge/streambench.svg" alt="Streambench - Featured on DevHunt" width="220" height="54" /></a>

![Streambench message browser and payload inspector](assets/streambench-messages.png)

## What it does

- **Kafka and Redpanda:** Browse topics, live tail or page through history (seek by offset or timestamp), inspect consumer group lag and reset offsets, produce messages with keys, headers, and explicit partitions, and create, configure, or delete topics.
- **NATS JetStream:** Inspect, create, purge, and delete streams, live tail or page history (seek by sequence or timestamp), manage durable consumers, publish to subjects with headers, and browse or edit KV buckets.
- **Auth and security:** Kafka supports plaintext, TLS, SASL (PLAIN, SCRAM-SHA-256, SCRAM-SHA-512), and custom CA certificates. NATS supports no auth, username/password, token, and `.creds` files. Passwords and tokens are stored in the macOS Keychain.
- **Local-first:** Rust broker core (`rdkafka` and `async-nats`) inside Tauri v2. Connection profiles stay on your Mac, and desktop analytics are opt-in and off by default.

## Requirements and pricing

- macOS on Apple Silicon (M-series)
- Free 14-day trial, then an $89 one-time license (perpetual for the version you buy, 12 months of updates, up to 3 Macs)

## Links

- Website: https://streambench.app
- Docs: https://streambench.app/docs
- Short demo: https://youtu.be/OxfXQSGFuqI
- Support: https://streambench.app/support
- All releases: https://github.com/foxted/streambench-releases/releases

## About this repo

This repository hosts public release builds and the in-app auto-updater manifest (`latest.json`). The application source code is private.
