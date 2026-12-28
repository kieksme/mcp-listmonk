# Changelog

All notable changes to this project are documented in this file.

## [2.0.1](https://github.com/kieksme/mcp-listmonk/compare/listmonk-mcp-v2.0.0...listmonk-mcp-v2.0.1) (2026-12-28)


### Miscellaneous Chores

* **deps:** bump axios ([#35](https://github.com/kieksme/mcp-listmonk/issues/35)) ([7c40971](https://github.com/kieksme/mcp-listmonk/commit/7c4097194f436efc74bfba103e23566290ca9dc5))

## [2.0.0](https://github.com/kieksme/mcp-listmonk/compare/listmonk-mcp-v1.3.0...listmonk-mcp-v2.0.0) (2026-11-30)


### ⚠ BREAKING CHANGES

* default transport is now stdio (was http). Use MCP_TRANSPORT=http or --http for Streamable HTTP. HTTP mode requires MCP_AUTH_TOKEN by default (MCP_SERVER_AUTH_TOKEN remains a deprecated alias). Health endpoint is GET /health (/healthz kept as alias).

### Features

* **config:** add cross-client MCP configurations ([c5089bc](https://github.com/kieksme/mcp-listmonk/commit/c5089bce8f0cbe4d30ada5cad518f0409d632627))
* **config:** add cross-client MCP configurations ([5e18abc](https://github.com/kieksme/mcp-listmonk/commit/5e18abcdd6fcfa586bc75f3919263790c5cd07d2))
* migrate to @kieksme/mcp-http-kit and MCP SDK v2 ([#30](https://github.com/kieksme/mcp-listmonk/issues/30)) ([c470251](https://github.com/kieksme/mcp-listmonk/commit/c470251b885709c7a860f9c244f65c380f545af3))
* opt-in OpenTelemetry tracing via mcp-http-kit 0.4.1 ([83e4b8e](https://github.com/kieksme/mcp-listmonk/commit/83e4b8eb0991f1d817ffcc1efbe0116ee0b3b820))


### Documentation

* add AgentAvow badge to README ([4dc75a4](https://github.com/kieksme/mcp-listmonk/commit/4dc75a40da4da3435e06542e258d03334e35b3dc))
* add AgentAvow badge to README ([de29dd7](https://github.com/kieksme/mcp-listmonk/commit/de29dd79049b92e893a3784c1ed6dbcc28d0fa1d))
* add MCPSafe badge to README ([65fc360](https://github.com/kieksme/mcp-listmonk/commit/65fc360520226510f00d3bc71c65bdf92b9f174d))
* add one-click Cursor install button ([cf04aca](https://github.com/kieksme/mcp-listmonk/commit/cf04aca0ff8850e6efbe983b61ea9adac445367b))
* add one-click Cursor install button ([07fb6bc](https://github.com/kieksme/mcp-listmonk/commit/07fb6bccb97e8075106afe5095503c21d2e1b115))
* add VS Code and LM Studio one-click install buttons ([10d432d](https://github.com/kieksme/mcp-listmonk/commit/10d432d933834fe073630e413d28c2fcf4817abe))
* add VS Code and LM Studio one-click install buttons ([19fda7c](https://github.com/kieksme/mcp-listmonk/commit/19fda7c416cae52477c200caf7a8feea00922cdb))
* clarify pnpm dlx has no -y flag for the stdio setup ([2f44ee5](https://github.com/kieksme/mcp-listmonk/commit/2f44ee5622a6459613616de9e261fca1fc1be9bb))
* clarify pnpm dlx has no -y flag for the stdio setup ([8061539](https://github.com/kieksme/mcp-listmonk/commit/806153935baf55c945c5f7f88e676007c0ed96d1))
* collapse per-client configs and tool catalog into &lt;details&gt; ([7ad3824](https://github.com/kieksme/mcp-listmonk/commit/7ad38243e31e81e8ef8f11e33b76cc071fa5a483))
* collapse per-client configs and tool catalog into &lt;details&gt; ([3d4bd66](https://github.com/kieksme/mcp-listmonk/commit/3d4bd66a00e6865b2213a48f14cea171e66daa00))
* replace SkillAudit badge with MCP Trust Score badge ([d20f1c8](https://github.com/kieksme/mcp-listmonk/commit/d20f1c85fd5e7deb539f20e150849b0b29ed34db))
* replace SkillAudit badge with MCP Trust Score badge ([4a6e26a](https://github.com/kieksme/mcp-listmonk/commit/4a6e26a6e699389360dd06befca31b8a120f2aef))


### Miscellaneous Chores

* **deps:** bump @kieksme/mcp-http-kit to 0.3.0 ([#32](https://github.com/kieksme/mcp-listmonk/issues/32)) ([d34ec8d](https://github.com/kieksme/mcp-listmonk/commit/d34ec8df3178290fae77d7fc9fb6bc156dfcb81d))
* **deps:** bump the npm_and_yarn group across 1 directory with 2 updates ([#34](https://github.com/kieksme/mcp-listmonk/issues/34)) ([3660d67](https://github.com/kieksme/mcp-listmonk/commit/3660d673f1649c76f06fe7819b3a0180a81f4fb6))

## [1.3.0](https://github.com/kieksme/mcp-listmonk/compare/listmonk-mcp-v1.2.0...listmonk-mcp-v1.3.0) (2026-08-27)


### Features

* add stdio transport for local MCP clients ([87c747a](https://github.com/kieksme/mcp-listmonk/commit/87c747a0ae6e52b6287bbaf5d999a26dfd520e63))
* add stdio transport for local MCP clients ([072eca6](https://github.com/kieksme/mcp-listmonk/commit/072eca6194d29d0c3a2f578fa471fff9b45f4214))


### Documentation

* clarify client `enabled` flag vs. per-client tool selection ([6172d6e](https://github.com/kieksme/mcp-listmonk/commit/6172d6ebaec41bb7843c1d7e56dba43166164462))
* clarify client `enabled` flag vs. per-client tool selection ([a96c119](https://github.com/kieksme/mcp-listmonk/commit/a96c1191c89bb34e43028884315a1f7b9875bf4c))
* document connecting a local MCP client to a source build ([e277120](https://github.com/kieksme/mcp-listmonk/commit/e2771205e1812bf8b969854cf1f163618ac899d8))
* document running a local Listmonk instance for development ([9b54d0e](https://github.com/kieksme/mcp-listmonk/commit/9b54d0ed1c351d43cff0645798809e059b9830cf))
* document running a local Listmonk instance for development ([0bd67de](https://github.com/kieksme/mcp-listmonk/commit/0bd67de46c4928d90878e0cc06dc7eafb5bbbd1f))
* restructure README for MCP users, move dev docs to CONTRIBUTING.md ([#14](https://github.com/kieksme/mcp-listmonk/issues/14)) ([2b6cf3a](https://github.com/kieksme/mcp-listmonk/commit/2b6cf3ad4e48a54bd52ab4e31c0073ab4e90714e))

## [1.2.0](https://github.com/kieksme/mcp-listmonk/compare/listmonk-mcp-v1.1.1...listmonk-mcp-v1.2.0) (2026-08-27)


### Features

* **ci:** also publish npm package to GitHub Packages ([ac097b3](https://github.com/kieksme/mcp-listmonk/commit/ac097b39b58e000ac8f35646c2b7493bcf2a305f))
* **ci:** also publish npm package to GitHub Packages ([684756b](https://github.com/kieksme/mcp-listmonk/commit/684756b549c82c30ff11daeed562190fc02985d0))

## [1.1.1](https://github.com/kieksme/mcp-listmonk/compare/listmonk-mcp-v1.1.0...listmonk-mcp-v1.1.1) (2026-08-27)


### Bug Fixes

* **ci:** fail docker-publish loudly on an unresolved version ([ce8baeb](https://github.com/kieksme/mcp-listmonk/commit/ce8baebe522835e3f3c3646712fd66294da3e944))
* **ci:** fail docker-publish loudly on an unresolved version ([7531e8f](https://github.com/kieksme/mcp-listmonk/commit/7531e8fc90c981796e98fb1cbfeec6ca79fa24b6))

## [1.1.0](https://github.com/kieksme/mcp-listmonk/compare/listmonk-mcp-v1.0.0...listmonk-mcp-v1.1.0) (2026-08-27)


### Features

* **ci:** add release-please with all conventional-commit categories ([8f16c05](https://github.com/kieksme/mcp-listmonk/commit/8f16c057492f68de82bf0b38443a96524f83215b))
* **ci:** add release-please with all conventional-commit categories ([298f0f4](https://github.com/kieksme/mcp-listmonk/commit/298f0f4ccd5c1419ae311c4515d0656076aba76b))


### Documentation

* add kieks.me README banner ([#6](https://github.com/kieksme/mcp-listmonk/issues/6)) ([2bd483b](https://github.com/kieksme/mcp-listmonk/commit/2bd483bbcac65fde004d33d57f7558516a3bce46))
* add SkillAudit badge ([#8](https://github.com/kieksme/mcp-listmonk/issues/8)) ([f138f19](https://github.com/kieksme/mcp-listmonk/commit/f138f1953a69d520f33c3318c72f2cabecb29813))

## [1.0.0] - 2026-08-27

Initial release.

- Streamable HTTP MCP server exposing all 72 Listmonk REST API endpoints across 14 categories (subscribers, campaigns, templates, lists, media, import, bounces, settings, maintenance, public, transactional, logs, admin, miscellaneous).
- Selective tool loading via `LISTMONK_ENABLED_TOOLS` (env var) with a per-request `X-Listmonk-Enabled-Tools` override.
- Optional bearer-token gate in front of `/mcp` via `MCP_SERVER_AUTH_TOKEN`.
- Docker image and npm package (`@kieksme/listmonk-mcp`, runnable via `npx`).
