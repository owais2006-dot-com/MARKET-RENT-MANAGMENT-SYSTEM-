# System Architecture

MRMS uses a 3-tier local-first architecture: React 19 SPA (`frontend/`), Express 4 TypeScript API (`backend/`), MySQL 8.0.42 (`mrms` production / `mrms_test` isolated QA), and local Ollama (`127.0.0.1:11434`, `qwen2.5:3b`). See `../11-ARCHITECTURE-DIAGRAMS/SYSTEM-ARCHITECTURE.png`.
