# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an x402 + AI starter kit demonstrating the x402 protocol for accountless payments integrated with Next.js, AI SDK, and Coinbase Developer Platform (CDP). The app showcases AI agents that can pay for tools, paywalled APIs, and bot-paywalled content using blockchain payments.

## Development Commands

```bash
# Install dependencies (uses pnpm)
pnpm install

# Run development server with Turbopack
pnpm dev
# or
npm run dev

# Build for production
pnpm build
# or
npm run build

# Type checking
pnpm typecheck
# or
npm run typecheck

# Start production server
pnpm start
# or
npm start
```

Note: Package manager is pnpm but npm commands work as well.

## Environment Setup

Required environment variables in `.env.local`:

- `CDP_API_KEY_ID` - Coinbase Developer Platform API key ID
- `CDP_API_KEY_SECRET` - CDP API key secret
- `CDP_WALLET_SECRET` - CDP wallet secret for server-managed wallets
- `NETWORK` - Optional, defaults to `base-sepolia` (testnet). Set to `base` for mainnet.
- `URL` - Optional, defaults to `http://localhost:3000`. Auto-set on Vercel.

Get credentials from: https://portal.cdp.coinbase.com

The app uses `@t3-oss/env-nextjs` for type-safe environment validation (see `src/lib/env.ts`).

## Architecture

### Payment Flow (x402 Protocol)

The app implements x402 payments using two server-managed accounts:

1. **Purchaser Account** (`src/lib/accounts.ts:getOrCreatePurchaserAccount`)
   - Created/retrieved via CDP SDK for the AI agent
   - Auto-funded from faucet on testnet when balance < $0.50 USDC
   - Used by AI agent to pay for MCP tools

2. **Seller Account** (`src/lib/accounts.ts:getOrCreateSellerAccount`)
   - Receives payments for protected content and tools
   - Address used as recipient in x402 middleware and MCP server

### MCP (Model Context Protocol) Integration

**MCP Server** (`src/app/mcp/route.ts`):
- Exposed at `/mcp` endpoint
- Created using `x402-mcp` package's `createPaidMcpHandler`
- Defines both paid tools (with `price` field) and free tools
- Examples: `get_random_number`, `add` (both $0.001), `hello-remote` (free)
- Tools accept Zod schemas for input validation

**MCP Client** (`src/app/api/chat/route.ts`):
- Connects to MCP server via `StreamableHTTPClientTransport`
- Wrapped with `withPayment()` to enable x402 payment capability
- Uses Purchaser account to pay for tools
- Integrates with AI SDK's `streamText` for agent execution
- System prompt enforces user confirmation before payments

### Paywall Middleware

**Payment Middleware** (`src/middleware.ts`):
- Uses `x402-next` package's `paymentMiddleware`
- Configures protected routes with prices (e.g., `/blog` at $0.001, `/api/add` at $0.005)
- For API routes: always enforces payment
- For pages: only enforces payment for bots/scrapers (detected via user-agent)
- Bot detection includes GPTBot, ClaudeBot, Perplexity, and others
- Can bypass detection with `?bot=true` query param for testing

### AI Chat Implementation

**Chat API** (`src/app/api/chat/route.ts`):
- Receives messages and model choice from client
- Creates MCP client with payment capability
- Merges MCP tools with local tools (e.g., `hello-local`)
- Uses AI SDK's `streamText` with step limit of 5
- Returns UI stream response with sources and reasoning
- Includes network metadata in messages
- Enforces payment confirmation in system prompt

### Key Routes

- `/` - Main chat interface (AI agent playground)
- `/playground` - API playground for testing x402 payments
- `/blog` - Paywalled page (for bots only)
- `/api/chat` - AI chat stream endpoint
- `/api/add` - Paywalled API endpoint (adds two numbers)
- `/api/bot` - Bot-specific endpoint
- `/mcp` - MCP server endpoint

### Account Management

Server-managed wallets are created/retrieved by name using CDP SDK:
- Account creation is idempotent (get-or-create pattern)
- Accounts persist across requests via CDP backend
- Testnet auto-funding logic prevents payment failures during development
- Uses viem for blockchain interactions (public client, account conversion)

