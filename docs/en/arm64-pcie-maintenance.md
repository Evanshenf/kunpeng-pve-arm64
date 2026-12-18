# ARM64 kernel maintenance for IORT, GHES and PCI P2PDMA

[中文](../arm64-pcie-maintenance.md) | [English](arm64-pcie-maintenance.md)

On a Kunpeng 920 PVE ARM64 host, three separate kernel paths affected boot
diagnostics, PCIe error reports and DMA routing. Check which fields are
trustworthy before diagnosing a completion timeout.

| Observation | Kernel code | Hardware validation |
|---|---|---|
| Shift warning during IORT scanning | `acpi_iort_dma_get_max_cpu_address()` | The warning disappeared after reboot |
| Unexpected TLP prefixes in AER logs | `ghes_handle_aer()` | Built with the upstream fix, no new fault injected |
| Generic P2PDMA rejected a path through the host bridge | `pci_p2pdma_whitelist[]` | The distance query changed from `-1` to `4` in both directions |

## 1. IORT scanning at boot

A firmware named component reported a width of zero. Passing it to
`DMA_BIT_MASK()` triggered a UBSAN warning for a shift by 64.
The [local patch](../../patches/arm64-iort-dma-width.patch) skips zero
widths and widths of 64 or more for both named components and root complexes.
Zero gives no usable constraint. Widths of at least 64 cannot narrow the
64-bit limit. Valid widths still participate in the minimum calculation.

We replayed the firmware table with the extracted kernel function in ARM64
userspace. The global limit stayed the same. Both node types passed all
256 width values, for 512 checks. The shift warning disappeared on the
physical host after reboot. Overlapping requester ID mappings require
separate inspection of the corresponding IORT entries.

## 2. Checking the prefixes printed by GHES

We paired firmware and kernel records using all four header words.
In all 11 matches, the first two reported prefix words equaled the root
error command and status registers in the firmware record. These words alone
cannot establish what was sent on the link. The firmware independently
recorded `CmpltTO`.

We applied [Linux commit 9c3ad3bfff20](https://github.com/torvalds/linux/commit/9c3ad3bfff20d2d7a0c9614db2a58e78123bf0ce)
and compared the resulting function with upstream. The fix corrects the
copy and layout of error records after hardware reports an error. It cannot
recover a missing completion.

## 3. Evaluating the optional host bridge entry

The [optional patch](../../patches/pci-p2pdma-kunpeng-a120.patch) adapts
the [openEuler OLK-6.6 v4 series](https://mailweb.openeuler.org/archives/list/kernel%40openeuler.org/thread/CLKJF6LGY4OJ2LOO2JAY7FPJ6FVUACCQ/).
It adds `19e5:a120` to the generic Linux P2PDMA host bridge whitelist.
The entry has zero flags and applies to all matching host bridges. It can
also permit eligible paths across host bridges. Verify platform support,
device ownership and DMA isolation requirements first. Skip this change
when addressing only IORT and GHES.

With ACS unchanged, we queried `pci_p2pdma_distance_many()` in both
directions. The value `4` is specific to this topology. Other systems may
return different distances. The query transferred no data and provides no
evidence of switch-local routing, bandwidth or stability. Drivers managing
their own IOVAs may bypass this check. See the [Linux P2PDMA guide](https://docs.kernel.org/driver-api/pci/p2pdma.html).

## 4. Build, boot and rollback

The test used `7.0.14-6-pve` and Ubuntu kernel tag `Ubuntu-7.0.0-28.28i2`.
The original packaging commit was unavailable. We used the public PVE
packaging sources for the same release, the installed kernel configuration
and a matching toolchain. To check applicability only, run these commands
from the kernel source root with `PATCH_DIR` pointing to this repository's
`patches` directory.

```sh
git apply --check "$PATCH_DIR/arm64-iort-dma-width.patch"
# Only for systems that require the generic host bridge entry
git apply --check "$PATCH_DIR/pci-p2pdma-kunpeng-a120.patch"
```

1. Check for equivalent distribution fixes first. Keep the previous
   bootable kernel, initrd and modules.
2. Check configuration, module references and symbol CRCs. All 18,071
   exported symbol versions matched. We also checked 12,126 references
   from 183 modules. These checks cannot guarantee runtime behavior.
3. Boot an ARM64 EFI test VM without production disks or passthrough
   devices. Check NVMe, VFIO, device mapper and ext4. Then use a one-shot
   boot entry on the physical host during maintenance. When both builds
   share `uname -r`, check `uname -v`, `/proc/cmdline` and the image digest.
4. Verify storage, device ownership, guests and service health before
   changing the default. If validation fails, boot the retained kernel and
   restore the previous default.

We did not repeat the disruptive high-rate peer read on shared storage.
Error counters restart at boot. A zero count does not establish that the
original completion timeout is resolved.
