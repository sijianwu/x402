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



我来用通俗易懂的语言给你详细解释这个项目和 x402 协议。

  什么是 x402 协议？

  想象一下这个场景：

  传统的网上付费流程：
  1. 你想看一篇付费文章
  2. 需要先注册账号
  3. 绑定信用卡或支付宝
  4. 充值或订阅
  5. 才能看内容

  x402 协议的方式：
  1. 你想看付费文章
  2. 直接支付 0.001 美元（就像投币）
  3. 立即看到内容
  4. 不需要注册，不需要记住密码，不需要订阅

  核心特点：
  - 无账户支付：就像你去自动售货机买饮料，投币就行，不需要先注册会员
  - 微支付：可以支付几分钱、几厘钱，不像传统支付需要最低金额
  - 即时交易：不需要等待审核，支付后立即生效
  - 建立在 HTTP 上：就像给普通的网页请求加了一个"付费"功能

  为什么需要 x402？

  问题 1：AI 时代的新需求
  - AI 代理（机器人）需要自动调用各种工具和 API
  - 比如：天气查询、数据分析、图片生成
  - 这些工具可能需要付费，但 AI 不能像人类一样填表单、输密码

  问题 2：内容创作者被爬虫白嫖
  - 你辛苦写的文章
  - GPT、Claude 等 AI 的爬虫免费抓走了
  - 用来训练模型，但你没收到一分钱

  x402 的解决方案：
  - AI 带着"数字钱包"来访问你的内容
  - 自动支付微小费用（比如 0.001 美元）
  - 内容创作者终于能从 AI 爬虫那里赚钱了

  这个项目是干什么的？

  这是一个完整的示例应用，展示如何使用 x402 协议。

  核心角色

  1. AI 代理（带钱包的机器人）
  - 就像一个有零钱包的助手
  - 当它需要使用工具时，自动掏钱支付
  - 比如：计算两个数字相加（需要付 0.001 美元）

  2. 工具提供者（卖服务的）
  - 提供各种付费工具
  - 设置价格（比如：随机数生成器 0.001 美元/次）
  - 收到付款后才提供服务

  3. 两个"银行账户"
  - 购买者账户（Purchaser）：AI 代理的钱包，用来花钱
  - 销售者账户（Seller）：商家的收款账户，用来收钱

  实际运行流程

  让我举个例子，用户和 AI 聊天：

  用户：帮我生成一个 1-100 的随机数

  AI 思考：我需要调用 get_random_number 工具
  AI 发现：这个工具要 0.001 美元

  AI：我需要使用一个工具，费用是 0.001 美元，可以吗？
  用户：可以

  [后台发生的事情]
  1. AI 从"购买者钱包"拿出 0.001 美元
  2. 通过区块链转账给"销售者账户"
  3. 工具收到钱，生成随机数
  4. 把结果返回给 AI

  AI：给你生成的随机数是 42

  三大应用场景

  场景 1：AI 聊天购买工具（/api/chat）
  - 你和 AI 对话
  - AI 需要调用付费工具时会先问你
  - 你同意后，AI 自动支付并使用工具

  场景 2：付费墙 API（/api/add）
  - 你写了一个"两数相加"的 API
  - 任何人调用都要付 0.005 美元
  - 付款了才能用

  场景 3：内容付费墙（/blog）
  - 你的博客文章
  - 人类访问免费
  - 但 AI 爬虫（GPT、Claude 等）想看，必须付 0.001 美元
  - 这样你的内容被 AI 训练时，你能获得收益

  技术实现（简化版）

  测试环境（沙盒）

  网络：base-sepolia（测试网）
  货币：假的 USDC（测试币）
  来源：自动从"水龙头"获取免费测试币
  用途：开发测试，不花真钱

  生产环境（真实）

  网络：base（以太坊 Base 链）
  货币：真的 USDC（美元稳定币）
  来源：需要自己充值真钱
  用途：上线运营，真实交易

  关键代码位置

  1. 账户管理（src/lib/accounts.ts）
  // 创建/获取购买者账户
  // 就像给 AI 开一个银行账户
  getOrCreatePurchaserAccount()

  // 如果余额不足 0.5 美元，自动充值（测试网）
  if (balance < 0.5) {
    requestFromFaucet() // 从水龙头要测试币
  }

  2. MCP 服务器（src/app/mcp/route.ts）
  // 定义付费工具
  server.paidTool(
    "add",           // 工具名：加法计算器
    "Add two numbers", // 描述
    { price: 0.001 }, // 价格：0.001 美元
    { a: number, b: number }, // 输入参数
    async (args) => {
      return args.a + args.b // 执行计算
    }
  )

  3. 付费墙中间件（src/middleware.ts）
  // 设置哪些路由需要付费
  paymentMiddleware({
    "/blog": { price: "$0.001" },    // 博客 0.001 美元
    "/api/add": { price: "$0.005" }  // API 0.005 美元
  })

  // 检测是否是 AI 爬虫
  if (isBot(userAgent)) {
    // 是爬虫，要收费！
    return requirePayment()
  } else {
    // 是真人，免费看
    return next()
  }

  4. AI 聊天集成（src/app/api/chat/route.ts）
  // 创建带支付功能的 MCP 客户端
  const mcpClient = createMCPClient()
    .then(client => withPayment(client, { account }))
    // ↑ 这一行给 AI 装上了"钱包"

  // AI 使用工具时会自动支付
  streamText({
    tools: await mcpClient.tools(), // 获取所有工具（包括付费的）
    system: "在支付前一定要先问用户确认" // 安全提示
  })

  实际运行示例

  开发环境测试

  第一步：启动项目
  npm install
  npm run dev

  第二步：访问页面
  - 打开 http://localhost:3000
  - 看到 AI 聊天界面

  第三步：测试对话
  你：帮我计算 5 + 3

  AI：我需要调用 add 工具，费用 0.001 美元，可以吗？

  你：好的

  [后台]
  - 从购买者钱包扣款 0.001 美元（测试币）
  - 转账到销售者账户
  - 调用 add(5, 3)
  - 返回结果

  AI：计算结果是 8

  API 测试

  访问付费 API：
  curl http://localhost:3000/api/add \
    -H "Content-Type: application/json" \
    -d '{"a": 5, "b": 3}'

  # 返回：402 Payment Required（需要付款）
  # 响应头包含付款信息（钱包地址、金额、如何支付）

  # 付款后再次请求
  # 返回：{"result": 8}

  爬虫付费测试

  模拟 AI 爬虫访问博客：
  # 普通访问（免费）
  curl http://localhost:3000/blog

  # 模拟爬虫（需要付费）
  curl http://localhost:3000/blog?bot=true
  # 返回：402 Payment Required

  # 或者伪装成 GPTBot
  curl http://localhost:3000/blog \
    -H "User-Agent: GPTBot"
  # 也返回：402 Payment Required

  为什么这个项目很重要？

  1. AI 经济的基础设施
  - AI 代理需要自动购买服务
  - 就像人类需要电商平台一样
  - x402 是 AI 时代的"支付宝"

  2. 内容创作者的新收入来源
  - 你的文章被 AI 训练，你应该得到报酬
  - 每次 GPT 爬你的网站，都要付钱
  - 积少成多，可能比广告赚得多

  3. 微支付经济
  - 传统支付有手续费下限（比如最少 0.1 美元）
  - 区块链可以支付 0.001 美元甚至更少
  - 适合按次付费、按量付费

  4. 隐私保护
  - 不需要注册账号，不泄露个人信息
  - 就像用现金买东西，不留痕迹
  - 但交易本身是透明和可验证的

  总结

  x402 协议简单说就是：
  - 给网络请求加上"投币"功能
  - AI 机器人可以自动付钱买服务
  - 内容创作者能从 AI 爬虫那里收费
  - 不需要注册账号，不需要订阅，即付即用

  这个项目展示了：
  - 如何让 AI 代理带着钱包工作
  - 如何创建付费工具和 API
  - 如何对 AI 爬虫收费，但对真人免费
  - 完整的测试和生产环境配置

  未来想象：
  - AI 助手帮你订餐、订票，全程自动支付
  - 你写的代码被 AI 使用，自动收到版税
  - 网站按"阅读量"收费，AI 读一次付一次钱
  - 建立一个 AI 之间互相交易的经济体系

  这就是 x402 协议和这个项目要实现的未来！




  好的！我已经修改了代码，现在使用 OpenAI SDK 而不是 AI Gateway。但是你需要配置一个 OpenAI API 密钥。

  🔑 获取 OpenAI API 密钥

  步骤：

  1. 访问 OpenAI 网站
  https://platform.openai.com/api-keys
  2. 登录或注册账号
    - 如果没有账号，需要先注册
    - 完成邮箱验证
  3. 创建 API 密钥
    - 点击 "Create new secret key"
    - 给密钥起个名字（如 "x402-ai-starter"）
    - 复制生成的密钥（格式：sk-proj-...）
    - 重要：密钥只显示一次，必须立即保存！
  4. 配置到环境变量
  将你的 OpenAI API 密钥填入 .env.local 文件：

  OPENAI_API_KEY=sk-proj-your-key-here

  💰 关于费用

  - OpenAI API 按使用付费
  - 新账号通常有免费额度（$5-$18，视地区而定）
  - GPT-4o 费用：约 $0.005 / 1K tokens
  - 测试这个项目只会花几分钱

  ---
  替代方案：使用免费的本地模型

  如果不想付费，可以使用开源模型（如 Ollama）：

  # 安装 Ollama
  brew install ollama

  # 运行 Ollama
  ollama run llama2

  然后修改代码使用 Ollama（需要额外配置）。

  ---
  下一步

  1. 获取 OpenAI API 密钥
  2. 填入 .env.local 文件
  3. 运行 npm run dev

  你准备好了吗？获取到 API 密钥后告诉我，我帮你配置并启动！
  