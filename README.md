<p align="center">
  <img src="assets/logo.png" width="96" height="96" alt="OMC Plugins logo">
</p>

<h1 align="center">OMC Community Plugin Registry</h1>

<p align="center">
  <a href="https://github.com/WizisCool/oh-my-cpa">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WizisCool/oh-my-cpa/main/apps/web/src/shared/assets/brand/omc-wordmark-dark.svg">
      <img src="https://raw.githubusercontent.com/WizisCool/oh-my-cpa/main/apps/web/src/shared/assets/brand/omc-wordmark-light.svg" alt="Oh-My-CPA" height="22">
    </picture>
  </a>
</p>

<p align="center">
  Unified plugin registry source for
  <a href="https://github.com/WizisCool/oh-my-cpa">Oh-My-CPA</a> and
  <a href="https://github.com/router-for-me/CLIProxyAPI">CLIProxyAPI</a>
</p>

<p align="center">
  <a href="https://github.com/omc-community/omc-plugins/actions/workflows/validate.yml"><img src="https://github.com/omc-community/omc-plugins/actions/workflows/validate.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/CLIProxyAPI-v8+-4f46e5" alt="CLIProxyAPI v8+">
  <img src="https://img.shields.io/badge/Oh--My--CPA-plugin--registry-0284c7" alt="Oh-My-CPA plugin-registry">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license">
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

