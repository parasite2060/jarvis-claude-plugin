# Changelog

## [0.6.0](https://github.com/parasite2060/jarvis-claude-plugin/compare/jarvis-mcp-server-v0.5.0...jarvis-mcp-server-v0.6.0) (2026-12-15)


### Features

* remove memory_search/memory_add MCP tools (MemU removed) ([4b253b4](https://github.com/parasite2060/jarvis-claude-plugin/commit/4b253b414760800ee4b3fc46c040ac5e18843ea4))


### Bug Fixes

* **deps:** bump vite to 7.3.8 for CVE-2026-140097 ([4f586a4](https://github.com/parasite2060/jarvis-claude-plugin/commit/4f586a4dce8fe8f4a1874c8ed34af401647de195))
* **mcp:** handle TS flat error envelope + Python nested shape (Story 13.16.6) ([c017408](https://github.com/parasite2060/jarvis-claude-plugin/commit/c017408d9dfaeca15a77cf07da1cbc4e9eaf9db5))
* normalize scheme-less serverUrl to https:// (hooks, MCP, worker) ([cbfb6ef](https://github.com/parasite2060/jarvis-claude-plugin/commit/cbfb6ef80b88021f2eddcf5fe9e579d8a757994b))

## [0.5.0](https://github.com/parasite2060/jarvis-claude-plugin/compare/jarvis-mcp-server-v0.4.0...jarvis-mcp-server-v0.5.0) (2026-04-24)


### Features

* **epic-11:** story 11.19 MCP dream tool accepts optional source_date ([2e43cdf](https://github.com/parasite2060/jarvis-claude-plugin/commit/2e43cdf9678d75e3ae2a24c544d8e3f3379ffbba))


### Bug Fixes

* update dependencies for @hono/node-server, hono, and vite to latest versions ([58ae574](https://github.com/parasite2060/jarvis-claude-plugin/commit/58ae574d03d16694622c7d9f45175d99e0df1265))

## [0.4.0](https://github.com/parasite2060/jarvis-claude-plugin/compare/jarvis-mcp-server-v0.3.0...jarvis-mcp-server-v0.4.0) (2026-04-18)


### Features

* **epic-11:** story 11.3 mcp dream tool + plugin command rewrite ([cb7ebaa](https://github.com/parasite2060/jarvis-claude-plugin/commit/cb7ebaa32137ebcb30840bca5c5dd5d632a49591))

## [0.3.0](https://github.com/parasite2060/jarvis-claude-plugin/compare/jarvis-mcp-server-v0.2.0...jarvis-mcp-server-v0.3.0) (2026-04-06)


### Features

* switch MCP server publishing from GitHub Packages to npmjs.com ([c5a954e](https://github.com/parasite2060/jarvis-claude-plugin/commit/c5a954e5c0a67864b4e2a6c691fb0d8bcc6dc6a5))


### Bug Fixes

* MCP server reads credentials from Claude config files as fallback ([fdbfcb7](https://github.com/parasite2060/jarvis-claude-plugin/commit/fdbfcb78b222fad195c377189c815c0ecbb4589e))
* update version to 0.2.1 in package-lock.json ([d9b9b7c](https://github.com/parasite2060/jarvis-claude-plugin/commit/d9b9b7cfcc25dd6d990cfebeafb346c0a87ce0d7))
* use env vars for config instead of reading credential files ([e2ac174](https://github.com/parasite2060/jarvis-claude-plugin/commit/e2ac174d5a52eaac7297aef1c4a825d2262d506f))

## [0.2.0](https://github.com/parasite2060/jarvis-claude-plugin/compare/jarvis-mcp-server-v0.1.0...jarvis-mcp-server-v0.2.0) (2026-04-05)


### Features

* add extraHeaders config for custom HTTP headers (Cloudflare Access, etc.) ([f4411c9](https://github.com/parasite2060/jarvis-claude-plugin/commit/f4411c98b982bffaf9c9ae5284f6c61ce250e305))
* enhance MCP tools with proper server integration and error handling ([6852a4c](https://github.com/parasite2060/jarvis-claude-plugin/commit/6852a4c66472351cabba5282c04fc56afe34fd54))
* publish MCP server to GitHub Packages + add CI/CD pipelines ([6c2d492](https://github.com/parasite2060/jarvis-claude-plugin/commit/6c2d4927d810de8583839cc160c917843e358e86))
* scaffold claude code plugin with hooks and MCP server ([4ed6c89](https://github.com/parasite2060/jarvis-claude-plugin/commit/4ed6c89e1429bc5d8f14d1f9ae5632aa134c91aa))
* update @modelcontextprotocol/sdk dependency to version 1.28.0 ([c07ca04](https://github.com/parasite2060/jarvis-claude-plugin/commit/c07ca049bf82ee19e3b0b9812b94852635a9d2ee))
