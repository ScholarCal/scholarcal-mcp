# ScholarCal Claude plugin review

Reviewed against the [pre-submission checklist](https://claude.com/docs/plugins/pre-submission-checklist) on 2026-12-30. Submit only `plugins/scholarcal` when ready. No submission or portal scan has run.

## Local checks

| Checklist rows | Result |
| --- | --- |
| Folder, single plugin, paths, regular files | Pass. One self-contained plugin with the conventional manifest. No symlinks, submodules or LFS pointers. |
| Desktop metadata, portable names, path case | Pass. No desktop files or reserved names. |
| Git attributes and size | LF normalization only. No filters or export rules. Repository below both archive limits and entry cap. Portal handling of text normalization is unverified. |
| Name syntax, reserved words, identity, scripts, fork | Pass locally. ScholarCal uses its own name, Latin letters and author. No fork or display alias. Directory name availability needs portal verification. |
| Component fields, description, author, version | Pass. Default discovery and both CLI validations succeed. |
| README and license | Pass. Over 40 prose words and MIT file. |
| File sizes, count, types, image references, MCP bundles | Pass. Nine files under 256 KiB each. Markdown embeds the app PNG. No bundles. |
| Launcher pins, registry settings, local commands, paths and scripts | Inapplicable. No local processes or dependency installs. |
| Secrets, sensitive input and environment | Source passes. Only a required sensitive option feeds the header. **Runtime failure** below. |
| MCP JSON, transport and URL | Pass. One HTTPS HTTP server. |
| npm, Python, lockfile, install and reviewer-hold rows | All inapplicable. No packages, interpreters, hooks, executable skill lines or pre-approved tools. |
| Hook JSON and duplicate hook paths | Inapplicable. No hooks. |
| Front matter, descriptions and component names | Pass. Three commands and one model-only skill. |
| Scan preparation | Readable source and data flow disclosed. Portal security scan pending. |
| Output comparison and surfaces | Incomplete. Local Claude Code mock only. No model baseline, signed-in app or Cowork tests. |

## Release blockers

Claude Code 2.1.302 on Windows returned the resolved bearer header in the stream-json
`mcp_status` control response under `config.headers.Authorization` for both outcomes.
Sensitive input alone cannot guarantee output secrecy. Do not capture that response
in logs. Hold real-key use until redaction and credential storage are verified.
A mock 401 without a challenge produced only `failed`. The commands and README
give recovery steps, but the native status does not explain the rejection.

A clean local clone of the branch was installed in a fresh Claude config with
only the MCP URL redirected to loopback. Synthetic values were passed through
`plugin configure --values-stdin`. The mock checked the bearer header and served
initialize and tools/list. Claude reported connected and listed list_events.
A different value received 401 and no tools. No model request or calendar write
was needed. Repeat both checks before release.

## Skill maintenance

Run `node scripts/claude-skill.mjs --check ../scholarcal` against the app checkout.
Review upstream changes before running with `--write`. The full source digest
detects changes even outside the selected calendar sections. CI checks app main
on pull requests, main pushes and weekly. The initial source is ScholarCal/scholarcal
commit `c71798dabe45c79ac737270795c1fd1ba60b6f0c`.
