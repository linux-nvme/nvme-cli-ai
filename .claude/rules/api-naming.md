# libnvme API naming conventions

> File paths in this document refer to the **nvme-cli** repository at
> `../nvme-cli/` relative to this repo.

## Spec-mirroring definitions — `nvme_` / `nvmf_`

Types, structs, and enums that directly mirror the NVMe specification use the
short prefixes `nvme_` (base spec) and `nvmf_` (NVMe-oF spec). These live in
the `nvme-types-*.h` and `nvme-cmds-*.h` headers in `libnvme/src/nvme/` and are
**data-layout definitions**, not library API. The inline constructors
`nvme_init_<command>()` in `nvme-cmds-*.h`, which fill a
`struct libnvme_passthru_cmd`, use the short prefixes too.

## Public library API — `libnvme_` / `libnvmf_`

Every public symbol exported from `libnvme3.so` must use one of these prefixes:

| Prefix | Scope | Examples |
|--------|-------|---------| 
| `libnvme_` | Common NVMe (PCIe **and** NVMe-oF) | `libnvme_open()`, `libnvme_first_host()`, `libnvme_ctrl_identify()` |
| `libnvmf_` | NVMe-oF only (fabrics transport, discovery, connect) | `libnvmf_connect_ctrl()`, `libnvmf_get_discovery_log()` |

**Rule**: choose `libnvmf_` only when the function is meaningless outside an
NVMe-oF context. When in doubt, prefer `libnvme_`.

The split is enforced by the linker version scripts:
- `libnvme/src/libnvme.ld` — exports `libnvme_*` symbols
- `libnvme/src/libnvmf.ld` — exports `libnvmf_*` symbols
- `libnvme-mi.ld`, `libnvme-sed.ld`, `libnvme-privsep.ld` — the symbols of
  these optional parts
- `accessors.ld`, `accessors-fabrics.ld`, `attr-accessors.ld` — the
  generated accessors

New public symbols are added to the appropriate `.ld` file. Ask the user
whether they go into the existing version section or a new one (see
`accessor-workflow.md`, "After a stable release").

## Internal / private functions

Functions that are not exported (used only within libnvme) need no special
prefix constraint, but by convention use `libnvme_` or `libnvmf_` with a
leading underscore or by keeping them `static`.

## Shared helpers — `shr_`

Everything public in `shared/` (functions, types and macros) is prefixed
`shr_` or `SHR_`. It must not depend on NVMe types, libnvme or the CLI. See
`shared/README.md`.
