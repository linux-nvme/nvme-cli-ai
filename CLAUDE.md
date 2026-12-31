# nvme-cli-ai — Claude Context

## About this repository

nvme-cli-ai is a companion repository providing optional AI-assisted development
resources for nvme-cli and the broader linux-nvme ecosystem. It is:

- **optional** — not required to contribute to nvme-cli
- **tool-neutral** — contributors are not assumed to use any specific AI tool
- **non-invasive** — no changes to the main nvme-cli repository are required

## Workspace layout

Clone both repositories side-by-side under the same parent directory:

```
workspace/
├── nvme-cli/       ← main project (source, build, tests, git history)
└── nvme-cli-ai/    ← this repo (AI context, rules, prompts)
```

When working on nvme-cli from within this repository, navigate to `../nvme-cli/`
for all source edits, builds, and git operations.

## nvme-cli-ai structure

```
CLAUDE.md               This file — loaded automatically by Claude Code
.gitignore              Prevents personal Claude state from being committed
.claude/
  settings.json         Shared permission allowlist
  skills/nvme-spec/     The /nvme-spec skill
  rules/                Project-specific rules loaded by Claude Code
    accessor-workflow.md
    api-naming.md
    checkpatch-known-false-positives.md
    coding-style.md
    commit-messages.md
    failover-testing.md
    fuzzing.md
    git-workflow.md
    license-headers.md
    windows-cross-build.md
docs/                   How-to pages for AI-assisted work
scripts/                Helper scripts, see README.md
```

### What to commit vs. what to keep local

| Commit to nvme-cli-ai | Keep local / never commit |
|-----------------------|--------------------------|
| `CLAUDE.md` | `CLAUDE.local.md` |
| `.claude/settings.json` | `.claude/settings.local.json` |
| `.claude/skills/` | `~/.claude/` (global Claude state) |
| `.claude/rules/` | |

---

# nvme-cli — Project Reference Guide

> All file paths, build commands, and git operations in this section refer to
> the **nvme-cli** repository at `../nvme-cli/` relative to this repo.

## Project overview

nvme-cli is the command-line utility for NVM-Express (NVMe) devices: local
PCIe drives and NVMe over Fabrics targets. It runs on Linux; FreeBSD and
Windows builds cover a part of it. The libnvme library is part of this
repository (not a submodule, the source is in `libnvme/`). The CLI and the
plugins are GPL-2.0-or-later, libnvme and `shared/` are LGPL-2.1-or-later.

The version is in `meson.build`, the changes of each release are in
`NEWS.md`.

**The ABI is stable** since the 3.0 release. Never change or remove
an existing exported symbol. For a new exported symbol, ask the user whether
it goes into the existing `_3` section or a new section for the next
release. See `.claude/rules/accessor-workflow.md`, "After a stable release".

The reference documents in the tree take precedence over this file. One
exception: `CONTRIBUTING.md` always puts new exported symbols into a new
`.ld` section, ask the user instead, as above.

| Document | Content |
|----------|---------|
| `CONTRIBUTING.md` | Adding commands, plugins and tests; completions; accessors; commits |
| `Documentation/guide/building.md` | Build options, dependencies, plugin modules |
| `Documentation/guide/testing.md` | Test names and groups, sanitizers, fuzzing, nightly tests |
| `Documentation/guide/spec-coverage.md` | What of the specifications was checked against libnvme |
| `libnvme/design/*.md` | Configuration files, registry, exclusions, TID, pre-OS hand-over |
| `MAINTAINERS` | Who looks after which part of the tree |

---

## Repository layout

```
src/                    The core of the nvme program
  main.c, nvme.c        main(), the built-in command groups
  plugin.c/h            Commands, plugins, command dispatch, help
  plugin-loader.c/h     Loads plugin modules
  argconfig.c/h         Option parser, OPT_* macros
  args.c/h              struct nvme_args, print flags, parse_args()
  global-options.c      The options every command accepts
  global-ctx.c/h        parse_and_open(), sysfs paths
  nvme-print*.c/h       Output helpers all commands share
  cleanup.h             __cleanup_* macros for libnvme objects
  privsep.c/h           CLI side of privilege separation
plugins/                All commands, one directory per plugin
  cmds-*/               Plugins of nvme itself (cmds-io, cmds-id, cmds-ocp, ...)
  <vendor>/             Vendor plugins (micron, wdc, solidigm, ...)
shared/                 Static helper library, prefix shr_ (see its README.md)
libnvme/                The libnvme library, its Python bindings and tests
discoverd/              nvme-discoverd, the NVMe-oF discovery daemon
keysd/                  nvme-keysd, provisions TLS and authentication keys
daemon-util/            Code the daemons share
nvmf-autoconnect/       Legacy udev/systemd autoconnect
tests/
  cli/                  Mock tests: the nvme binary against a mocked device
  unit/                 Unit tests of src/ (C and Python)
  fuzz/                 Fuzz targets and their corpus
  e2e/                  Tests against real hardware
Documentation/          Man pages (AsciiDoc) and the guide (guide/*.md)
completions/            Generated shell completions
scripts/                build.sh, release.sh, fuzz/, mcp/, dashboard/, ...
ccan/                   Embedded utility library
.github/workflows/      CI
```

