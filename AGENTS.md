# AGENTS.md — gruff

## Commands

- Test all: `go test ./...`
- Race tests: `make test-race` (`go test -race ./...`)
- Single test: `go test -run TestRender_Heading/h1 ./...`
- Vet: `make vet` (`go vet ./...`)
- Lint / format check: `make lint` / `make fmt-check` (`make fmt` to fix)
- Security: `make vulncheck`, `make osvscanner`, `make nilaway` (or `make install-tools` first)
- Full local CI: `make ci` (fmt-check + vet + race + lint + security)
- Build CLI: `make build` (outputs to `dist/gruff`) or `go build -o bin/gruff .`
- Release (multi-platform): `make release`
- Benchmark: `go test -bench=. -benchmem ./benchmark/`
- **NEVER commit** unless explicitly asked. Do NOT stage or commit any changes without user instruction.

## Architecture

- `gruff/` — library package (`gruff.go`, `gruff_renderer.go`, `gruff_ansi.go`) — public API (`Render`, `RenderBytes`, `WithDark`, `WithLight`, `WithWordWrap`)
- `main.go` — CLI entry point via `cmd.Execute()` (cobra)
- `cmd/root.go` — root cobra command (positional arg `<file>` or subcommands)
- `cmd/render.go` — `gruff render <file>` subcommand, shared `renderFile` logic

- `Makefile` — `build` / `release` / `clean` / `ci` / security targets (`dist/` output)
- `.github/workflows/ci.yml` — lint (`golangci-lint`), test matrix (`1.26.x`, `stable`), security (`govulncheck`, `osv-scanner`, `nilaway`)
- `.github/workflows/release.yml` — tag `v*` triggers `make release` + uploads archives
- Benchmark input: `testdata/benchmark.md`

## Important

- Do NOT use `\x1b[0m` (full reset) in inline styles — use specific undo codes (`\x1b[22m` noBold, `\x1b[39m` default fg, `\x1b[49m` default bg) to preserve outer style state during nesting
- `writeTableCell` (called by `renderTableRow`) closes cell content with `\x1b[22m\x1b[23m\x1b[24m\x1b[39m` — four no-ops targeting bold/italic/underline/fg independently, no bg impact. DO NOT replace with `\x1b[0m`.
- `wrapCellLines` deliberately does NOT close styles at line boundaries — `writeTableCell` handles per-cell closure
- goldmark `Emphasis{Level: 2}` = bold; `Emphasis{Level: 1}` = italic; `***both***` nests Level 1 wrapping Level 2. `ast.Strong` does NOT exist
- `name` and `Theme` struct fields in `ansi.go` must be kept in sync
- `displayWidth` uses `go-runewidth` (not hand-rolled ranges); handles U+FE0F by forcing preceding char to width 2
- `wrapText` fills each line to `width` with bg color (no `\x1b[K`); hard `\n` preserved
- `defaultWordWrap` = 80 in `gruff.go`; tables inherit this for column width capping
- `Document.Padding` = 1 in both dark/light themes; `wrapText` respects padding
- `*ast.TextBlock` case exists in `renderNode` (tight list items); writes `\n` after children
- `isBlockLevel` helper used by Document to insert `\n` between block siblings
- `ansi.go` constants include `ansiDefaultBg` (`\x1b[49m`); used at end of `Render` output
- `strings.TrimSpace` applied to raw output before `wrapText`
- Put temporary/verification files in `tmp/` (gitignored)

## Dependencies

- **Core library runtime:** `goldmark` (parser), `go-runewidth` (Unicode width)
- **CLI only:** `golang.org/x/term` (terminal size detection)
- **Examples only:** glamour, bubbletea, bubbles, lipgloss, etc. — not part of library builds
