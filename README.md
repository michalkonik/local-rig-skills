# local-rig-skills

Reusable, open-source **Agent Skills** (`SKILL.md` format) for running local LLMs, diagnosing AMD Radeon (ROCm / Vulkan) rigs, benchmarking OpenAI-compatible servers, and doing local-first research.

Works with **Claude Code**, **Antigravity CLI**, **Hermes Agent**, **OpenClaw**, **Cursor**, and any agent that reads `SKILL.md` directories. Zero cloud API keys, zero hardcoded personal paths.

## Quick Install

```bash
git clone https://github.com/michalkonik/local-rig-skills.git ~/.agents/skills/local-rig-skills
```

Or copy individual skill folders from [`skills/`](skills/) into `~/.agents/skills/` or `~/.claude/skills/`.

## Included Skills

### Local LLM & AMD Rig Engineering
| Skill | What it does | File |
|---|---|---|
| `/amd-gpu-diagnostics` | Map HIP ↔ Vulkan ↔ PCIe bus indices (catching iGPU traps), detect silent `amdgpu` VRAM→GTT eviction, verify kernel flags & OverDrive clocks | [SKILL.md](skills/amd-gpu-diagnostics/SKILL.md) |
| `/benchmark-local-llm` | Run reproducible vendor-sampled streaming decode & 16K+ code benchmarks with one-variable-at-a-time A/B comparisons | [SKILL.md](skills/benchmark-local-llm/SKILL.md) |
| `/smoke-test-openai-server` | Validate any local OpenAI-compatible endpoint across 4 gates: answer, tool calling, streaming SSE, and vision | [SKILL.md](skills/smoke-test-openai-server/SKILL.md) |
| `/safe-linux-system-change` | Backup → dry-run → apply → verify → exact undo workflow for Linux system/service changes | [SKILL.md](skills/safe-linux-system-change/SKILL.md) |

### Local Research & Media
| Skill | What it does | File |
|---|---|---|
| `/find-in-internet` | Multi-query web research with cross-checking, page reads, and dated URL citations | [SKILL.md](skills/find-in-internet/SKILL.md) |
| `/find-in-dark-web` | Anonymous public `.onion` search through a local Tor SOCKS5 proxy (DuckDuckGo onion + Ahmia) | [SKILL.md](skills/find-in-dark-web/SKILL.md) |
| `/transcript-youtube-video` | Extract timestamped `[mm:ss]` Markdown YouTube transcripts via captions or local Whisper | [SKILL.md](skills/transcript-youtube-video/SKILL.md) |
| `/summarize-transcript` | Distill transcripts into thesis, ranked `[mm:ss]` takeaways, action items, claims to verify, and skip map | [SKILL.md](skills/summarize-transcript/SKILL.md) |

> Looking for deep AMD Radeon inference tuning? Clone [**amd-inference-optimization-playbook**](https://github.com/michalkonik/amd-inference-optimization-playbook) directly as a skill too!

## Related Repositories

- [**amd-inference-optimization-playbook**](https://github.com/michalkonik/amd-inference-optimization-playbook) — Field-tested AMD RDNA 4 (`gfx1201`) inference optimization playbook + agent skill
- [**local-rig-tools**](https://github.com/michalkonik/local-rig-tools) — MCP server with human-approved `sudo`, GPU widget, `amd-gpu-map`, `vram-bw-sweep`
- [**local-llm-perf-bench**](https://github.com/michalkonik/local-llm-perf-bench) — Engine-neutral streaming LLM benchmark suite

MIT License — see [LICENSE](LICENSE).