---

## Build system (Meson)

Run all build commands from `../nvme-cli/`:

```bash
meson setup .build              # Configure
meson compile -C .build         # Build
meson test -C .build            # Run the tests
meson install -C .build         # Install

# Common option overrides
meson setup .build -Dplugins=intel,wdc,ocp          # Subset of plugins
meson setup .build -Dplugin-modules=disabled        # Link the plugins in
meson setup .build-asan -Db_sanitize=address,undefined

# The CI build (build directory .build-ci)
./scripts/build.sh               # default settings
./scripts/build.sh -c clang      # Use clang
./scripts/build.sh -b release    # Release build type
./scripts/build.sh -x            # Run the tests under valgrind
./scripts/build.sh -h            # All options and configs
```

**Key meson_options.txt options:**

| Option | Default | Notes |
|--------|---------|-------|
| `nvme`, `libnvme` | enabled | Build the program, the library |
| `fabrics` | auto | NVMe-oF support; disable it for PCIe-only builds |
| `mi` | auto | NVMe-MI support |
| `json-c` | auto | JSON output; most vendor plugins need it |
| `openssl` | auto | TLS and authentication |
| `keyutils` | auto | Kernel keyring |
| `libarchive`, `libkmod` | auto | Opened at run time when needed |
| `plugins` | all | Comma-separated list, `[]` for none |
| `plugin-modules` | auto | Each plugin is a module loaded when it is used |
| `nvme-discoverd`, `nvme-keysd` | auto, disabled | The daemons |
| `privsep`, `sandbox` | disabled | Privilege separation, decoder sandbox |
| `docs` | false | false / man / html / rst / all |
| `tests` | true | Build the tests |
| `ioctl-tests` | false | libnvme ioctl tests; enable it for libnvme API changes |
| `check-accessors` | false | Check the generated accessors instead of updating them |

The generated header `nvme-config.h` carries feature flags (`CONFIG_JSONC`,
`CONFIG_OPENSSL`, etc.) and directory paths.

---

## Command and plugin architecture

Every command is in a plugin. `CONTRIBUTING.md`, "Adding commands and
plugins", is the reference; this is the short version.

- A command is a `struct command` (`src/plugin.h`): `.name`, `.help`, `.fn`,
  and optionally `.alias`, `.deprecated`, `.device` (whether it takes a
  device operand), `.output_formats` and `.needs_root`.
- The commands of a file are in a NULL-terminated `commands[]` array.
- `NVME_PLUGIN_INIT()` defines the function which registers them:
  `plugin_add_group(&plugin, NULL, commands)` and
  `register_extension(&plugin)` for `nvme <plugin> <command>`, or
  `plugin_add_group(&builtin, "<group title>", commands)` for a top-level
  command, `nvme <command>`.
- There are no `ENTRY()`/`COMMAND_LIST` macros and no `nvme-builtin.h` any
  more. Don't copy them from old code.
- Plugins are separate modules which nvme loads at run time, or linked in,
  depending on `plugin-modules`.

Command callback signature:

```c
int cmd_func(int argc, char **argv, struct command *acmd, struct plugin *plugin);
```

### Adding a command

1. Pick the plugin of the area, e.g. `plugins/cmds-io`, `plugins/cmds-id`.
2. Write the callback: an `OPT_ARGS(opts)` array, `parse_and_open()`, an
   `nvme_init_*()` constructor of libnvme to fill a
   `struct libnvme_passthru_cmd`, `libnvme_exec_admin_passthru()` or
   `libnvme_exec_io_passthru()`, then the print function.
3. Add its `struct command` to `commands[]`. For a top-level command, also
   add the name to `plugin_commands` in the `meson.build` of the plugin.
