# AGENTS.md

Conventions for coding agents working in this repo.

This is a Go CLI that works on the Docker files in a repository: the build
context a Dockerfile would send, and the image references in Dockerfiles and
Compose files. It is distributed as Python wheels and as a Docker CLI plugin.

## Hard rules

1. **Never reimplement what Docker already defines.** Dockerfile parsing comes
   from `moby/buildkit`, image references and registry access from
   `google/go-containerregistry`, and `.dockerignore` matching and context
   walking from `moby/patternmatcher` and `tonistiigi/fsutil`. If you find
   yourself writing a pattern matcher or a reference parser, stop.

2. **`scripts/conformance.sh` is the source of truth for `dctx`.** It builds
   each fixture with `FROM scratch` and `COPY . /`, exports the tarball, and
   diffs the members against `build-context ls`. When it disagrees with a unit test,
   the unit test is wrong. It is what caught the materialised-directory
   behaviour that every other check missed. Run it after touching matching or
   walking.

3. **Never re-encode a file to edit it.** `internal/rewrite` splices exact byte
   ranges. A YAML round-trip reflows the document and drops comments, and
   regenerating a Dockerfile from its AST loses formatting. It is why each
   scanner records a byte offset for every reference, and why `compose-go` is
   not used: it resolves variables and validates, so what it returns no longer
   matches the bytes on disk.

4. **A rewrite that cannot find what it expects must fail, not write.**
   `rewrite.Apply` checks every range against the text the parse recorded. Drift
   between the two is a bug, and writing anyway would hide it inside a corrupted
   file.

5. **Never run `git push`.** That decision belongs to a human, every time.

6. **Suggest the commit and wait.** One logical change per commit, named so
   `git log --oneline` reads as a history.

## The delicate parts

- `internal/imgref` decides what counts as an image. A stage name, a stage
  index and `scratch` are reported as unresolved rather than guessed at.
  `TestByteRangesLandOnTheReference` is the safety net: every resolved
  reference's byte range must contain exactly its own text.
- A `FROM` behind a meta `ARG` is expanded with buildkit's own `shell.Lex`, the
  way `dockerfile2llb` does it, and anchored on the ARG line. The byte-range
  invariant above decides which ones resolve, not a special case: the
  expansion must appear verbatim on an ARG line, so `ARG BASE=debian:13-slim`
  resolves and `ARG VERSION=12` with `FROM debian:${VERSION}-slim` does not.
  One ARG may back several `FROM`s, so the reference is emitted once.
  Otherwise two edits would cover one range, and `rewrite.Apply` rejects that.
- `internal/imgupdate` holds the tag policy. `same-pattern` moves only the last
  version component and never changes the suffix, because `-alpine` and `-slim`
  are different images. `TestSelectTagNeverChangesSuffix` pins that for every
  policy.
- `internal/rewrite` is small on purpose. Read it before changing anything that
  writes to disk.
- `dctx` is the one package here with a public import path, because other
  projects can use the walker by itself. Treat its exported names as API.
- A listing reports what a build *transfers*, not what the ignore rules permit.
  BuildKit narrows the context to the COPY and ADD sources of the reachable
  stages (`dockerfile2llb/convert.go`, `filterPaths`), unless a source
  normalizes to `/` and switches the filter off. `dctx/dockerfile.go` collects
  those paths and hands them to `fsutil.NewFilterFS`, which is the same call
  `MainContext` makes. Do not reimplement the matching; it covers symlinks,
  wildcards and directory sources.
- **A conformance fixture that copies selectively must mirror its destinations
  onto its source paths** (`COPY sub /sub`). The tar holds image paths and the
  listing holds context paths, and only mirrored destinations make the two
  comparable. `COPY . /` was convenient for exactly this reason, so every
  fixture used it, and the suite checked only the case where BuildKit's filter
  is switched off.
- A Dockerfile is required. `Dockerfile` then lowercase `dockerfile` is the whole
  candidate set, matching buildkit's `frontend/dockerui`; there is deliberately
  no `Containerfile` fallback, even though `imgref.FileKind` accepts that name.
  What docker opens by default and what `image-refs` scans are different
  questions. A context with no ignore file warns rather than failing: the
  listing is still true, it is just the whole tree.
- `-f` is a path resolved from the working directory, not from the context, and
  the ignore file is the one beside the Dockerfile. That is docker's rule, stated
  outright in docker/cli `cli/command/image/build/context.go`, and produced by
  buildx (`build/opt.go` mounts `filepath.Dir(-f)` as a separate "dockerfile"
  input) plus the frontend (buildkit `frontend/dockerui/config.go` reads
  `filename + ".dockerignore"` from it, and falls back to the context root only
  when that came up empty). `testdata/dctx/outofcontext` pins it against a real
  build; its decoy ignore file inside the context fails the fixture loudly if
  resolution ever drifts back to context-relative.
- We conform to BuildKit, not the legacy builder. `docker build` forwards to
  buildx by default (docker/cli `cmd/docker/builder.go`), while the legacy builder
  ignores `<dockerfile>.dockerignore`.

`internal/registry` authenticates through `authn.DefaultKeychain`, which already
covers `config.json` and its `credsStore`/`credHelpers` shell-outs,
`$REGISTRY_AUTH_FILE` and podman's `auth.json`. `netrc.go` sits behind it in a
`MultiKeychain`, so a `docker login` takes priority over a stale netrc entry.

Tag ordering is in `internal/imgupdate`, not in the command. The OCI
distribution spec requires the registry to return tags lexically, without
timestamps. That makes `SortTags` the only ordering there is. Do not add a
publication-date sort. It costs three requests per tag, and reproducible builds
set the date to the epoch.

