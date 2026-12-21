# 🚀 xiaozhi-esp32-server-golang

> **Xiaozhi AI Backend for ESP32 Devices**

---

## Project Overview

xiaozhi-esp32-server-golang is a high-performance, fully streaming AI backend service designed for IoT and smart voice scenarios. The project is built with Go. It integrates core capabilities such as ASR (automatic speech recognition), LLM (large language models), and TTS (text-to-speech). It supports large-scale concurrency and multi-protocol access, and helps smart terminals and edge devices with AI voice interaction.

---

## ✨ Key Features

- ⚡ **End-to-end fully streaming AI voice pipeline**: ASR → LLM → TTS is fully streaming, with low-latency real-time interaction.
- 🎙️ **Voiceprint recognition and dynamic TTS switching**: automatically switch the TTS voice based on speaker identity for a personalized voice experience.
- 🔌 **Transport interface layer abstraction**: WebSocket / MQTT UDP are unified behind one abstraction, so main logic can be injected flexibly and protocols can be extended easily.
- 📬 **Message queue processing**: LLM and TTS use message queues for async processing, and business logic can be injected flexibly.
- 🌐 **Multi-protocol high-concurrency access**: supports large-scale device concurrency and message push.
- ♻️ **Efficient resource pools and connection reuse**: an external resource connection pool reduces response time and improves system throughput.
- 🤖 **Multi-engine AI capability integration**: based on the Eino framework, supports FunASR, OpenAI-compatible, Ollama, Doubao, EdgeTTS, CosyVoice, and more.
- 🧩 **Modular extensible architecture**: VAD/ASR/LLM/TTS/MCP/vision core modules are independent and pluggable.
- 🎵 **MCP Audio Server**: paginated audio resource retrieval and streaming processing, with music playback and volume control.
- 🦞 **OpenClaw agent integration**: generate a dedicated OpenClaw endpoint per agent, with connection status view, session testing, and enter/exit keyword routing (default "open lobster/enter lobster" and "close lobster/exit lobster").
- 🖥️ **Full-featured web management console**: visual configuration wizard, VAD/ASR/LLM/TTS full-link availability tests, device management and message injection, real-time latency monitoring, and OTA verification.
- 🧠 **Advanced business features**: MCP market aggregation and import, voice cloning, knowledge bases (Dify/RAGFlow/WeKnora), and device/agent-level MCP remote call debugging.
- 📦 **Easy one-click deployment**: precompiled aio package ready to use (main program + console + voiceprint service), Docker one-click deployment, and local compilation on Linux/Windows/macOS.
- 🔐 **Security and permissions system** (planned): reserved user authentication and permission management interfaces.

---