4. Add the man page, see "Documentation" below.
5. Add a mock test, and an entry in the device fuzz target if the command
   only reads and prints.
6. Regenerate the command lists and the completions and commit them:

```bash
meson compile -C .build update-cmd-lists
meson compile -C .build update-completions
```

### Adding a plugin

Create `plugins/<name>/<name>-nvme.c` and `plugins/<name>/meson.build`, which
appends to `plugin_sources`, and add the name to the choices of the `plugins`
option in `meson_options.txt`. `plugin_needs` names plugins whose functions
it calls, `plugin_extra_deps` the libraries only it links.

---

## Argument parsing (src/argconfig.h)

```c
OPT_ARGS(opts) = {
	OPT_UINT("namespace-id", 'n', &cfg.namespace_id, namespace_id,
		 nvme_nsid_values),
	OPT_FLAG("all", 'a', &cfg.all, all),
	OPT_STRING("input-file", 'i', "FILE", &cfg.input_file, input),
	OPT_END()
};

err = parse_and_open(&ctx, &hdl, argc, argv, desc, opts);
if (err)
	return err;
flags = nvme_args.output_flags;
```

- The global options (`--verbose`, `--quiet`, `--output-format`,
  `--timeout`, `--dry-run`, `--no-retries`, ...) are registered once in
  `src/global-options.c`. Every command accepts them. A command must not
  use their names.
- `parse_args()` (and so `parse_and_open()`) checks `--output-format` against
  the `.output_formats` of the command and sets `nvme_args.output_flags`.
- `OPT_INCLUDE()` includes a shared option array, e.g. the fabrics options
  of `nvmf_options()` in `plugins/cmds-fabrics/fabrics.c`.

---

## Output / print flags

`enum nvme_print_flags` is in `src/args.h`: `NORMAL` (0), `VERBOSE`, `JSON`,
`VS` (hex dump of vendor specific data), `BINARY`, `TABULAR`.

The print functions are in the plugin of the command, with a table of
functions per output format: `<name>-print.c/h` selects the table,
`<name>-print-stdout.c`, `<name>-print-json.c` and `<name>-print-binary.c`
implement it (e.g. `plugins/cmds-id/id-print*.c`). `src/nvme-print*.c` only
has the helpers they share. The JSON files are built only with json-c.

Use `shr_table_*` (`shared/table-util.h`) for aligned tables.

The JSON output is an interface: don't change keys, types or structure.

---

## Code style

- **Indentation**: tabs (kernel style, 8-space display)
- **Line length**: 80 characters max (enforced by `.checkpatch.conf`)
- **Brace style**: Linux kernel — same line for `if`/`for`/`while`, next line for functions
- **Naming**:
  - NVMe spec data layout types: `nvme_*`, `nvmf_*`
  - libnvme public API: `libnvme_*`, `libnvmf_*` (fabrics), see
    `.claude/rules/api-naming.md`
  - `shared/` functions, types and macros: `shr_*`, `SHR_*`
  - CLI command functions: lowercase snake_case
  - Macros: `UPPER_CASE`
- **Error handling**: return negative `errno` on error; print with
  `nvme_show_err()` / `nvme_show_error()`, text from `libnvme_strerror()`
- **No `.clang-format`** — kernel style by convention + checkpatch CI enforcement
- **Cleanup macros**: `__cleanup_free`, `__cleanup_fd` in
  `shared/cleanup-util.h`; the ones for libnvme objects in `src/cleanup.h`

More in `.claude/rules/coding-style.md`.

---

## libnvme (integrated library)

```
libnvme/src/nvme/
  nvme-types*.h         NVMe spec-mirrored C types, one header per
                        specification (base: -common, -id, -feat, -log)
  nvme-cmds-*.h         nvme_init_*() constructors which fill a
                        struct libnvme_passthru_cmd
  types.h               Only the __u8 ... __le64 typedefs
  ioctl.h               Submit commands (libnvme_exec_admin_passthru(), ...)
  lib.h, tree.h         Global context, device tree
  fabrics.h, tid.h      NVMe-oF API, transport IDs
  config*.c, registry.c, exclusion.c
                        Configuration files, ownership registry, exclusions
  mi*.h/c               NVMe-MI
  private*.h            Internal structs (input of the accessor generator)
  attr_accessors_specs.py  Input of the sysfs attribute accessor generator
  generated/            Generated accessors, do not edit by hand
  *-linux.c, *-freebsd.c, *-win.c, no-*.c
                        Code per OS, stubs for features not built
libnvme/src/*.ld        ABI version scripts, maintained by hand
libnvme/libnvme3/       Python bindings (SWIG)
libnvme/tests/          Unit tests; ioctl/ needs -Dioctl-tests=true
libnvme/tools/generator/  The accessor generators
```

