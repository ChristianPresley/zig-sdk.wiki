# Versioning

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.2.0 -->

zig-sdk uses semantic versioning with a major version of zero. Each release supports exactly one MCP specification revision<sup>[1](#ref-1)</sup>.

**Applies to:** zig-sdk 0.y.z.

## Rules

- A minor release (`0.y.0`) can change the public API, move to a new MCP specification revision, or move to a new Zig release.
- A patch release (`0.y.z`) contains fixes only.
- Each release supports exactly one MCP specification revision. There is no overlap window.
- Each release pins one Zig version in `build.zig.zon` as `minimum_zig_version`.
- Release tags have the form `vX.Y.Z` and are GPG-signed.

## Steps: move to a new MCP revision

1. Vendor the new schema in `test/fixtures/mcp_schema_<rev>/` and the specification pages in `test/fixtures/mcp_spec_<rev>/`.
2. Put an `UPSTREAM.zon` file in each fixture directory. It records the upstream repository, the commit and the path.
3. Update `src/mcp/protocol/version.zig`.
4. Update the fixture paths in `tools/schema_census.zig`, `tools/extract_requirements.zig` and `src/mcp/golden_test.zig`.
5. Update the protocol types until `zig build test census` passes.
6. Run `zig build extract-requirements` to write `docs/spec/requirements.zon` again.
7. Map each requirement in `docs/spec/requirement_tests.zon`. Then run `zig build spec-matrix`.
8. Update the conformance harness pin in `conformance/README.md`.
9. Record the removed behavior in `CHANGELOG.md` under "Removed".
10. Make a minor release.

## Consumers

Pin a tag with `zig fetch --save-exact`. The `--save` form rewrites the reference to a commit hash, which is also fine.

## References

1. <a name="ref-1"></a> [MCP-VERSIONING](Bibliography#mcp-versioning): The current protocol version and the negotiation of revisions.
