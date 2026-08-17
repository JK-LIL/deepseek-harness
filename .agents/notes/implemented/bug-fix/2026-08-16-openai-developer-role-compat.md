# Agent Note: OpenAI-compatible routes can disable the developer role

Status: implemented

English | [中文](2026-08-16-openai-developer-role-compat.zh.md)

## Problem

pi-ai auto-detects that an otherwise unrecognized OpenAI Completions endpoint supports the `developer` role. Its serializer consequently emits a reasoning model's system prompt as `messages[0].role: "developer"`. An OpenAI-compatible gateway that accepts only `system`, `user`, `assistant`, and `tool` rejects the entire request, even when it supports the selected reasoning effort.

The Harness exposed two OpenAI Completions reasoning compat fields but withheld pi-ai's `supportsDeveloperRole` field. A deployment could not retain reasoning while correcting only the incompatible message role.

## Decision

`PiAiCompatProfile` exposes `supportsDeveloperRole` at route and model scope. It resolves with the existing model → route → installed catalog → pi-ai URL-detection precedence and is forwarded to `OpenAICompletionsCompat` only for `openai-completions` models.

`supportsDeveloperRole: false` makes pi-ai serialize a reasoning model's system prompt with `role: "system"`; it does not alter the selected reasoning effort or its `reasoning_effort` wire value. The regression test sends a Max request through a declared route and asserts both `reasoning_effort: "max"` and a `system` first message.

## Alternatives considered

**Disabling reasoning for the route.** Rejected because it avoids the serializer branch by removing the required Max capability rather than declaring the gateway's actual role support.

**Patching pi-ai's automatic detection.** Rejected because a URL-level default cannot identify every private gateway. pi-ai already provides the per-model compatibility override; the missing Harness configuration field was the defect.

**Rewriting messages in the Harness adapter.** Rejected because the protocol serializer owns the final OpenAI message role, and a pre-serialization rewrite would duplicate pi-ai's provider logic.

## Consequences

Private OpenAI Completions gateways can keep reasoning enabled while explicitly declining the `developer` role. The new field is limited to `openai-completions`; non-OpenAI protocol routes retain their native system-prompt encoding and reject a model-level use of the field.

## Testing

`packages/llm/llm-pi-ai/tests/adapter.spec.ts` verifies the serialized request has `reasoning_effort: "max"` and `messages[0].role: "system"` when the route declares `supportsDeveloperRole: false`.
