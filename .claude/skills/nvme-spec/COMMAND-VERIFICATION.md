# NVMe Command Implementation Verification Guide

This guide covers verifying NVMe command implementations against the NVMe specification.

## Overview

libnvme has no structure per command. A command is implemented by:

1. **Opcode and field definitions**: the opcode enums
   (`enum nvme_admin_opcode`, `enum nvme_io_opcode`, ...) in
   `libnvme/src/nvme/nvme-types-base.h`, and the `_SHIFT`/`_MASK` constants of
   the command Dwords, `NVME_<COMMAND>_CDW<N>_<FIELD>_*`, mostly in
   the `nvme-cmds-*.h` headers.
2. **A constructor**: the `static inline` function `nvme_init_<command>()` in
   one of the `nvme-cmds-*.h` headers, which fills a
   `struct libnvme_passthru_cmd`.
3. **The data structures** the command transfers, in `nvme-types-*.h`. Verify
   them as described in [WORKFLOWS.md](WORKFLOWS.md).

The caller submits the command with `libnvme_exec_admin_passthru()` or
`libnvme_exec_io_passthru()` (`libnvme/src/nvme/ioctl.h`).

| Header (`../nvme-cli/libnvme/src/nvme/`) | Commands |
|------------------------------------------|----------|
| `nvme-cmds-base.h` | Admin commands of the Base Specification |
| `nvme-cmds-nvm.h` | NVM Command Set |
| `nvme-cmds-zns.h` | Zoned Namespace Command Set |
| `nvme-cmds-fabrics.h` | NVMe over Fabrics |
| `nvme-cmds-mi.h` | NVMe-MI |
| `nvme-cmds.h` | Includes the others, helpers which submit commands |

`../nvme-cli/src/nvme-cmds.h` has helpers of the CLI on top of these, e.g.
`nvme_get_log_simple()`.

## Example

```c
static inline void
nvme_init_identify(struct libnvme_passthru_cmd *cmd,
		__u32 nsid, enum nvme_csi csi, enum nvme_identify_cns cns,
		void *data, __u32 len)
{
	__u32 cdw10 = NVME_SET(cns, IDENTIFY_CDW10_CNS);
	__u32 cdw11 = NVME_SET(csi, IDENTIFY_CDW11_CSI);

	memset(cmd, 0, sizeof(*cmd));

	cmd->opcode	= nvme_admin_identify;
	cmd->nsid	= nsid;
	cmd->cdw10	= cdw10;
	cmd->cdw11	= cdw11;
	cmd->data_len	= len;
	cmd->addr	= (__u64)(uintptr_t)data;
}
```

`NVME_SET(value, name)` uses `NVME_<name>_SHIFT` and `NVME_<name>_MASK`, here
`NVME_IDENTIFY_CDW10_CNS_SHIFT` and `NVME_IDENTIFY_CDW10_CNS_MASK`.

---

## Command Verification Workflow

### 1. Locate the spec definition

Find the command in the opcode table of the specification, then the figures
of its command Dwords. Use the table of contents: the section and figure
numbers change between revisions. Cite the revision in the report.

### 2. Verify the opcode

```bash
grep -n "nvme_admin_identify" libnvme/src/nvme/nvme-types-base.h
```

Compare the value with the opcode table. Bits 1:0 of the opcode are the data
transfer direction: 00b none, 01b host to controller, 10b controller to host,
11b bidirectional.

### 3. Find the constructor

```bash
grep -n "^nvme_init_identify" libnvme/src/nvme/nvme-cmds-*.h
```

Search all `nvme-cmds-*.h` headers, see
[GAP-ANALYSIS-WORKFLOW.md](GAP-ANALYSIS-WORKFLOW.md), step 2.

### 4. Verify the Dword fields

For each field of Command Dwords 2, 3 and 10 to 15 in the spec:

- [ ] a `_SHIFT` and a `_MASK` constant exist
- [ ] `SHIFT` is the lowest bit of the field; `SHIFT` plus the width of `MASK`
      minus 1 is the highest bit
- [ ] the constructor puts the field into the right `cmd->cdw<N>`
- [ ] the parameter is wide enough for the field, and has the enum type if
      there is one
- [ ] a 0's based field is documented as such, and the conversion happens in
      exactly one place

Compare the mask with the fields of the same name of other commands, e.g. all
UUID Index fields.

### 5. Verify the rest of the constructor

- [ ] `cmd` is cleared first
- [ ] `nsid` follows the spec: a namespace, `NVME_NSID_ALL` or
      `NVME_NSID_NONE`
- [ ] `addr`/`data_len` (and `metadata`/`metadata_len`) are set if the
      command transfers data
- [ ] the kernel-doc comment names every parameter; the `libnvme - kdoc` test
      checks that

Lengths given in Dwords are rounded down from the byte length. Check that the
size of a data structure is a multiple of 4: otherwise its last bytes are
never transferred.

### 6. Verify the completion

If the spec defines Dword 0 of the completion queue entry for the command,
check that its fields are defined too, and that the caller decodes
`cmd.result`.

---

## Common Tasks

```bash
/nvme-spec verify-opcodes admin
/nvme-spec verify-opcodes io
/nvme-spec verify-command identify
/nvme-spec audit-commands nvme-cmds-base.h
```

Example report:

```
Command Verification: Identify
Spec: NVMe Base Spec 2.4, <section, figures>

✅ Opcode: 06h, nvme_admin_identify
✅ CDW10: CNS 07:00, CNTID 31:16
✅ CDW11: CNSSPECID 15:00, CSI 31:24
✅ CDW14: UUID Index 06:00
✅ Data buffer: 4096 bytes, controller to host
```

This guide verifies a command you already believe exists. To sweep a whole
spec chapter for commands, Log Page IDs, Feature IDs, or CNS values that are
missing entirely, see [GAP-ANALYSIS-WORKFLOW.md](GAP-ANALYSIS-WORKFLOW.md).

---

## Testing

The ioctl tests (`libnvme/tests/ioctl/*.c`) compare the command a constructor
builds with the expected Dwords. They are off by default:

```bash
meson setup .build-ioctl -Dioctl-tests=true
meson compile -C .build-ioctl
meson test -C .build-ioctl
```

Add a test there for a new constructor. Add size and offset checks for a new
data structure to `libnvme/tests/layout-checks.c`. A new CLI command also needs
a mock test, see "Add tests for a command" in nvme-cli's `CONTRIBUTING.md`.
