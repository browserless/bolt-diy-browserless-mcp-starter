# Browserless MCP Agent Starter

A minimal Next.js app that turns the [Browserless MCP server](https://mcp.browserless.io/mcp) into a chat-driven browser-automation agent. Ask it to screenshot a page, scrape content, crawl a site, or run a custom function in a headless browser — the LLM picks the right MCP tool and returns the result.

Part of **[Browserless](https://www.browserless.io/?utm_source=github&utm_medium=referral&utm_campaign=bolt-diy-browserless-mcp-starter&utm_content=top-banner)**: real browsers for AI agents and automation, in our cloud or yours.

[Get a free API key](https://www.browserless.io/signup/email?plan=free&utm_source=github&utm_medium=referral&utm_campaign=bolt-diy-browserless-mcp-starter&utm_content=cta-api-key) · [Docs](https://docs.browserless.io/mcp/clients/bolt?utm_source=github&utm_medium=referral&utm_campaign=bolt-diy-browserless-mcp-starter&utm_content=cta-docs) · [Set up](#setup)

## What you get

- Next.js 15 (App Router) + React 19 + TypeScript
- [`@modelcontextprotocol/sdk`](https://www.npmjs.com/package/@modelcontextprotocol/sdk) Streamable-HTTP client
- [Vercel AI SDK](https://sdk.vercel.ai) (`experimental_createMCPClient` + `streamText`) orchestrating the tool loop
- A simple chat UI that streams responses and shows which MCP tool ran

## Prerequisites

Node.js 26.x for local development, or the platform default on Bolt/StackBlitz.

<details>
<summary><b>Node runtime notes for local, Bolt and hosting</b></summary>

For native local development, use Node.js **26.x** with
`nvm install 26 && nvm use 26`. On Linux, the official binary
requires `libatomic.so.1` (`libatomic1` on Debian/Ubuntu).

For Bolt/StackBlitz WebContainers, keep the platform's supported runtime.
As of November 2026, its default is Node.js 24 and Node.js 26 support is
[still planned](https://github.com/stackblitz/webcontainer-core/issues/560).
There is deliberately no `.nvmrc` or `.node-version`: WebContainers reads
`.nvmrc`, and Netlify reads both, so a native-local version file could also
change platform runtime selection.

Deployment runtimes must be checked separately. Vercel supports **26.x** but
manages minor/patch updates rather than guaranteeing a particular patch. Netlify
selects build Node separately from its AWS Lambda-backed Functions runtime;
confirm both supported versions before changing a site's settings.

</details>

1. A Browserless API key: [sign up for free](https://www.browserless.io/signup/email?plan=free&utm_source=github&utm_medium=referral&utm_campaign=bolt-diy-browserless-mcp-starter&utm_content=prerequisites).
2. An OpenAI API key — [platform.openai.com/api-keys](https://platform.openai.com/api-keys). (Swap in any provider supported by the Vercel AI SDK by editing `app/api/chat/route.ts`.)

## Setup

```bash
npm install
cp .env.example .env.local
# edit .env.local and fill in BROWSERLESS_API_KEY and OPENAI_API_KEY
npm run dev
```

Open http://localhost:3000 and try:

> `search good python tutorials`
> `go to all recipes and find a good recipe for eggplant ratatouille`
> `extract all links from browserless.io`

## How it works

`app/api/chat/route.ts` is the server-side bridge:

1. Opens a `StreamableHTTPClientTransport` to `https://mcp.browserless.io/mcp` with `Authorization: Bearer ${BROWSERLESS_API_KEY}`.
2. Calls `experimental_createMCPClient({ transport })` and `mcpClient.tools()` to discover every tool the Browserless MCP server exposes (agent, scrape, screenshot, crawl, search, function, …).
3. Passes those tools into `streamText({ model, messages, tools, maxSteps: 8 })` — the LLM decides when to call them.
4. Streams the result back to the React client via `useChat()`.

## Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `BROWSERLESS_API_KEY` | yes | Sent as `Authorization: Bearer …` to the MCP server |
| `OPENAI_API_KEY` | yes | Drives the agent loop. Replace with another provider in `route.ts` if you prefer |

## Customizing

- **Swap models / providers:** replace `openai('gpt-4o-mini')` with any `ai` SDK model (`@ai-sdk/anthropic`, `@ai-sdk/google`, etc.).
- **Narrow the tool surface:** filter `tools` before passing to `streamText` — e.g. `{ browserless_smartscraper: tools.browserless_smartscraper }`.
- **Persist sessions:** Browserless MCP supports session headers; add them in the `StreamableHTTPClientTransport` `requestInit.headers`.

## More from Browserless

- [`browserless`](https://github.com/browserless/browserless): headless browsers for Puppeteer and Playwright, in Docker or our cloud.
- [`browserless-mcp`](https://github.com/browserless/browserless-mcp): give any AI agent a real browser through the Model Context Protocol.
- [`browserless-cli`](https://github.com/browserless/browserless-cli): turn logins from your local browser into reusable cloud profiles, from your terminal.
- [`bap-py`](https://github.com/browserless/bap-py): Python client for the Browser Automation Protocol (BAP).
- Other plugins: [Claude Code](https://github.com/browserless/claude-plugin), [Cursor](https://github.com/browserless/cursor-mcp-plugin), [Gemini CLI](https://github.com/browserless/gemini-extension), [n8n](https://github.com/browserless/n8n-nodes-browserless-api), [Dify](https://github.com/browserless/dify-plugin).
- Framework examples: [LangChain](https://github.com/browserless/browserless-langchain), [LlamaIndex](https://github.com/browserless/browserless-llamaindex), [Agno](https://github.com/browserless/browserless-agno), [Mastra](https://github.com/browserless/mastra-cookbook).
- [All repositories](https://github.com/browserless)

[YouTube](https://www.youtube.com/@browserless) · [Blog](https://www.browserless.io/blog?utm_source=github&utm_medium=referral&utm_campaign=bolt-diy-browserless-mcp-starter&utm_content=footer) · [Changelog](https://www.browserless.io/changelog?utm_source=github&utm_medium=referral&utm_campaign=bolt-diy-browserless-mcp-starter&utm_content=footer) · [Status](https://status.browserless.io/) · [X](https://x.com/browserless) · [LinkedIn](https://www.linkedin.com/company/browserless)

## License

MIT
