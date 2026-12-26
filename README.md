# PulseDB

A lightweight, zero-dependency time-series storage engine built for edge devices, IoT gateways, and resource-constrained environments.

## Why PulseDB?
Most time-series databases require heavy RAM and background compaction overhead. PulseDB delivers sub-millisecond ingestion and high-ratio delta compression in a single **400 KB binary** running comfortably under **32 MB of RAM**.

## Features
- **Zero Dependencies:** Single static binary for Linux, ARM, and RISC-V.
- **High-Ratio Compression:** Gorilla-style delta-of-delta encoding for timestamps and values.
- **Crash-Safe:** Built-in Write-Ahead Log (WAL) for power-loss recovery.
- **Simple API:** Embedded library bindings for Rust and Python, plus an optional HTTP/CLI interface.

## Quick Start

### Install
```bash
# Via Cargo
cargo install pulsedb

# Via pip
pip install pulsedb

from pulsedb import Database

db = Database("./sensor_data")
db.write("temp_sensor_1", value=24.6)
results = db.query("temp_sensor_1", last="1h")
print(results)

MIT License

Copyright (c) 2026 K. Sai Koushik

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
