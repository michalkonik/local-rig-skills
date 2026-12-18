---
name: benchmark-local-llm
description: Run disciplined, reproducible streaming decode and long-context (16K+) benchmarks against any OpenAI-compatible local LLM server (llama-swap, llama.cpp, vLLM, Radiance, Project Maya) using vendor sampling, one-variable-at-a-time A/B comparisons, and live GPU telemetry.
---

# Benchmark Local LLM

## Rules

1. **Always use vendor sampling (`temp > 0`), never greedy-only.** Greedy (`temp=0`) inflates speculative decoding acceptance rates and overstates real chat/agent speed.
2. **Test both short chat and long context (`16k+`).** Long prompts expose KV cache pressure, prefill throughput (`pp/s`), silent GTT eviction, and multi-GPU PSU spikes.
3. **Change one variable per run.** Keep the exact baseline JSON so every change has a clean A/B delta.
4. **Always run ≥ 2 repetitions** (rep 0 captures cold prefill/JIT warmup; reps 1+ capture warm steady-state decode).

## Procedure

1. **Confirm endpoint health:**
   ```bash
   curl -sf http://127.0.0.1:8080/health || curl -sf http://127.0.0.1:8080/v1/models
   ```
2. **Run client-side streaming benchmark** (measures `(completion_tokens - 1) / (t_last - t_first)` and TTFT identically across engines):
   ```bash
   BENCH_URL=http://127.0.0.1:8080 BENCH_N=1,2 BENCH_REPS=3 BENCH_PROMPTS=chat,code16k \
     python3 bench_stream.py <model_id> <temp> <top_p> <top_k> out.json
   ```
3. **Compare against baseline:**
   ```bash
   python3 bench_stream.py --compare base.json out.json
   ```
4. **Post-run telemetry check:** Check GPU VRAM/GTT (`amd-smi` or `nvidia-smi`), peak wattage, and hotspot temperature. Record any regressions or negative results alongside wins.
