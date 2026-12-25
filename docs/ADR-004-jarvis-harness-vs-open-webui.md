# ADR-004: jarvis-harness vs Open WebUI

**Status:** Accepted, **parked until Phase 5**. The owner ruled out agents for now.
**Date:** 2026-12-24

## Context
The stack needs a front end that can chat, use tools, remember things and switch models through LiteLLM.

| | jarvis-harness | Open WebUI |
|---|---|---|
| What it is | Self-improving local agent | Chat interface |
| Tools | Shell, files, web, scheduled jobs | Through functions/pipelines you add |
| Memory | Built in, persists on disk | Per-chat + knowledge bases |
| Voice | Whisper + Piper/Kokoro built in | Supported, more setup |
| Backends | Ollama, llama.cpp, LM Studio, vLLM, any OpenAI-compatible URL | Ollama, any OpenAI-compatible URL |
| Community | One-person project, v1.6.1, 0 GitHub stars when checked | Large |
| Windows | Not mentioned in its README | Docker |

## Decision
**jarvis-harness primary, Open WebUI + LiteLLM as the alternative.** It covers tools, memory, schedules and voice without wiring five projects together.

## Consequences
- **It runs shell commands.** Stay in `guarded` mode (the default, asks before risky commands), limit `allowed_roots` to one folder, run it under a non-admin account.
- **Supply-chain risk:** almost nobody else has read this code. Read it before installing, pin the version, and don't run it on a machine holding real credentials.
- The drop-in point is LiteLLM's URL, so switching front ends costs an evening, not a rebuild.

## Re-check after the RAM upgrade (2026-12-24)
**No change needed.** Both front ends run on the Gaming PC and only talk to LiteLLM, so moving Qwen4 to a ThinkStation is invisible to them. One setup detail changed: LiteLLM now requires a master key, and either front end needs it as its API key.

## Review (2026-12-25)
**No change needed; owner ruled out agents for now.** Until Phase 5, llama.cpp's built-in chat page is the front end. Neither tool gets installed.

## Exit rule
Move to Open WebUI if it won't run on the Gaming PC, goes three months without a release, or can't be pinned to `guarded`.
