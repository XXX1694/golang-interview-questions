# Modules, Build & Tooling interview questions

go.mod and MVS, build tags, embed, ldflags, linters, static binaries. Middle · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-modules-tooling/)** · [All Go topics](../README.md#all-topics)

### 1. What are `GOROOT` and `GOPATH`, and why does `GOPATH` matter much less since modules?

`GOROOT` is where the Go toolchain itself lives: the compiler, the `go` command and the standard library. `GOPATH` (default `~/go`) used to be the one workspace all your code had to sit in; with modules it only holds the download cache and installed binaries.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/what-are-goroot-and-gopath/)

### 2. What is the difference between a package and a module in Go?

A package is a directory of `.go` files with the same `package` clause: the unit you import and the compiler builds. A module is a tree of packages with a `go.mod` at its root: the unit you version, tag and download.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71018)

### 3. What do `go.mod` and `go.sum` each hold, and which of them decides the dependency versions you build?

`go.mod` decides: it declares the module path, the Go version and a minimum version for each dependency. `go.sum` is not a lock file but a list of checksums that the downloaded code for those versions must match.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/what-do-go-mod-and-go-sum-each-hold/)

### 4. What does `go mod tidy` do, how is `go get` different from editing `go.mod` by hand, and what does `go mod verify` check?

`go mod tidy` makes `go.mod` and `go.sum` match your imports: it adds missing requirements and removes unused ones. `go get` changes a requirement and re-runs version selection, and `go mod verify` checks that the module cache was not modified.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71019)

### 5. What does `// indirect` on a `require` line in `go.mod` mean, and why does a modern `go.mod` list so many of them?

`// indirect` marks a module that none of your own packages import: it is in `go.mod` because a dependency needs it, or because you raised its version on purpose.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71203)

### 6. How do you install a Go command-line tool such as `mockgen` today, and why does `go get` no longer produce a binary?

Use `go install <package>@<version>`. Since Go 1.18 `go get` only manages requirements in `go.mod`; building and installing commands moved to `go install`.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71202)

### 7. What does `go generate` do, why does `go build` never run it, and should the generated files be committed?

`go generate` runs the commands written in `//go:generate` comments, in each file's directory, to write Go source such as mocks, `String` methods or `sqlc` queries. Builds never run it, so the output is committed with the code like any other source.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71025)

### 8. What do `gofmt`, `go vet`, `staticcheck` and `golangci-lint` each catch, and how do you run them in CI?

`gofmt` fixes layout, `go vet` finds code that compiles but is almost certainly wrong, `staticcheck` adds deeper bug and simplification checks, and `golangci-lint` runs those and many more in one pass with one config.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/what-do-gofmt-go-vet-staticcheck-and-golangci-lint-each-catch/)

### 9. How do you document Go code, and what do doc comments and `go doc` look like?

A doc comment is a plain `//` comment directly above an exported declaration, starting with the name it describes. `go doc` and pkg.go.dev render it, so there is no separate documentation format to maintain.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/how-do-you-document-go-code/)

### 10. Given these requirements, which version of `golang.org/x/net` gets built, and why does Go need no lock file to keep it that way?

```plaintext
// your go.mod (without the // indirect lines tidy would add)
require (
	github.com/acme/kit v1.3.0
	github.com/acme/api v0.9.0
)

// kit v1.3.0's go.mod:  require golang.org/x/net v0.28.0
// api v0.9.0's go.mod:  require golang.org/x/net v0.31.0

// newest x/net on the proxy today: v0.45.0
```

`v0.31.0`. Go uses Minimal Version Selection: every `require` line is a minimum, and the build takes the highest minimum anyone states, never a newer release just because it exists. The same `go.mod` files always give the same answer, so no lock file is needed.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71205)

### 11. Why does a v2 module need `/v2` in its module path, and what goes wrong if you tag `v2.0.0` without changing it?

This is semantic import versioning: from v2 on, the major version is part of the module path (`module github.com/acme/lib/v2`) and of every import, because a breaking release is treated as a different module. Tag `v2.0.0` without it and nobody can use that tag.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71206)

### 12. Your library works around a broken dependency with `replace` in its `go.mod`, but services that import the library still get the broken version. Why?

