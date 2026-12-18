---
name: smoke-test-openai-server
description: Validate any local OpenAI-compatible LLM server (llama.cpp, llama-swap, vLLM, Radiance, Project Maya) across 4 gates: basic deterministic answer, OpenAI function/tool calling, streaming SSE output, and (optional) multimodal image input.
---

# Smoke Test OpenAI-Compatible Local LLM Server

Run these checks after deploying or upgrading any local model before pointing agents at it.

## Gate 1 · Basic Answer & Latency

```bash
curl -s --max-time 60 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"MODEL_ID","messages":[{"role":"user","content":"Reply with just the number 42."}],"max_tokens":64,"temperature":0.0}'
```

Pass criteria: HTTP 200, valid JSON with `choices[0].message.content` containing `42` (and clean `reasoning_content` separation if a thinking model).

## Gate 2 · OpenAI Function / Tool Calling

```bash
curl -s --max-time 60 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "Call get_weather for Warsaw."}],
    "tools": [{"type": "function", "function": {"name": "get_weather", "description": "Get weather", "parameters": {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]}}}],
    "max_tokens": 128,
    "temperature": 0.0
  }'
```

Pass criteria: `choices[0].message.tool_calls` is non-empty, `function.name == "get_weather"`, and `function.arguments` parses as valid JSON with `city`.

## Gate 3 · Streaming SSE (`"stream": true`)

Verify `data: [DONE]` terminates cleanly and chunks carry valid `delta.content` / `delta.reasoning_content` without stalled tokens or malformed JSON.

## Gate 4 · Multimodal Vision (if `mmproj` / vision enabled)

Send a small base64 PNG in `image_url` content block and verify the model accurately describes it without crashing or spiking GTT.
