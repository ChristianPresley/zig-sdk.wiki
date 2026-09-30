# Conformance

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.0.1 -->

The official conformance suite is the npm package `@modelcontextprotocol/conformance`<sup>[1](#ref-1)</sup>. The CI job `conformance` runs the pinned version `0.2.0-alpha.11` on every push and pull request. The fixtures are in `conformance/` in the repository.

**Applies to:** MCP 2026-07-28, zig-sdk 0.0.1 (unreleased).

## Results

| Suite | Scenarios | Result |
| --- | --- | --- |
| Server, `--requirements 2026-07-28` | 37 scored | All pass. The baseline is empty. |
| Client, `--requirements 2026-07-28` | 32 scored (7 protocol, 25 authorization) | All pass. The baseline is empty. |
| Not scored: Tasks extension | 10 | All functional checks pass. The check `wire-schema-valid` fails in each scenario, see below. |
| Not scored: authorization extensions | 6 | Fail. Client credentials, DPoP and workload identity are out of scope. |

The check `wire-schema-valid` validates each `tools/call` result against the `CallToolResult` schema of the core specification. That schema requires `content`. A `CreateTaskResult` of the Tasks extension has no `content`, so the check fails for every scenario that creates a task. The suite does not score these scenarios. See [Tasks Extension](Tasks-Extension).

## Interoperability of the gRPC binding

The official suite has no gRPC scenarios. The CI job `grpc-interop` starts the fixture server with `--grpc-port` and calls it from two foreign clients. A Node script on the built-in `http2` module (`.github/interop/h2_peer.mjs`) checks discovery, `tools/list`, the error trailers and a listen stream. Then `curl` with HTTP/2 prior knowledge sends one raw call.

## Steps: run the suite

1. Build the fixtures: `zig build conformance-server conformance-client`.
2. Start the server: `./zig-out/bin/mcp-conformance-server --port 3000`.
3. Run the server suite:

```bash
npx --yes @modelcontextprotocol/conformance@0.2.0-alpha.11 server --url http://127.0.0.1:3000/mcp --requirements 2026-07-28 --expected-failures conformance/expected-failures-server.yml
```

4. Run the client suite. On Windows, give the command as an absolute path:

```bash
npx --yes @modelcontextprotocol/conformance@0.2.0-alpha.11 client --command ./zig-out/bin/mcp-conformance-client --requirements 2026-07-28 --expected-failures conformance/expected-failures-client.yml
```

## Tier statement

The suite defines conformance tiers. Tier 1 as the suite defines it today requires revision 2025-11-25 as well. This SDK obeys revision 2026-07-28 only, so it does not claim Tier 1. It publishes the score of the `--requirements 2026-07-28` run instead.

## Baselines

`conformance/expected-failures-server.yml` and `conformance/expected-failures-client.yml` list known failures. Both lists are empty. A listed failure that passes makes the CI job fail, so the lists cannot become stale.

## References

1. <a name="ref-1"></a> [MCP-CONFORMANCE](Bibliography#mcp-conformance): The MCP conformance test suite.