`replace` and `exclude` apply only in the main module, the one being built. When a service builds, your library's `go.mod` contributes its `require` lines and nothing else, so the rewrite rule is ignored.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71207)

### 13. How do you make Go fetch private modules from your company Git, and how do `GOPROXY`, `GOPRIVATE` and vendoring fit together?

Set `GOPRIVATE` to your private path prefixes, for example `git.corp.example/*`. It tells the go command to fetch those paths directly from Git instead of the public proxy, and never to look them up in the public checksum database.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71209)

### 14. What does the `go` line in `go.mod` control, and how do the `toolchain` line and `GOTOOLCHAIN` decide which Go actually builds the code?

The `go` line sets the language version the module's code is compiled with and, since Go 1.21, the minimum Go release allowed to build it. If the installed Go is older, by default it downloads the required toolchain and re-runs itself.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71208)

### 15. How do you pin dev tools like `mockgen` or `stringer` for the whole team: the old `tools.go` file or the Go 1.24 `tool` directive?

Since Go 1.24, use the `tool` directive: `go get -tool pkg@version` records the tool in `go.mod`, and `go tool <name>` runs exactly that version. Before 1.24 the same pinning was done with a `tools.go` file of blank imports behind a build tag.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71022)

### 16. How do you lay out a Go service repository, and what does the `internal` directory enforce?

Keep it flat and grouped by domain: one `cmd/<binary>` directory per executable with a thin `main`, and the rest of the code under `internal/`. The go command forbids importing an `internal` package from outside the tree rooted at its parent directory.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71020)

### 17. Why does Go forbid import cycles, and how do you break a cycle between two of your packages?

Go compiles and initialises packages one at a time in dependency order, and a cycle leaves no valid order, so `import cycle not allowed` is a build error. Break it by making imports point one way, most often with an interface declared by the package that needs it.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71204)

### 18. What are build constraints (`//go:build`, `_linux.go` suffixes), and how do you cross-compile a Go binary for another OS and architecture?

A build constraint decides whether a file is part of the build for the current `GOOS`, `GOARCH`, Go version and `-tags`. Cross-compiling is just naming the target, `GOOS=linux GOARCH=arm64 go build`, with no extra toolchain as long as cgo is off.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/what-are-build-constraints-go-build-linux-go-suffixes/)

### 19. Built with `-ldflags="-X main.version=1.4.0 -X main.commit=abc -X main.buildTime=2026-10-14 -X main.env=prod"` and no `APP_ENV`. What does it print?

```go
package main

import (
	"fmt"
	"os"
)

const commit = "none"

var version = "dev"
var buildTime string
var env = os.Getenv("APP_ENV")

func main() {
	fmt.Printf("%s %s %s %q\n", version, commit, buildTime, env)
}
```

It prints `1.4.0 none 2026-10-14 ""`. `-X` only overwrites package-level `string` variables that are uninitialised or initialised to a constant, and it stays silent whenever it cannot apply.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71021)

### 20. How does `govulncheck` differ from a version-matching dependency scanner, and what does it check?

`govulncheck` reports a vulnerability only when your code can actually reach the vulnerable function, using the call graph and the Go vulnerability database.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71210)

### 21. The same commit builds on every laptop but fails in CI with `no required module provides package`, and the repo has a git-ignored `go.work`. What is going on?

`go.work` changes the module graph on the machine that has it: its `use` lines make the listed directories main modules, so laptops resolve `example.com/acme/lib` from the sibling directory. CI has no `go.work`, reads only `api/go.mod`, and finds no `require` for `lib`.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71213)

### 22. Two CI runs of the same commit produce binaries with different hashes. What makes a Go build reproducible, and how does a binary record how it was built?

A Go build is deterministic given the same source, dependencies, toolchain, flags and environment. In practice the differences come from absolute file paths (fixed with `-trimpath`), a different Go release, cgo pulling in the host's C toolchain, or a flag that differs per build.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71215)

### 23. What is profile-guided optimisation (PGO) in Go, what does it actually optimise, and how do you roll it out for a service?

PGO feeds a CPU profile from production into the compiler, which then optimises the code that is actually hot. Put the profile at `default.pgo` next to the `main` package and, since Go 1.21, `go build` uses it by default; typical gains are a few percent of CPU.

[Full answer →](https://irbisa.com/topic/go-modules-tooling/#q-71023)