### Network Configuration

Supports two networks via `env.NETWORK`:
- `base-sepolia` (default): Testnet with fake USDC, includes auto-faucet
- `base`: Mainnet with real USDC, requires manual funding

Chain config mapping in `src/lib/accounts.ts` uses viem's chain definitions.

## Testing Payments

On `base-sepolia` testnet:
- Purchaser account auto-requests USDC from faucet when low
- Manual faucet access: https://portal.cdp.coinbase.com/products/faucet?token=USDC&network=base-sepolia
- All payments use fake money

On `base` mainnet:
- Manually fund Purchaser account with real USDC
- Check balance in CDP dashboard: https://portal.cdp.coinbase.com/products/server-wallet?accountType=evm-eoa

## Tech Stack Notes

- **Next.js 15.5**: App router, server actions, middleware
- **AI SDK**: Agent orchestration, tool calling, streaming responses
- **Coinbase CDP SDK**: Server wallet management, faucet requests
- **x402 packages**: `@coinbase/x402`, `x402-next`, `x402-mcp`, `x402-fetch`
- **viem**: Ethereum interactions, account management
- **@modelcontextprotocol/sdk**: MCP client/server primitives
- **Zod**: Runtime validation for env vars, API inputs, MCP tool schemas

## Deployment

Vercel deployment:
1. Set all required env vars in Vercel project settings
2. Set `NETWORK=base` for mainnet (or omit for testnet)
3. Ensure Purchaser account has sufficient USDC on mainnet
4. `URL` env var is auto-populated from `VERCEL_PROJECT_PRODUCTION_URL`

---

# 中文翻译

本文件为 Claude Code (claude.ai/code) 在此仓库中工作时提供指导。

## 项目概述

这是一个 x402 + AI 启动套件，展示了将 x402 协议用于无账户支付，并与 Next.js、AI SDK 和 Coinbase 开发者平台（CDP）集成。该应用展示了 AI 代理如何使用区块链支付来购买工具、访问付费墙保护的 API 和机器人付费墙内容。

## 开发命令

```bash
# 安装依赖（使用 pnpm）
pnpm install

# 使用 Turbopack 运行开发服务器
pnpm dev
# 或者
npm run dev

# 生产环境构建
pnpm build
# 或者
npm run build

# 类型检查
pnpm typecheck
# 或者
npm run typecheck

# 启动生产服务器
pnpm start
# 或者
npm start
```

注意：包管理器是 pnpm，但 npm 命令也可以使用。

## 环境配置

在 `.env.local` 中需要配置的环境变量：

- `CDP_API_KEY_ID` - Coinbase 开发者平台 API 密钥 ID
- `CDP_API_KEY_SECRET` - CDP API 密钥密文
- `CDP_WALLET_SECRET` - CDP 钱包密文（用于服务器管理的钱包）
- `NETWORK` - 可选，默认为 `base-sepolia`（测试网）。设置为 `base` 表示主网。
- `URL` - 可选，默认为 `http://localhost:3000`。在 Vercel 上会自动设置。

获取凭证：https://portal.cdp.coinbase.com

应用使用 `@t3-oss/env-nextjs` 进行类型安全的环境变量验证（参见 `src/lib/env.ts`）。

## 架构说明

### 支付流程（x402 协议）

应用使用两个服务器管理的账户来实现 x402 支付：

1. **购买者账户（Purchaser Account）** (`src/lib/accounts.ts:getOrCreatePurchaserAccount`)
   - 通过 CDP SDK 为 AI 代理创建/获取
   - 在测试网上当余额 < $0.50 USDC 时自动从水龙头获取资金
   - 由 AI 代理用于支付 MCP 工具费用

2. **销售者账户（Seller Account）** (`src/lib/accounts.ts:getOrCreateSellerAccount`)
   - 接收受保护内容和工具的支付
   - 地址用作 x402 中间件和 MCP 服务器中的收款方

### MCP（模型上下文协议）集成

