# High-Assurance EDR Security & Forensics Agent

A specialized, Windows-first endpoint security and forensics agent designed for passive system integrity monitoring, behavioral detection, and resource-bounded telemetry collection.

## Architectural & Security Boundaries

This project uses a strict **Feature-Driven Domain Architecture** with **unidirectional data flow** and **minimal dependencies** to avoid dependency bloat and prevent any writeback or injection into the kernel:

* **Rust Collector (`edr-agent/collector`)**: Low-level Windows ETW (Event Tracing for Windows) passive observer (`Process`, `File`, and `Registry` providers) behind a lean `TelemetryCollector` trait (`#[cfg(target_os = "windows")]`). Future Linux (`eBPF`) and macOS (`Endpoint Security`) backends can implement the same trait later without heavy cross-platform abstraction crates. Direct network imports are forbidden (`make check-isolation`), and no kernel injection/mutation paths exist.
* **IPC Transport (`edr-agent/shared`, `core/ipc`, `collector/src/ipc`)**: One-way framed Protobuf (`TelemetryRecord`) stream over Windows Named Pipes (`\\.\pipe\edr-agent-telemetry`) bounded by `max_frame_bytes` and restrictive ACLs.
* **Go Core (`edr-agent/core`)**: Manages Windows service/signal lifecycle, typed configuration/policy loading, bounded SQLite local queuing (`max_queue_size_mb` with restrictive file ACLs), local JSONL alert/debug logs, and the `wazero` WebAssembly sandbox.
* **Wasm Rules (`edr-agent/rules`)**: Sandboxed behavioral heuristics compiled from Rust (`wasm32-unknown-unknown`) with `prost` Protobuf decoding, linear memory limits (`max_memory_pages`), and execution timeouts (`execution_timeout_ms`).

## Prerequisites

* **Go**: Version 1.27.1 or higher + `protoc` (with Go Protobuf plugin for `make proto-gen`)
* **Rust**: Version 1.99.0 or higher (with MSVC build tools on Windows; `prost-build` compiles `telemetry.proto` during `cargo build`)
* **Python**: Python 3.13 (for `verify_phase1.py` / `tests/phase1/`)

## Getting Started

### 1. Run Phase 1 Verification
```bash
cd edr-agent
make verify-phase1