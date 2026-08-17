# Agent Note: 空 pi-ai 流错误进入瞬态恢复

Status: implemented

[English](2026-08-17-empty-pi-ai-stream-transport-retry.md) | 中文

## Problem

OpenAI Completions 兼容网关可能在没有 HTTP 错误正文的情况下关闭流式响应。pi-ai 可能将这一结果保留为带有显式空 `errorMessage` 的 assistant error。Harness 原先把该值分类为 `PI_AI_ERROR`，因此已安装的 `dsh-llm-retry` 不会重试这个瞬态连接失败。

## Decision

`classifyPiAiError()` 将显式空白错误文本分类为 `TRANSPORT`。缺少 `errorMessage` 的情况继续映射为诊断回退值 `pi-ai stream error` 和 `PI_AI_ERROR`，因为其根因未知。

默认普通重试策略会对包括 `TRANSPORT` 在内的瞬态错误最多重试五次。`dsh-llm-retry` 负责退避、取消、持久化重试事件和用户可见的重试状态；pi-ai 适配器只提供稳定的失败代码。

## Alternatives considered

**重试全部 `PI_AI_ERROR`。** 拒绝，因为该类别也表示 pi-ai 未暴露根因的提供方失败。只重试显式空流错误，可以将自动恢复限制在已观察到的传输失败形式。

**在 pi-ai 适配器内增加私有重试循环。** 拒绝，因为 `dsh-llm-retry` 已负责重试预算、取消、退避、持久化事件和用户可见的重试状态。

## Consequences

空 pi-ai 流错误会消耗已配置的瞬态重试预算，之后回合才会成为终态失败。网关返回明确 HTTP、认证、额度、校验或超时错误时，仍保持既有分类。

## Testing

`packages/llm/llm-pi-ai/tests/convert.spec.ts` 验证显式空错误文本映射为 `TRANSPORT`。`packages/llm/llm-retry/tests/transport-recovery.spec.ts` 验证 `TRANSPORT` 失败会通过真实 HTTP/SSE 恢复路径重试。
