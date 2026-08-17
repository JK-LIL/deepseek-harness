# Agent Note: OpenAI 兼容路由可禁用 developer role

Status: implemented

[English](2026-08-16-openai-developer-role-compat.md) | 中文

## Problem

pi-ai 会自动判断未被其他规则识别的 OpenAI Completions 端点支持 `developer` role。因此其序列化器会把推理模型的系统提示编码为 `messages[0].role: "developer"`。只接受 `system`、`user`、`assistant` 和 `tool` 的 OpenAI 兼容网关会拒绝整个请求，即使它支持所选的推理档位。

Harness 已公开两个 OpenAI Completions 推理兼容字段，但没有公开 pi-ai 的 `supportsDeveloperRole`。部署无法在保留推理的同时仅修正不兼容的消息 role。

## Decision

`PiAiCompatProfile` 在路由和模型层公开 `supportsDeveloperRole`。它遵循既有的模型 → 路由 → 已安装 catalog → pi-ai URL 推断优先级，并且只会传给 `openai-completions` 模型的 `OpenAICompletionsCompat`。

`supportsDeveloperRole: false` 会让 pi-ai 用 `role: "system"` 序列化推理模型的系统提示；它不会改变选定的推理档位或其 `reasoning_effort` 协议值。回归测试经由手工声明路由发送 Max 请求，同时断言 `reasoning_effort: "max"` 和首条 `system` 消息。

## Alternatives considered

**为路由关闭推理。** 拒绝，因为这只是通过移除所需的 Max 能力绕过序列化分支，而不是声明网关真实支持的 role。

**修改 pi-ai 的自动检测。** 拒绝，因为 URL 级默认值无法识别每个私有网关。pi-ai 已经提供逐模型的兼容覆盖；缺陷是 Harness 少了这个配置字段。

**在 Harness 适配器中改写消息。** 拒绝，因为协议序列化器拥有最终 OpenAI 消息 role，预序列化改写会重复 pi-ai 的提供方逻辑。

## Consequences

私有 OpenAI Completions 网关可以在显式拒绝 `developer` role 的同时保持推理启用。新字段仅限 `openai-completions`；非 OpenAI 协议路由保持各自的系统提示编码，并会拒绝该字段的模型级用法。

## Testing

`packages/llm/llm-pi-ai/tests/adapter.spec.ts` 验证当路由声明 `supportsDeveloperRole: false` 时，序列化请求同时带有 `reasoning_effort: "max"` 与 `messages[0].role: "system"`。