**Important**: the files in `generated/` are committed. See
`.claude/rules/accessor-workflow.md`. The `check-accessors` job of the CI
workflow `checks.yml` validates they are up to date.

The library file is `libnvme3.so`, e.g. `.build/libnvme/src/libnvme3.so`.

**NVMe-oF footprint constraint**: the `fabrics` option can be disabled for
embedded/PCIe-only targets. Fabrics code stays in `plugins/cmds-fabrics`, the
daemons and the `*fabrics*` files of libnvme.

---

## Testing

Run from `../nvme-cli/`:

```bash
meson test -C .build                          # everything without hardware
meson test -C .build --suite unit --suite mock
meson test -C .build 'micron - *'             # the tests of a component
```

A test is named `<component> - <test>` and is in one suite: `unit`, `mock`,
`fuzz`, `check`, or `e2e` (real device, `-De2e-tests=true`). The suites are
no plugin names: select a plugin with a name pattern.

CI images for reproducible builds:
`ghcr.io/linux-nvme/containers/nvme-cli-{debian,fedora,tumbleweed}:latest`,
cross builds: `ghcr.io/linux-nvme/containers/nvme-cli-ubuntu-cross-{target}:latest`.

Windows CI builds with `--werror`. To compile-check for Windows from Linux with
llvm-mingw, see `.claude/rules/windows-cross-build.md`.

---

## Documentation

- Man pages are AsciiDoc: `Documentation/nvme-<cmd>.txt`, for plugin
  commands `Documentation/nvme-<plugin>-<cmd>.txt`. Add a new page to the
  lists in `Documentation/meson.build`.
- The generated `*.1` and `*.html` files are in the tree, but are not
  committed with a change: the maintainer regenerates them.
- `cmds-main.txt` and `cmd-plugins.txt` are generated with
  `update-cmd-lists`.
- The guide is Markdown in `Documentation/guide/`, published with the man
  pages on <https://nvme-cli.readthedocs.io>. It replaced the GitHub wiki,
  which is disabled.
- User-visible changes go into `NEWS.md`, relative to the last release.

---

## CI

The GitHub Actions workflows are in `../nvme-cli/.github/workflows/`. The
file names follow the sidebar names: `build-*`, `checks`/`checkpatch`,
`nightly-*`, `release-*`. Key ones:
- **build.yml** — matrix: Debian/Fedora/Tumbleweed × gcc/clang ×
  debug/release with valgrind; cross, musl, static and muon builds
- **build-privsep.yml** — privilege separation and the sandbox, on Linux and
  FreeBSD
- **build-docs.yml** — builds the documentation
- **build-freebsd.yml** — FreeBSD build and tests in a VM, also for PRs
- **build-windows.yml** — MSYS2 builds and unit tests, x86_64 and ARM64
- **checks.yml** — generated accessors and completions are current, the
  code uses the shared helpers (coccicheck), the guide builds without
  warnings, and the libnvme ABI is compatible with the last release
- **checkpatch.yml** — Linux kernel style (runs on every PR)
- **ci-deps.yml** — builds dependencies the nightly tests install
- **nightly-tests.yml** — blktests and nvme tests on a VM runner;
  uploads the coverage reports to Codecov
- **nightly-analyzers.yml** — clang static analyzer and Coverity
- **nightly-binary.yml** — publishes the static binary of master
- **status-page.yml** — publishes the nightly results to GitHub Pages
- **release.yml** — builds the release assets
- **release-python.yml** — PyPI/TestPyPI uploads; the trusted publishers
  on both sites name this file, so a rename needs new publishers first

Every job has a `timeout-minutes`, and a new push to a PR cancels the
PR's older runs; pushes to master are never cancelled.

The nightly workflows run at about 21:00 UTC, off the full hour: GitHub
started the runs at 01:00 UTC 5 to 7 hours late.

`scripts/gh-workflow-runs` (this repo) lists the workflows with their
last run and deletes all runs of a workflow. A workflow stays in the
Actions sidebar while it has runs, also after its file is deleted.

Pre-built static binary: `https://github.com/linux-nvme/nvme-cli/releases/download/nightly/nvme-cli-latest-x86_64`
