# Code Knowledge CLI (`ck`) — binary releases

> This repository only hosts **prebuilt binaries** of `ck`, the Code Knowledge Graph CLI.
> Source code is not published here.

Turn any repository into a queryable code knowledge graph: find callers, trace HTTP flows, measure blast radius, and give AI assistants (via MCP) exactly the code they need with far fewer tokens.

- Website & Portal: https://codeknowledge.io.vn
- Documentation: https://codeknowledge.io.vn/docs
- npm: [`@kairainy/ck`](https://www.npmjs.com/package/@kairainy/ck)

## Install

```bash
npm i -g @kairainy/ck
```

```bash
# Linux / macOS
curl -fsSL https://codeknowledge.io.vn/install.sh | sh
```

```powershell
# Windows
irm https://codeknowledge.io.vn/install.ps1 | iex
```

Or download an archive from [Releases](https://github.com/kairainyomni/code-knowledge/releases) and verify it against `SHA256SUMS` before use.

| OS | x64 | arm64 |
|---|:---:|:---:|
| Windows (msvc) | ✅ | — |
| macOS | ✅ | ✅ |
| Linux (glibc) | ✅ | — |

## Security

Report vulnerabilities privately to **kairainyomni@gmail.com** — see [SECURITY.md](SECURITY.md).

## License

Proprietary — free to install and use; redistribution, modification and reverse engineering are not permitted. See [LICENSE](LICENSE).

© 2026 KAIVNIT. All rights reserved.
