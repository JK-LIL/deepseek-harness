# Agent Note: Empty pi-ai stream errors enter transient recovery

Status: implemented

English | [中文](2026-08-17-empty-pi-ai-stream-transport-retry.zh.md)

## Problem

An OpenAI Completions-compatible gateway can close a streaming response without an HTTP error body. pi-ai may preserve that outcome as an assistant error with an explicit empty `errorMessage`. The Harness classified that value as `PI_AI_ERROR`, so the installed `dsh-llm-retry` plugin did not retry a transient connection failure.

## Decision

`classifyPiAiError()` classifies an explicit blank error message as `TRANSPORT`. A missing `errorMessage` continues to map to the diagnostic fallback `pi-ai stream error` and `PI_AI_ERROR`, because its cause is unknown.

The default normal retry policy permits five retries for transient codes, including `TRANSPORT`. `dsh-llm-retry` owns the backoff and durable retry events; the pi-ai adapter only supplies the stable failure code.

## Alternatives considered

**Retry every `PI_AI_ERROR`.** Rejected because that category also represents provider failures whose cause pi-ai did not expose. Retrying only an explicitly blank stream error limits automatic recovery to the observed transport failure form.

**Add a private retry loop in the pi-ai adapter.** Rejected because `dsh-llm-retry` already owns retry budget, cancellation, backoff, durable events, and user-visible retry state.

## Consequences

An empty pi-ai stream error consumes the configured transient retry budget before a turn becomes terminal. A gateway that returns an explicit HTTP, authentication, quota, validation, or timeout error keeps its existing classification.

## Testing

`packages/llm/llm-pi-ai/tests/convert.spec.ts` verifies explicit empty error text maps to `TRANSPORT`. `packages/llm/llm-retry/tests/transport-recovery.spec.ts` verifies that `TRANSPORT` failures are retried through the real HTTP/SSE recovery path.
