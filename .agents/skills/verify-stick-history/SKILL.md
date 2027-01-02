---
name: verify-stick-history
description: Runs the real stick-history binary against a synthetic stick and says what to check in its output. Use before opening a PR that touches main.go, pdb/, internal/ or scripts/, and to see what the command prints.
---
# Verify stick-history

Run `go test ./...` first. It covers the parser and the command's options and errors, but it calls the command as a function and replaces the search for a mounted stick. It never starts the binary, so run that too.

## Run it

Always pass `--volume`, because without it the command reads any stick that is mounted. Never use a real `export.pdb`. Run this from the repo root. Git ignores `dist/`, and the program has to be inside the repo to import `internal/pdbtest`.
```sh
mkdir -p dist/USB/PIONEER/rekordbox
cat > dist/USB/main.go <<'GO'
package main
import ("os"; p "github.com/tanem/stick-history/internal/pdbtest")
func table(typ uint32, rows ...[]byte) p.Table { return p.Table{Type: typ, Pages: []p.Page{{Rows: rows}}} }
func main() {
	os.Stdout.Write(p.Build(4096, []p.Table{
		table(0, p.TrackRow(10, 1, p.ShortString("Title A")), p.TrackRow(11, 9, p.UTF16String("Tïtle\nB"))),
		table(2, p.ArtistRow(0x60, 1, p.ShortString("Artist One"))),
		table(11, p.HistoryPlaylistRow(1, p.ShortString("HISTORY 001")), p.HistoryPlaylistRow(2, p.ShortString("HISTORY 002"))),
		table(12, p.HistoryEntryRow(10, 1, 1), p.HistoryEntryRow(11, 1, 2))}))
}
GO
go run ./dist/USB > dist/USB/PIONEER/rekordbox/export.pdb
go build -o dist/USB/stick-history .
dist/USB/stick-history --volume dist/USB
dist/USB/stick-history --volume dist/USB --list
dist/USB/stick-history --volume dist/USB --history 2; echo "exit $?"
```
Expect two numbered lines, the second with an empty artist and `�` for the newline. Then `HISTORY 001` with 2 tracks and a note that 1 of 2 Histories is empty, then `HISTORY 002 is empty` and `exit 1`. Change the rows to show the case you are working on, and compare the output with `docs/cli.md`. Run `rm -r dist/USB` before any other check, because `gofmt -l .` lists the program while it is there.

## Evidence for the PR
- **`main.go`**: the `go test ./...` result, and the command and its real output before and after the change. No test covers the real mount paths, so if you change those, say that a person has to check with a stick.
- **`pdb/`**: the same, and a run of the fuzz command in `CONTRIBUTING.md` with `-fuzztime=30s` added so that it stops. Check that `execs` rises on every line except the last, which repeats the count. A run that stalls still passes.
- **A bug fix**: also a test that fails without the fix, and the failure it gave.
- **`scripts/`**: the result of `scripts/build.sh 0.0.0-test` and `scripts/formula.sh 0.0.0-test dist`, and what `--version` prints from the archive for your machine, if there is one. The `build` job in CI checks the rest.
- **Tests, `internal/` or docs only**: the `go test ./...` result, which includes the link check. If you change `internal/pdbtest`, also run the block above, which uses it.
