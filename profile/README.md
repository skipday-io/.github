# SKIPDAY (`skipday-io`)

**Local-first AI, mobile power computing, and industrial-minimalist open-source tools.**

---

## Open-Source Projects

| Project | What It Does | Stack & Highlights | License |
| :--- | :--- | :--- | :---: |
| **[Alunan (`yue2-npu-android-alunan`)](https://github.com/skipday-io/yue2-npu-android-alunan)** | On-device Android text-to-music studio generating 48 kHz stereo songs up to 4 minutes long | YuE2-3B · GGML / `llama.cpp` · 100% Qualcomm Hexagon NPU (39s / 829 MiB) · Vulkan & ARM64 CPU fallback · Braun Atelier UI | MIT *(app & engine)* |
| **[GEMUX (`gemux`)](https://github.com/skipday-io/gemux)** | Native Android desktop shell & workspace for Termux | Embedded `termux-x11` · Openbox WM · Native PTY terminal · Binder IPC file manager + `zcrypt` Ephemeral Peek · Zero root | GPL-3.0 |
| **[Omni-MCP (`omni-mcp`)](https://github.com/skipday-io/omni-mcp)** | Self-hosted, zero-build MCP server connecting personal devices behind NAT to AI assistants | Node.js ≥ 22.18 native TS · OAuth 2.1 + PKCE · Locked-down reverse SSH tunnels · VPS, macOS, Linux & Android (Termux) | MIT |

---

## Companion Repositories & Resources

- **GGUF Weights:** [`skipday/YuE2-3B-GGUF`](https://huggingface.co/skipday/YuE2-3B-GGUF) on Hugging Face
- **Hexagon NPU `llama.cpp` Fork:** [`skipday-io/llama.cpp`](https://github.com/skipday-io/llama.cpp) (`yue2-htp-sin` branch adding `HTP_OP_UNARY_SIN` for full NPU Audio VAE decode)
- **Website:** [skipday.io](https://skipday.io)
- **YouTube Demos:** [@skipdayIO](https://www.youtube.com/@skipdayIO)