[deepwiki architecture analysis](https://deepwiki.com/hackers365/xiaozhi-esp32-server-golang)

## 🚀 Quick Start

### Option 1: One-click startup package (recommended)

Download the package for your platform, extract it, and run it:

- **Release page**: <https://github.com/hackers365/xiaozhi-esp32-server-golang/releases>
- **Tutorial**: [doc/quickstart_bundle_tutorial.md](doc/quickstart_bundle_tutorial.md)

After startup, open **http://<server IP or domain>:8080** to enter the web console for configuration.

### Option 2: Docker deployment

- [Docker Compose (with console)](doc/docker_compose.md)
- [Docker (without console)](doc/docker.md)

### Option 3: Local build

For development or custom builds.

**Install dependencies** (Ubuntu example)

```bash
# Go 1.20+
# Opus codec
sudo apt-get install -y pkg-config libopus0 libopusfile-dev

# ONNX Runtime (1.21.0)
wget https://github.com/microsoft/onnxruntime/releases/download/v1.21.0/onnxruntime-linux-x64-1.21.0.tgz
tar -xzf onnxruntime-linux-x64-1.21.0.tgz
sudo cp -r onnxruntime-linux-x64-1.21.0/include/* /usr/local/include/onnxruntime/
sudo cp -r onnxruntime-linux-x64-1.21.0/lib/* /usr/local/lib/
sudo ldconfig

# ten_vad runtime dependencies
sudo apt install -y libc++1 libc++abi1
```

> 📖 For full dependency notes and Windows/macOS configuration, see [config.md](doc/config.md).

For separate compilation and AIO packaging of the main program, console frontend/backend, and voiceprint service, see [doc/compile_deploy.md](doc/compile_deploy.md).

Refer to the [FunASR official documentation](https://github.com/modelscope/FunASR/blob/main/runtime/docs/SDK_advanced_guide_online_zh.md) for deployment.

**Build and start**

```bash
# Build
go build -o xiaozhi_server ./cmd/server/

# Start (see config/config.yaml for configuration)
./xiaozhi_server -c config/config.yaml
```

---

## 📚 Docs

### Deployment
- [One-click startup package tutorial](doc/quickstart_bundle_tutorial.md)
- [Docker Compose deployment](doc/docker_compose.md)
- [Docker deployment](doc/docker.md)
- [Compilation and deployment guide](doc/compile_deploy.md)
- [Configuration details](doc/config.md)

### Usage guides
- [Management console guide](doc/manager_console_guide.md)
- [WebSocket service and OTA configuration](doc/websocket_server.md)
- [MQTT + UDP configuration](doc/mqtt_udp.md)
- [MQTT UDP protocol](doc/mqtt_udp_protocol.md)

### Feature modules
- [Vision](doc/vision.md)
- [Voiceprint recognition](doc/speaker_identification.md)
- [MCP architecture](doc/mcp.md)
- [MCP audio resources](doc/mcp_resource.md)
- [MCP market (discovery/import/hot update)](doc/mcp_market.md)
- [OpenClaw agent integration (endpoint/keyword routing/session testing)](doc/openclaw_integration.md)
- [Voice cloning (user operations and admin quota)](doc/voice_clone.md)
- [Knowledge base (provider config/sync/recall test/RAG)](doc/knowledge_base.md)
- [Device/agent-level MCP remote calls (endpoint/tools/call)](doc/mcp_remote_call_agent_device.md)

### Device access
- [ESP32 device access guide](doc/esp32_xiaozhi_backend_guide.md)
- [OTA MQTT authorization](doc/ota_mqtt_auth.md)

---

## 🧩 Module Architecture

| Module | Function | Tech stack |
|------|----------|------------|
| VAD | Voice activity detection | Silero VAD / WebRTC VAD / ten_vad |
| ASR | Speech recognition | FunASR / Doubao ASR |
| LLM | Large model inference | Eino framework compatible, OpenAI, Ollama, etc. |
| TTS | Speech synthesis | Doubao / EdgeTTS / CosyVoice |
| MCP | Multi-protocol access, MCP market discovery/import, device/agent-level remote call debugging | MCP Server / endpoint / MCP Market / SSE / StreamableHTTP / WebSocket Controller / MCP Tool Call |
| OpenClaw | Agent-level endpoint, enter/exit keyword mode switching, session message forwarding and testing | OpenClaw WebSocket / Agent Endpoint / Chat Router |
| Vision | Vision processing | Doubao / Alibaba Cloud Vision |
| Voiceprint | Speaker recognition | sherpa-onnx + vector database |
| Voice cloning | User-side cloned voice creation and preview | Minimax / CosyVoice / Qwen |
| Knowledge base (RAG) | Document sync, recall test, and retrieval in chat | Dify / RAGFlow / WeKnora |

---

## 📈 Performance & Testing

- [Latency test report](doc/delay_test.md)
- The management console provides VAD/ASR/LLM/TTS availability and latency test entry points.

---

## 🛠️ Roadmap

- Proactive AI

---

## 🤝 Contributing

Issues, pull requests, and suggestions are welcome.

---

## 📄 License

MIT License

---

## 📬 Contact

**Personal WeChat**: hackers365 (add on WeChat to join the discussion group)

![Personal WeChat](https://github.com/user-attachments/assets/6b8d3d11-7bf5-4fa4-a73e-5109019dab85)

**Open source is not easy; your sponsorship keeps the project updated.**

<img width="250" height="250" alt="eab0f4d3d8b6f977863a7bef36e3d64b" src="https://github.com/user-attachments/assets/9a949cb3-d788-446b-a0b9-8542edbb0842" />

---

> © 2024 xiaozhi-esp32-server-golang
