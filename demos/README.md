# Demos

这个文件夹包含了多个 Stagehand demo，用于测试不同的配置和边界情况。

## 运行方式

```bash
# 使用 pnpm tsx 运行任意 demo
pnpm tsx demos/01-local-browser.ts
pnpm tsx demos/02-deepseek-local.ts
pnpm tsx demos/03-deepseek-reasoner.ts
```

## Demo 列表

### 01-local-browser.ts
- **环境**: 本地浏览器 (`env: "LOCAL"`)
- **模型**: Google Gemini 2.5 Flash
- **用途**: 测试本地浏览器环境，无需 Browserbase
- **要求**: `GOOGLE_GENERATIVE_AI_API_KEY`

### 02-deepseek-local.ts
- **环境**: 本地浏览器 (`env: "LOCAL"`)
- **模型**: DeepSeek Chat (`deepseek/deepseek-chat`)
- **用途**: 测试 DeepSeek 模型在本地环境的表现
- **要求**: `DEEPSEEK_API_KEY`
- **状态**: ✅ 完全可用

### 03-deepseek-reasoner.ts
- **环境**: 本地浏览器 (`env: "LOCAL"`)
- **模型**: DeepSeek Reasoner (`deepseek/deepseek-reasoner`)
- **用途**: 测试 DeepSeek 推理模型（更强的推理能力）
- **要求**: `DEEPSEEK_API_KEY`
- **状态**: ⚠️ Extract/Act/Observe 可用，Agent 模式需要特殊配置

## 环境变量配置

确保在项目根目录的 `.env` 文件中配置了相应的 API keys：

```env
# Google Gemini
GOOGLE_GENERATIVE_AI_API_KEY=your_key_here

# DeepSeek
DEEPSEEK_API_KEY=your_key_here
```

## 注意事项

- 所有 demo 使用本地浏览器，不需要 Browserbase 配置
- DeepSeek Reasoner 在 Agent 模式下可能需要额外的配置
- 如果遇到网络连接问题，可能需要配置代理