**MCP 服务器** (`src/app/mcp/route.ts`)：
- 在 `/mcp` 端点暴露
- 使用 `x402-mcp` 包的 `createPaidMcpHandler` 创建
- 定义付费工具（带 `price` 字段）和免费工具
- 示例：`get_random_number`、`add`（均为 $0.001）、`hello-remote`（免费）
- 工具使用 Zod 架构进行输入验证

**MCP 客户端** (`src/app/api/chat/route.ts`)：
- 通过 `StreamableHTTPClientTransport` 连接到 MCP 服务器
- 使用 `withPayment()` 包装以启用 x402 支付功能
- 使用购买者账户支付工具费用
- 与 AI SDK 的 `streamText` 集成用于代理执行
- 系统提示强制要求在支付前获得用户确认

### 付费墙中间件

**支付中间件** (`src/middleware.ts`)：
- 使用 `x402-next` 包的 `paymentMiddleware`
- 配置受保护路由及其价格（例如，`/blog` 为 $0.001，`/api/add` 为 $0.005）
- API 路由：始终强制支付
- 页面：仅对机器人/爬虫强制支付（通过 user-agent 检测）
- 机器人检测包括 GPTBot、ClaudeBot、Perplexity 等
- 可以使用 `?bot=true` 查询参数绕过检测进行测试

### AI 聊天实现

**聊天 API** (`src/app/api/chat/route.ts`)：
- 从客户端接收消息和模型选择
- 创建具有支付功能的 MCP 客户端
- 将 MCP 工具与本地工具合并（例如 `hello-local`）
- 使用 AI SDK 的 `streamText`，步骤限制为 5
- 返回带有来源和推理的 UI 流响应
- 在消息中包含网络元数据
- 在系统提示中强制支付确认

### 关键路由

- `/` - 主聊天界面（AI 代理游乐场）
- `/playground` - 用于测试 x402 支付的 API 游乐场
- `/blog` - 付费墙页面（仅针对机器人）
- `/api/chat` - AI 聊天流端点
- `/api/add` - 付费墙 API 端点（两数相加）
- `/api/bot` - 机器人专用端点
- `/mcp` - MCP 服务器端点

### 账户管理

使用 CDP SDK 通过名称创建/获取服务器管理的钱包：
- 账户创建是幂等的（获取或创建模式）
- 账户通过 CDP 后端在请求间持久化
- 测试网自动充值逻辑防止开发过程中的支付失败
- 使用 viem 进行区块链交互（公共客户端、账户转换）

### 网络配置

通过 `env.NETWORK` 支持两个网络：
- `base-sepolia`（默认）：使用假 USDC 的测试网，包含自动水龙头
- `base`：使用真实 USDC 的主网，需要手动充值

`src/lib/accounts.ts` 中的链配置映射使用 viem 的链定义。

## 测试支付

在 `base-sepolia` 测试网上：
- 购买者账户在余额不足时自动从水龙头请求 USDC
- 手动水龙头访问：https://portal.cdp.coinbase.com/products/faucet?token=USDC&network=base-sepolia
- 所有支付使用假币

在 `base` 主网上：
- 手动为购买者账户充值真实 USDC
- 在 CDP 仪表板中检查余额：https://portal.cdp.coinbase.com/products/server-wallet?accountType=evm-eoa

## 技术栈说明

- **Next.js 15.5**：App 路由、服务器操作、中间件
- **AI SDK**：代理编排、工具调用、流式响应
- **Coinbase CDP SDK**：服务器钱包管理、水龙头请求
- **x402 包**：`@coinbase/x402`、`x402-next`、`x402-mcp`、`x402-fetch`
- **viem**：以太坊交互、账户管理
- **@modelcontextprotocol/sdk**：MCP 客户端/服务器原语
- **Zod**：环境变量、API 输入、MCP 工具架构的运行时验证

## 部署

Vercel 部署：
1. 在 Vercel 项目设置中设置所有必需的环境变量
2. 为主网设置 `NETWORK=base`（或省略以使用测试网）
3. 确保购买者账户在主网上有足够的 USDC
4. `URL` 环境变量会从 `VERCEL_PROJECT_PRODUCTION_URL` 自动填充
