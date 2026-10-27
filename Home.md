# AI Bridge

> **Moved.** AI Bridge now lives in [productivehub/ai-gateway](https://github.com/productivehub/ai-gateway) as [`packages/bridge`](https://github.com/productivehub/ai-gateway/tree/main/packages/bridge). These wiki pages are frozen; the current documentation is [packages/bridge/docs/wiki](https://github.com/productivehub/ai-gateway/blob/main/packages/bridge/docs/wiki/Home.md).

`@productivehub/ai-bridge` is an in-process TypeScript library for calling AI providers through a shared, provider-neutral contract. It is a [productiveHub](https://github.com/productivehub) project created and maintained by [Segev Shmueli](https://github.com/segevsh) (`@segevsh`), licensed under [MIT](https://github.com/productivehub/ai-bridge/blob/main/LICENSE).

Providers translate between their API and the bridge baseline. Dialects translate between the baseline and a caller's desired format. A provider is registered once, independently of the response dialects you use.

By default, completions return `BridgeResponse`, with canonical output, token usage, native response data, and request timing. Call `response.toDialect(name)` to project that result into another registered dialect without making a second provider request. `outputDialect: "structured"` returns typed evaluation answers or parsed JSON; `response: "output"` omits native data, and `response: "raw"` returns only the native payload. See [Dialects](https://github.com/productivehub/ai-bridge/wiki/Dialects) and [API Reference](https://github.com/productivehub/ai-bridge/wiki/API-Reference) for the contracts and limits.

## Start here

| Page | Covers |
| --- | --- |
| [Getting Started](https://github.com/productivehub/ai-bridge/wiki/Getting-Started) | Local setup and a first completion |
| [Configuration](https://github.com/productivehub/ai-bridge/wiki/Configuration) | Credentials, environment settings, and named accounts |
| [Providers](https://github.com/productivehub/ai-bridge/wiki/Providers) | Built-in adapters and custom provider integration |
| [Dialects](https://github.com/productivehub/ai-bridge/wiki/Dialects) | Canonical input, native input, and response conversion |
| [Model Discovery](https://github.com/productivehub/ai-bridge/wiki/Model-Discovery) | Querying consistent provider model catalogs |
| [Allowance](https://github.com/productivehub/ai-bridge/wiki/Allowance) | Remaining balances, plan windows, and optional usage reports |
| [Costs](https://github.com/productivehub/ai-bridge/wiki/Costs) | Optional prices, currencies, and minor units |
| [API Reference](https://github.com/productivehub/ai-bridge/wiki/API-Reference) | Public methods, types, timing, and errors |
| [Maintaining the Wiki](https://github.com/productivehub/ai-bridge/wiki/Maintaining-the-Wiki) | Editing and publishing these pages |

The current implementation supports non-streaming chat and typed Jev evaluations. DeepSeek and Ollama Cloud also report remaining allowance. Supported features depend on the selected provider; unsupported conversions fail explicitly. Streaming, embeddings, automatic retries and fallbacks, response caching, and charge calculation are not implemented.

The authoritative contracts live in [src/types.ts](https://github.com/productivehub/ai-bridge/blob/main/src/types.ts) and [src/baseline.ts](https://github.com/productivehub/ai-bridge/blob/main/src/baseline.ts). See the [architecture notes](https://github.com/productivehub/ai-bridge/blob/main/docs/ARCHITECTURE.md) for design decisions.