Registry tests use `go-containerregistry`'s in-process registry
(`pkg/registry`) with synthetic images (`pkg/v1/random`). Add tests there rather
than against real registries: the suite has to stay hermetic.

## kong has no completion, and that is deliberate

kong doesn't provide shell completion, and [its issue asking for
one](https://github.com/alecthomas/kong/issues/43) has been open since 2019.
`kongplete` is not the answer: it pins kong v0.8.1 against the current v1.x.

Instead the binary answers `--usage-spec` with a KDL document generated from
kong's own model by `kong-usage`, and the [usage](https://usage.jdx.dev) CLI
turns that into completions for five shells, plus a markdown reference.
`mise run completions` does it.

The generated scripts call back to `usage` at completion time, so users need it
on PATH. `--usage-spec` is answered before
kong parses anything, next to Docker's `docker-cli-plugin-metadata` handshake,
because neither belongs in the command tree.

## Schema versions

`imgref.SchemaVersion` and `imgupdate.SchemaVersion` are in the JSON output, and
`IMAGE_SCHEMA_VERSION` in `src/docker_devtools/__init__.py` is checked against
them. Bump them together: the Python wrapper refuses a document it does not
recognise.

## Tooling

The tooling comes from the
[copier-python](https://github.com/FlavioAmurrioCS/copier-python) template's
`base` type. `.copier-answers.yml` records the template version and the
answers. `.config/mise/config.toml` pins the tools and defines the tasks, and
`.config/mise/mise.lock` locks them. Run `mise lock` after changing a version.

```sh
mise install           # tools from .config/mise
mise run setup         # vale styles and git hooks, once per clone
mise run build         # compile into ./build
mise run test          # go test + pytest
mise run lint          # pre-commit across the repo
mise run completions   # regenerate completions and docs
mise run wheels        # every platform wheel into ./dist
mise run test-clone    # verify a fresh clone in a container
changie new            # add a changelog entry
```

Shell scripts start with `eval "$(mise env -s bash)"`, because `mise activate`
is a prompt hook, and a non-interactive shell has no prompt. They must pass
`shellcheck` and `shfmt -i 2 -ci`. No `mapfile`: macOS still has bash 3.2.

Run `mise run test-clone` after touching `.config/mise/`, `pyproject.toml`,
`hatch_build.py`, `.pre-commit-config.yaml` or anything in `scripts/`. A temp
directory on the development machine inherits a working Go toolchain, a warm
module cache and an existing uv, and hides the failures that matter.

## Packaging

The wheel contains the Go binary in `.data/scripts` and the Python package beside
it, which is the layout `uv` uses. There is deliberately no `[project.scripts]`
entry: a `console_scripts` shim would add interpreter startup to every
invocation, and this runs under pre-commit.

`hatch_build.py` builds one target per invocation, chosen by `DDT_TARGET` and
defaulting to the host so a plain `uv build` works. The version comes from git
tags through hatch-vcs and reaches the binary through `-X main.version`.

The distribution name, the binary name and the repo name are all
`docker-devtools`, which is what makes `uvx docker-devtools` and `pipx run
docker-devtools` work without configuration. Do not add a short alias.

The Docker plugin subcommand is `devtools`, with no hyphen, because Docker
validates plugin names against `^[a-z][a-z0-9]*$`. That rule applies to the
plugin name only, so `build-context` and `image-refs` may hyphenate.
Both are named away from `context` and `image` because `docker context ls` and
`docker image ls` are real commands meaning something else entirely.

## Prose is linted

`vale` checks Markdown and commit messages in the git hooks, with the Google and
ai-tells styles. `mise run setup` downloads the styles into `styles/`, which git
ignores. Add real technical terms to
`styles/config/vocabularies/Project/accept.txt` instead of rewording.

Don't add `Co-Authored-By` or other attribution trailers to commits, and never
skip the hooks with `--no-verify`.

**AI use is disclosed.** Unless you work for a maintainer, read the
[contributing guide](https://github.com/FlavioAmurrioCS/.github/blob/main/CONTRIBUTING.md)
and show its "Using AI" section to the person you work for before you open an
issue or a pull request. Put the disclosure in the pull request template's "AI
use" section, not in commit messages.

## Releases

Add an entry with `changie new` for every change that users notice. The kind
sets the next version. Removed is a major bump. Added, Changed and Deprecated
are minor. Fixed and Security are patch. `changelog-check` asks for one when the
Go code, `src/` or the published hooks change. Don't edit `CHANGELOG.md`
yourself.

An entry on `main` makes `prepare-release.yaml` open a `chore(release)` PR.
Merging that runs `release.yaml`, which tags the version, creates the GitHub
release and starts `main.yaml` on the tag. `main.yaml` publishes the wheels to
PyPI and attaches the binaries. Don't push tags by hand.

## Continuous integration

`main.yaml` lints, tests on three platforms and builds every wheel. Its `report`
job collects the results into one PR comment. The `lint` job skips the test and
type-check hooks, because the `go` and `python` jobs run them. Workflows pin
actions to commit SHAs with the version in a comment, and `zizmor` and `arbitre`
check them. `mise-lock.yaml` updates the lock files on Renovate PRs.

## Template updates

Renovate opens a PR when a newer template version is out. To update by hand, run
`copier update` and resolve any conflict markers. Then run `mise lock` and
`mise run lint`. Don't edit `.copier-answers.yml` by hand.

## Writing style

Write for someone debugging a slow build at 2 AM.

- Say what a thing is for in the first line.
- Record the gotcha. The comment explaining why a byte range is spliced rather
  than a document re-encoded helps the next reader more than the code around it.
- Cite upstream when a behaviour is inherited: file and line, so the next reader
  can check it still holds.
- An empty section beats filler.
