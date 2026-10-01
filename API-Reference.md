# API Reference

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.2.0 -->

The API reference of the SDK is on the documentation site: <https://christianpresley.github.io/zig-sdk/>. The Zig compiler makes the reference from the doc comments of the source code<sup>[1](#ref-1)</sup>. The workflow `docs.yml` deploys the site from the last commit on `main`.

**Applies to:** zig-sdk 0.2.0.

## Modules

| Module | Reference | Contents |
| --- | --- | --- |
| `mcp` | <https://christianpresley.github.io/zig-sdk/api/mcp/> | The protocol types, the server, the client, the extensions, the stdio, HTTP, Unix socket and WebSocket transports, authorization and TLS. |
| `mcp_grpc` | <https://christianpresley.github.io/zig-sdk/api/mcp_grpc/> | The gRPC transport. See [Transport gRPC](Transport-gRPC). |

The first page of the site also links to the wiki, the [Conformance](Conformance) page, the [conformance matrix](https://github.com/ChristianPresley/zig-sdk/blob/main/docs/generated/conformance-matrix.md), the repository, the releases and the changelog.

## How the site is made

The workflow `.github/workflows/docs.yml` runs on each push to `main`. You can also start it manually. It runs `zig build site` and deploys `zig-out/site` to GitHub Pages<sup>[2](#ref-2)</sup>. The workflow uses only actions that GitHub owns: `actions/configure-pages`<sup>[3](#ref-3)</sup>, `actions/upload-pages-artifact`<sup>[4](#ref-4)</sup> and `actions/deploy-pages`<sup>[5](#ref-5)</sup>. The site is available when the repository has GitHub Pages enabled with the source GitHub Actions.

`zig build site` writes these files:

| Path | Contents |
| --- | --- |
| `zig-out/site/index.html` | The first page of the site, from `docs/site/index.html`. |
| `zig-out/site/api/mcp/` | The reference of the module `mcp`. |
| `zig-out/site/api/mcp_grpc/` | The reference of the module `mcp_grpc`. |

The CI job `docs` runs `zig build docs site` on each push to `main` and on each pull request. It keeps the site as the artifact `site`.

`zig build docs` writes only the reference of the module `mcp` to `zig-out/docs`.

## Steps: read the reference offline

1. Run `zig build site`.
2. Serve the directory `zig-out/site` with a local web server. The reference loads a WebAssembly file, so a `file://` URL does not work.
3. Open the address of the server in a browser.

## References

1. <a name="ref-1"></a> [ZIG-0.16-LANGREF](Bibliography#zig-016-langref): The Zig 0.16.0 language reference, section Doc Comments.
2. <a name="ref-2"></a> [GH-PAGES](Bibliography#gh-pages): GitHub Pages and custom workflows.
3. <a name="ref-3"></a> [GH-ACTION-CONFIGURE-PAGES](Bibliography#gh-action-configure-pages): The action `actions/configure-pages`.
4. <a name="ref-4"></a> [GH-ACTION-UPLOAD-PAGES-ARTIFACT](Bibliography#gh-action-upload-pages-artifact): The action `actions/upload-pages-artifact`.
5. <a name="ref-5"></a> [GH-ACTION-DEPLOY-PAGES](Bibliography#gh-action-deploy-pages): The action `actions/deploy-pages`.
