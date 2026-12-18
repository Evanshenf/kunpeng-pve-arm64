# ARM64 内核维护实测：IORT、GHES 和 PCI P2PDMA

[中文](arm64-pcie-maintenance.md) | [English](en/arm64-pcie-maintenance.md)

在鲲鹏 920 的 PVE ARM64 主机上，启动时的移位告警、PCIe 错误报告和
跨卡 DMA 选路分别由三段代码处理。排查完成超时前，先确认日志中哪些字段可信。

| 现象 | 修改位置 | 实机结果 |
|---|---|---|
| 启动时 IORT 报移位越界 | `acpi_iort_dma_get_max_cpu_address()` | 重启后告警消失 |
| AER 日志中出现可疑的 TLP 前缀 | `ghes_handle_aer()` | 已编入上游修复，未注入新故障 |
| 通用 P2PDMA 接口拒绝经过主桥的路径 | `pci_p2pdma_whitelist[]` | 对测试设备双向查询均从 `-1` 变为 `4` |

## 1. 启动阶段的 IORT 扫描

固件可以在命名组件中给出零位宽。测试版本把这个值传给
`DMA_BIT_MASK()` 后，UBSAN 报告移位量达到 64。
[本地修复](../patches/arm64-iort-dma-width.patch)让命名组件和根复合体都跳过
零位宽和不小于 64 的位宽。前者没有提供有效约束，后者不会收紧 64 位地址上限。
有效位宽仍参与原有的最小值计算。

将实机表交给抽取出的内核函数，在 ARM64 用户态重放。修改前后全局上限一致。
两类节点各覆盖 0 到 255，共 512 个边界检查。实机重启后再次查看启动日志，
原移位告警消失。若仍有请求者 ID 映射重叠提示，需单独核对相应的 IORT 条目。

## 2. 核对 GHES 打印的报文前缀

按四个报文头字关联固件记录与内核日志。11 组匹配样本中，内核打印的前两个
前缀字都与固件记录的根端口错误命令、错误状态寄存器相同。仅凭这些前缀
无法判断链路上发送了什么。固件独立记录的 `CmpltTO` 仍然有效。

采用 [Linux 提交 9c3ad3bfff20](https://github.com/torvalds/linux/commit/9c3ad3bfff20d2d7a0c9614db2a58e78123bf0ce)
修复错误记录的复制和字段布局。验证时确认修改后的函数与上游一致。
这项改动发生在硬件上报错误之后，不会补回缺失的完成包。

## 3. 按需评估主桥白名单

[可选补丁](../patches/pci-p2pdma-kunpeng-a120.patch)移植自
[openEuler OLK-6.6 v4 系列](https://mailweb.openeuler.org/archives/list/kernel%40openeuler.org/thread/CLKJF6LGY4OJ2LOO2JAY7FPJ6FVUACCQ/)。
它将 `19e5:a120` 加入 Linux 通用 P2PDMA 主桥白名单。该条目的标志为零，
可影响所有匹配主桥，也可能允许符合条件的跨主桥路径。部署前需核实平台支持、
设备归属和 DMA 隔离要求。只修复前两项时可跳过此补丁。

保留原 ACS 设置，调用 `pci_p2pdma_distance_many()` 检查两个方向。
返回值 `4` 是当前拓扑下的距离，其他机器的正值可能不同。
这项查询没有传输数据，无法证明交换芯片内直达、带宽或稳定性。
自行管理 IOVA 的驱动可能绕过这项判断。参见 [Linux P2PDMA 文档](https://docs.kernel.org/driver-api/pci/p2pdma.html)。

## 4. 构建、启动和回退

验证基线为 `7.0.14-6-pve`，对应 Ubuntu 内核标签 `Ubuntu-7.0.0-28.28i2`。
使用同发行号的公开 PVE 打包源码、原内核配置和匹配工具链。没有取得安装包
标注的原始打包提交。以下命令只检查补丁能否应用，在目标内核源码根目录运行，
将 `PATCH_DIR` 指向本仓库的 `patches` 目录。

```sh
git apply --check "$PATCH_DIR/arm64-iort-dma-width.patch"
# 仅在需要通用主桥选路时检查
git apply --check "$PATCH_DIR/pci-p2pdma-kunpeng-a120.patch"
```

1. 先检查发行版是否已有等效修复。保留可启动的旧内核、initrd 和模块。
2. 对照内核配置、模块引用和符号 CRC。此例的 18,071 个导出符号版本一致，
   另查 183 个模块的 12,126 项引用，未发现版本冲突。符号检查不能覆盖运行行为。
3. 先在无业务盘和直通设备的 ARM64 EFI 虚拟机中试启动，核对 NVMe、VFIO、
   设备映射和 ext4。再在维护窗口用单次启动项验证实机。若两版保留相同的
   `uname -r`，用 `uname -v`、`/proc/cmdline` 和镜像校验值区分构建。
4. 检查存储、设备归属、来宾与服务健康后，再设为默认启动项。若验收失败，
   从引导菜单选择保留的原版，并恢复原来的默认启动项。

本次没有在共享存储上重放已知会中断业务的高速跨卡读。
重启后的错误计数从零开始，不能据此认定读完成超时已经根治。
