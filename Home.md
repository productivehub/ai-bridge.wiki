# Router

`@productivehub/router` is an in-process TypeScript library for calling AI providers through a shared, provider-neutral contract. It is a [productiveHub](https://github.com/productivehub) project created and maintained by [Segev Shmueli](https://github.com/segevsh) (`@segevsh`), licensed under [MIT](https://github.com/productivehub/router/blob/main/LICENSE).

Providers translate between their API and the router baseline. Dialects translate between the baseline and a caller's desired format. A provider is registered once, independently of the response dialects you use.

Completions return `RouterResponse`, with canonical output, token usage, native response data, and request timing. Call `response.toDialect(name)` to project that result into another registered dialect without making a second provider request.

## Start here

| Page | Covers |
| --- | --- |
| [Getting Started](https://github.com/productivehub/router/wiki/Getting-Started) | Local setup and a first completion |
| [Configuration](https://github.com/productivehub/router/wiki/Configuration) | Credentials, environment settings, and named accounts |
| [Providers](https://github.com/productivehub/router/wiki/Providers) | Built-in adapters and custom provider integration |
| [Dialects](https://github.com/productivehub/router/wiki/Dialects) | Canonical input, native input, and response conversion |
| [Model Discovery](https://github.com/productivehub/router/wiki/Model-Discovery) | Querying consistent provider model catalogs |
| [Costs](https://github.com/productivehub/router/wiki/Costs) | Optional prices, currencies, and minor units |
| [API Reference](https://github.com/productivehub/router/wiki/API-Reference) | Public methods, types, timing, and errors |
| [Maintaining the Wiki](https://github.com/productivehub/router/wiki/Maintaining-the-Wiki) | Editing and publishing these pages |

The current implementation supports non-streaming chat. Supported features depend on the selected provider; unsupported conversions fail explicitly. Streaming, embeddings, automatic retries and fallbacks, response caching, and charge calculation are not implemented.

The authoritative contracts live in [src/types.ts](https://github.com/productivehub/router/blob/main/src/types.ts) and [src/baseline.ts](https://github.com/productivehub/router/blob/main/src/baseline.ts). See the [architecture notes](https://github.com/productivehub/router/blob/main/docs/ARCHITECTURE.md) for design decisions.
