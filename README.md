# Kritsanaphong Yasret

Computer Science undergraduate at Rajamangala University of Technology Isan (BSc, expected 2027), focused on applied AI/ML. I design and build LLM-powered systems end to end — agents, retrieval-augmented generation, computer vision, and speech-to-text — and deploy them on production infrastructure such as PostgreSQL with pgvector, AWS, and Vercel. I am currently seeking an AI/ML internship.

---

## Selected projects

### DearFile — AI-powered personal knowledge system
An assistant, delivered through LINE, that lets users store files, notes, and links and retrieve them later through natural-language conversation in Thai or English. The system is built around a custom agentic tool loop with a persistent memory layer and a retrieval-augmented generation pipeline (Voyage embeddings with pgvector, reciprocal rank fusion, and reranking). It also exposes an MCP server so external AI clients can access the stored knowledge as context. Presented at NSC 2026 and ESTACON 2026.
Stack: Next.js, TypeScript, PostgreSQL/pgvector, AWS S3, Anthropic Claude, Voyage AI, LINE LIFF.
Repositories: [v1](https://github.com/Kkirari/DearFile) · [v2 (rewrite)](https://github.com/Kkirari/DearFile2.0)

### Whisper Subtitles — local AI transcription and subtitle generation
A GPU-accelerated command-line tool that transcribes audio and video into `.srt` subtitles, optimized for Thai with support for Chinese and English, including batch processing.
Stack: Python, faster-whisper, FFmpeg, CUDA.
Repository: [whiper](https://github.com/Kkirari/whiper)

### RPS Vision — real-time hand-gesture recognition
A real-time computer-vision system that detects hand landmarks from webcam input and exposes gesture predictions through a REST API for integration with other applications.
Stack: Python, OpenCV, MediaPipe, Flask.
Repository: [HandDetecttionViaRPS](https://github.com/Kkirari/HandDetecttionViaRPS)

### GrowTalk — geospatial RAG chatbot
A Flutter chatbot that answers land and geospatial questions grounded in retrieved context. Selected as a Wild Card finalist at GeoHackathon 2025 (THEOS-2 Challenge).
Repository: [GrowTalk](https://github.com/Kkirari/GrowTalk)

### LAN Chat — local-network messaging and file sharing
A dependency-free, peer-to-peer messaging and file-transfer application with automatic peer discovery over local networks, implemented with raw TCP/UDP sockets.
Stack: Python.
Repository: [Lan_chat](https://github.com/Kkirari/Lan_chat)

---

## Skills

- AI/ML: LLM integration, retrieval-augmented generation, semantic search, vector embeddings, agentic memory, prompt engineering, speech-to-text, computer vision, gesture recognition
- Programming languages: Python (proficient), TypeScript, JavaScript, SQL
- Backend: REST APIs, authentication and authorization, webhook processing, multi-tenant systems, socket and network programming, serverless architecture
- Frameworks: React, Next.js, LINE LIFF SDK, Flutter
- Cloud and data: PostgreSQL, pgvector, AWS S3, Vercel, SQL migrations, caching, GPU inference

---

## Achievements

- Presenter, National Software Contest (NSC) Thailand 2026 — DearFile
- Mini Game Award, Korat Game Jam 2026 — "Journey from the Past" RPG prototype (48-hour competition)
- Wild Card Finalist, GeoHackathon 2025 (THEOS-2 Challenge) — GrowTalk

---

## Contact

- Email: [yaset.kiss@gmail.com](mailto:yaset.kiss@gmail.com)
- Phone: +66 85 848 9791
- GitHub: [github.com/Kkirari](https://github.com/Kkirari)
