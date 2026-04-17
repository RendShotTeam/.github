<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://rendshot.ai/logo.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://rendshot.ai/logo.svg">
  <img alt="RendShot" src="https://rendshot.ai/logo.svg" height="48">
</picture>

### HTML to Image. Pixel-perfect. Sub-second.

The rendering API for developers and AI agents. One POST request, one image.

Convert HTML/CSS to PNG, JPEG, or WebP in under 2 seconds. Full Tailwind CSS support, custom viewports up to 3840px, URL screenshots, and a template system with typed variables. Built-in SSRF protection, tab pooling, and atomic usage tracking.

---

**Three surfaces. One rendering engine.**

```
  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │   REST API   │    │  MCP Server  │    │     CLI      │
  │              │    │              │    │              │
  │  POST /v1/   │    │ Claude, etc. │    │  npx rendshot│
  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Rendering Core │
                    │   (Playwright)  │
                    └─────────────────┘
```

### Quick start

```bash
# Install the SDK
npm install @rendshot/sdk

# Or use the CLI directly
npx @rendshot/cli screenshot https://example.com
```

```typescript
import { RendshotClient } from '@rendshot/sdk'

const client = new RendshotClient({ apiKey: 'rs_live_...' })

// HTML to image
const image = await client.generateImage({
  html: '<div style="padding:40px;font-size:24px">Hello World</div>',
  width: 800,
})

// URL screenshot
const screenshot = await client.screenshot({
  url: 'https://example.com',
  format: 'webp',
})
```

```python
from rendshot import RendshotClient

client = RendshotClient(api_key="rs_live_...")
result = client.generate_image(html="<h1>Hello</h1>", width=800)
```

### Packages

| Package | Description | Install |
|---|---|---|
| [`@rendshot/sdk`](https://github.com/RendshotTeam/rendshot-js) | JavaScript/TypeScript SDK | `npm i @rendshot/sdk` |
| [`rendshot`](https://github.com/RendshotTeam/rendshot-python) | Python SDK | `pip install rendshot` |
| [`@rendshot/cli`](https://github.com/RendshotTeam/rendshot-cli) | CLI tool | `npx @rendshot/cli` |
| [`@rendshot/mcp`](https://github.com/RendshotTeam/rendshot-mcp) | MCP server for AI agents | `npx @rendshot/mcp` |

### Use cases

- **Social media automation** - One template, batch generation for Xiaohongshu, Twitter, LinkedIn
- **E-commerce product cards** - Render thousands of SKUs from a single template
- **Reports & dashboards** - Data to image, sent to Slack, email, or WeChat
- **Email & notifications** - Complex HTML rendered as images for email clients
- **CMS & blog covers** - Auto-generate OG images and social sharing cards
- **AI agent workflows** - MCP tool calling, generate images from any LLM

### Links

| | |
|---|---|
| Website | [rendshot.ai](https://rendshot.ai) |
| Documentation | [docs.rendshot.ai](https://docs.rendshot.ai) |
| API Reference | [docs.rendshot.ai/docs/api-reference](https://docs.rendshot.ai/docs/api-reference) |
| npm | [@rendshot/sdk](https://www.npmjs.com/package/@rendshot/sdk) |
| PyPI | [rendshot](https://pypi.org/project/rendshot/) |

---

<sub>Est. 2026 &mdash; Built for developers, by developers.</sub>