This repository publishes two dedicated plugin registry lists (plus an aggregated index) for the
[Oh-My-CPA](https://github.com/WizisCool/oh-my-cpa) (OMC) and
[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (CPA) ecosystem:
- **`official.json`**: Plugins developed, maintained, and verified by the core Oh-My-CPA team.
- **`community.json`**: Community-contributed plugins, extensions, and integrations.

---

## Registry Sources

Choose the registry source that best fits your environment:

### 1. Officially Maintained Source (`official.json`)

Contains vetted first-party provider integrations and core extensions:
```
https://raw.githubusercontent.com/omc-community/omc-plugins/main/official.json
```

| Plugin ID | Name | Description | Author | Repository |
| --- | --- | --- | --- | --- |
| `omc-workbuddy-oauth` | **OMC WorkBuddy OAuth** | Native WorkBuddy & WorkBuddy AI provider adapted for Oh-My-CPA and compatible with CLIProxyAPI, with dual-build OAuth, OpenAI-compatible execution, and quota normalization. | Nolan Teh | [omc-community/omc-workbuddy-oauth](https://github.com/omc-community/omc-workbuddy-oauth) |
| `omc-zcode-oauth` | **OMC ZCode OAuth** | Native ZCode provider adapted for Oh-My-CPA and compatible with CLIProxyAPI, with dual-portal Z.ai / BigModel OAuth, model discovery, and quota normalization. | Nolan Teh | [omc-community/omc-zcode-oauth](https://github.com/omc-community/omc-zcode-oauth) |
| `omc-qoder-oauth` | **OMC Qoder OAuth** | Native Qoder & Qoder CN provider adapted for Oh-My-CPA and compatible with CLIProxyAPI, with dual-portal OAuth, OpenAI-compatible execution, and quota normalization. | Nolan Teh | [omc-community/omc-qoder-oauth](https://github.com/omc-community/omc-qoder-oauth) |
| `omc-trae-oauth` | **OMC Trae OAuth** | Native Trae & Trae CN provider adapted for Oh-My-CPA and compatible with CLIProxyAPI, with browser OAuth, model discovery, OpenAI-compatible execution with tool calls, and quota normalization. | Nolan Teh | [omc-community/omc-trae-oauth](https://github.com/omc-community/omc-trae-oauth) |
| `omc-opencode-zen-free` | **OMC OpenCode Zen Free** | OpenCode Zen's free models adapted for Oh-My-CPA and compatible with CLIProxyAPI, with keyless public-credential sign-in, live free-model discovery, and tool-call preservation. | Nolan Teh | [omc-community/omc-opencode-zen-free](https://github.com/omc-community/omc-opencode-zen-free) |
| `omc-doubaowork-oauth` | **OMC Doubao Work OAuth** | Native Doubao Work provider adapted for Oh-My-CPA and compatible with CLIProxyAPI, with QR code OAuth sign-in, live model discovery, OpenAI-compatible execution with tool calls, and quota normalization. | Nolan Teh | [omc-community/omc-doubaowork-oauth](https://github.com/omc-community/omc-doubaowork-oauth) |

### 2. Community Contributed Source (`community.json`)

Contains third-party extensions and community integrations:
```
https://raw.githubusercontent.com/omc-community/omc-plugins/main/community.json
```

| Plugin ID | Name | Description | Author | Repository |
| --- | --- | --- | --- | --- |
| `omcpa-codex-candy-eval` | **降智测试** | Model performance evaluation plugin (candy reasoning, model fingerprints, and pelican rendering). | Yorick-Ryu / haowang02 | [Yorick-Ryu/cpa-plugin-codex-candy-eval](https://github.com/Yorick-Ryu/cpa-plugin-codex-candy-eval) |
| `omc-factory-oauth` | **OMC Factory OAuth** | Factory API key and WorkOS OAuth sign-in, OpenAI-compatible chat, Standard/Core pool scheduling and normalized quota for Oh-My-CPA and CLIProxyAPI. | ye4241 | [ye4241/omc-factory-oauth](https://github.com/ye4241/omc-factory-oauth) |
| `omc-qwenwork-oauth` | **OMC QwenWork OAuth** | Native QwenWork provider adapted for Oh-My-CPA and compatible with CLIProxyAPI, with PKCE OAuth device login, credential import, OpenAI-compatible execution, and normalized quota display. | ye4241 | [ye4241/omc-qwenwork-oauth](https://github.com/ye4241/omc-qwenwork-oauth) |

### 3. Aggregated Source (`registry.json`)

Combines both official and community plugins into a single subscription:
```
https://raw.githubusercontent.com/omc-community/omc-plugins/main/registry.json
```

---

## Configuration & Usage

### Oh-My-CPA (OMC)

Oh-My-CPA connects to the aggregated source by default. You can manage or add individual sources (`official.json` or `community.json`) under **Settings → Plugins → Plugin Store**.

### CLIProxyAPI (CPA)

Add desired source URLs to `plugins.store-sources` in your `config.yaml`:

```yaml
plugins:
  enabled: true
  store-sources:
    - https://raw.githubusercontent.com/omc-community/omc-plugins/main/official.json
    - https://raw.githubusercontent.com/omc-community/omc-plugins/main/community.json
```

---

## Contributing a Plugin

We welcome extensions, OAuth providers, and tools for the Oh-My-CPA ecosystem! To add a plugin to this registry:

1. **Fork** this repository.
2. Edit **`community.json`** (or `official.json` for core team extensions) and add your entry under the `plugins` array.
   > **Note**: `registry.json` is automatically generated by CI from `official.json` and `community.json` (officially maintained plugins are guaranteed to always be ordered strictly above community plugins). You do not need to manually edit `registry.json`.
3. Validate your entry against CPA's registry requirements:
   - `id`: Unique identifier matching `^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$`.
   - `name`: Clean human-readable display name.
   - `description`: Single clear sentence summarizing capability.
   - `author`: Maintainer name or organization.
   - `repository`: Full GitHub HTTPS address `https://github.com/{owner}/{repo}` (no `.git` suffix, no shorthand).
   - `version`: Display fallback version matching `^[0-9][0-9A-Za-z.+-]*$` (no leading `v`).
   - `install`: `{"type": "github-release"}`.
   - `locales`: Optional localized descriptions (`zh-CN`, `zh-Hant`, `ms`, etc.).
   - `logo`: Direct HTTPS URL to artwork or SVG/PNG asset.
4. Run validation tests (or locally generate with `go run ./scripts/generate.go`):
   ```bash
   go test -v ./...
   ```
5. Submit a **Pull Request**.

---

## License

[MIT](LICENSE)
