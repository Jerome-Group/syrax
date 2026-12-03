# Runtime verification

The Node adapter runs TypeScript directly and generates the contract before
the supervised gateway starts. Run `npm run check:format`,
`npm run check:lint`, `npm run check:types` and `npm test`.
Tests observe the Telegram API, provider wire and generated config. Set
`SYRAX_RUNTIME_ROOT` to the pinned, isolated installation for gateway-backed
tests. Hosted checks exercise stubs and the configuration contract.
Use the [setup](setup.md) and [system overview](system-overview.md) for the
actual runtime and [configuration](configuration.md) for its data boundary.

Workspace instructions arrive when a chat starts. Start a fresh session
with `/new` after each instruction candidate before exercising the same
operation. An existing session carries its earlier tool calls and can copy
the prior failure. Read the generated instruction in
`src/adapter/instruction.ts` and compare actual outcomes and traces.
The [shortlist trace](https://github.com/Jerome-Group/syrax/issues/204)
records the original verification failure.

The Python search unit owns the allowlist, scopes, index and ranked shortlist.
The runtime obtains a selected file through the handover, never by guessing
a path. Extraction is ephemeral and restricted to the active scope. A
retrieval report measures observed behavior without retuning the index.
Provider routing keeps lane and rung budgets, exhaustion, configuration
writes and reload observation distinct. Keep chat IDs, candidate files,
query contents and traces out of public evidence.

CI runs Ruff and Pytest with the stand-in embedder from
`search/requirements-dev.txt`. It omits the pinned 698 MB export and the
`tokenizers` and `onnxruntime` production path. For either dependency,
compare both installed stacks on the mini with:

```sh
"$SEARCH_ROOT/bin/python" -m syrax_search fingerprint "$DEPLOYMENT"
```

Compare window count, token boundaries and vector checksum. If the result
changes, the Owner decides whether to rebuild the index. Run the pinned
embedder tests with `SYRAX_SEARCH_INDEX` set in that environment.
Use `@dependabot rebase` to refresh Dependabot's own branch.
