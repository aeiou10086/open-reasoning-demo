# Open Reasoning Demo — Thinking-Signature Unsealed

一个单文件 HTML demo：用你自己的 API key 调真实模型，演示 **thinking-signature 重放恢复隐藏推理** 的机制（即 [liangsong.top / Open Reasoning](https://liangsong.top/) 与 [s-JoL/open-reasoning](https://github.com/s-JoL/open-reasoning) issue #1 公开讨论的方法）。

> 纯前端，浏览器直连，无后端。Key 只存在页面内存，刷新即丢，不外发。

## 机制

Anthropic 扩展思维（extended thinking）会返回一个 `thinking.signature`——它是一个**信封**：可读元数据（模型版本、thinking 标签、UUID）+ 不透明加密载荷（含推理内容）。把 signature 重放回 API（构造历史 assistant turn `thinking:"" + signature` + recovery 指令），服务端会解密信封、把 thinking 重新注入，模型即可“回忆/重建”出之前的隐藏推理。

```
生成： user prompt → adaptive thinking (display:omitted) → answer + signature(隐藏推理)
恢复： replay [thinking:"" + signature + answer] + recovery 指令 → 模型重建推理
```

## 两种模式

- **💬 Live Conversation**：问模型一个问题（默认带入一道小学作文题），它只在 hidden thinking 里推理、你只看到答案；点「解锁推理视图」用 signature 重放出隐藏推理，并显示 `recovered_tokens / thinking_tokens / alignment`。
- **🔑 Prove It Yourself (BYOK)**：选一个只有你知道的 secret，让模型藏进 hidden thinking（可见回复只有 `Done.`），你只把 signature 交给本页，看 secret 能否被读回——证明恢复是真的、不是事后重生成。

## 用法

1. 浏览器打开 `demo.html`（双击 `file://` 即可；若浏览器限制 fetch，用 `python3 -m http.server` 再访问）。
2. 填 **API Base URL / API Key / Model**。
   - 官方 `https://api.anthropic.com`：demo 会自动带上 `x-api-key` / `anthropic-version` / `anthropic-dangerous-direct-browser-access` 头。
   - 其他兼容 Anthropic `/v1/messages` 的端点：用 `Authorization: Bearer` 即可。
3. 默认模型 `claude-sonnet-5`（已验证可用）。

## 限制（重要，请诚实看待）

- **只恢复你自己的推理**：你需要自己那次对话产生的 signature；本 demo 无法读取他人会话。
- **不是逐字原文**：恢复的是**重建**，原始 thinking 只存在于服务端、无 ground truth。`alignment≈1` 只说明恢复 trace 的**长度**贴合原 thinking（length-consistency 间接信号），不等于内容逐字相同。
- **模型相关**：
  - `claude-sonnet-5`：BYOK 短 secret 可靠恢复（实测 12/12 精确命中）；长 CoT 恢复非确定、alignment 有波动。
  - `claude-fable-5`：**不可用**——模型安全策略拒绝藏 secret、也拒绝复现 hidden reasoning（`stop=refusal`），连 signature 都不产生。同一套重放方法能否落地，由模型安全策略决定。
- 篡改 signature 会被服务端拒绝（`Invalid signature`）——signature 是密码学完整性保护的。

## 文件

- `demo.html` — 自包含 demo（内联 CSS + JS，无外部依赖）。

## 说明

本 demo 用于理解 thinking-signature 重放机制的研究/教学。它只在你自己的 key 与自己的对话上工作，不提取他人数据。方法部分公开来源于 s-JoL/open-reasoning 仓库与 issue #1 的讨论。
