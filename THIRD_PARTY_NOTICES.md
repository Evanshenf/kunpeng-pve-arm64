# Third-Party Notices / 第三方声明

## Huawei Ascend

`patches/ascend310p-driver-26.1.1-pve-7.0-vnpu.patch` is a compatibility patch
for source files delivered inside the official Huawei Ascend 310P driver
package. The repository does not redistribute the original package, firmware,
prebuilt modules, certificates, or other vendor binaries. Users must obtain the
official package through an authorized Huawei/Ascend channel and comply with
the license notices shipped with that package.

该补丁仅描述对华为官方 Ascend 310P 驱动源码的兼容性修改。仓库不分发原始
驱动包、固件、预编译模块、证书或其他厂商二进制。使用者应从获得授权的
华为/昇腾渠道取得官方包，并遵守包内许可证与权利声明。

Huawei, Ascend, Atlas, and related names are trademarks of their respective
owners. This project is an independent community compatibility effort and does
not imply endorsement or official support by Huawei.

## Linux mdev

The compatibility patch carries the mediated-device core implementation from
the Linux stable `v7.0.14` source tree because the tested PVE kernel was built
without `CONFIG_VFIO_MDEV`. Those files retain their original SPDX and
copyright notices and are distributed under GPL-2.0-only.

Reference: <https://docs.kernel.org/driver-api/vfio-mediated-device.html>

## Proxmox VE

Proxmox and Proxmox VE are trademarks of Proxmox Server Solutions GmbH. This
repository is not an official Proxmox product or support commitment.

`patches/pve-qemu-11.0.3-ascend310p-vfio.patch` modifies the VFIO PCI code in
QEMU as packaged by Proxmox VE. It contains only source-level changes and does
not redistribute a QEMU or PVE binary. QEMU and the PVE packaging remain
subject to their respective upstream licenses and notices.

## vLLM Ascend

`examples/qwen3-vl-310p/patch_mm_merge_310p.py` follows the 310P multimodal
workaround proposed in vllm-ascend PR #12914. The file retains its
Apache-2.0 SPDX notice. The repository does not redistribute the vLLM Ascend
container image or Qwen model weights.

Reference: <https://github.com/vllm-project/vllm-ascend/pull/12914>

## Linux ARM64 and PCI P2PDMA

The two kernel diffs below are distributed under GPL-2.0-only.
Both target the Linux source packaged for PVE ARM64.

- `patches/arm64-iort-dma-width.patch` modifies the ACPI IORT DMA limit scan.
- `patches/pci-p2pdma-kunpeng-a120.patch` adapts Hou Tao's HiSilicon host
  bridge entry from the [openEuler OLK-6.6 v4 series](https://mailweb.openeuler.org/archives/list/kernel%40openeuler.org/thread/CLKJF6LGY4OJ2LOO2JAY7FPJ6FVUACCQ/).

两份内核补丁按 GPL-2.0-only 分发。IORT 修复针对启动阶段的 DMA 上限计算。
可选的主桥条目移植自上述 openEuler 补丁系列。GHES 修复仅链接 Linux 上游提交。
