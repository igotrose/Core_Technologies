# Linux BSP Interview

> 目标：能从板卡上电一直讲到 Linux 系统交付，并能回答启动失败、外设异常和镜像量产类问题。

## 1. 什么是 BSP？

BSP 是 Board Support Package，即让操作系统在特定硬件平台上启动并稳定运行的一组软件和配置，通常包括：

- Bootloader
- Linux Kernel、defconfig 和补丁
- 设备树
- 芯片与板级驱动
- 固件和二进制文件
- Rootfs overlay、系统服务和初始化脚本
- 分区表、打包和烧录工具
- 升级、恢复、测试与交付文档

BSP 不只是“改驱动”。它连接芯片、板卡、内核、用户态和生产交付。

## 2. Linux 从上电到用户态的启动流程

典型 ARM SoC 启动链：

```text
BootROM -> SPL/TPL -> U-Boot -> Linux Kernel -> initramfs/Rootfs -> init/systemd -> 用户服务
```

- BootROM：芯片内部固化代码，选择启动介质并加载下一阶段。
- SPL/TPL：完成 SRAM 阶段初始化，重点是时钟和 DDR，再加载完整 U-Boot。
- U-Boot：初始化必要硬件，读取环境变量，加载 Kernel、DTB 和可选 initramfs。
- Kernel：解压、初始化内存和调度器、解析设备树、加载内建驱动、挂载根文件系统。
- init/systemd：作为 PID 1 拉起挂载、udev、网络和业务服务。

面试时要指出：不同平台命名不同，例如 Rockchip 常见 loader、idbloader、trust、MiniLoaderAll 等，但职责仍可映射到上述阶段。

## 3. 如何判断启动卡在哪一阶段？

按“最后一条可靠日志”划分：

| 现象 | 可能阶段 | 优先检查 |
|---|---|---|
| 串口完全无输出 | BootROM / 供电 / 串口 | 电源、启动模式、UART 电平与波特率 |
| 只有 SPL 日志 | DDR / 加载 U-Boot | DDR 参数、存储介质、镜像偏移 |
| 停在 U-Boot | 加载 Kernel/DTB | 环境变量、分区、文件地址、镜像格式 |
| `Starting kernel...` 后无输出 | Kernel 早期 | console、earlycon、DTB、解压地址 |
| Kernel panic 找不到 Rootfs | 根文件系统 | `root=`、驱动是否内建、UUID、文件系统 |
| 已进入 systemd 但服务失败 | 用户态 | journal、依赖、权限、环境和路径 |

常用手段：

```bash
printenv
part list mmc 0
ext4ls mmc 0:1 /
setenv bootargs "${bootargs} earlycon ignore_loglevel"
dmesg -T
journalctl -b -p warning
systemd-analyze blame
```

## 4. U-Boot 的主要职责是什么？

U-Boot 主要负责：

- 初始化启动必需的硬件
- 提供串口命令行和基础诊断能力
- 选择 eMMC、SD、SPI NOR、NAND、USB 或网络等启动源
- 加载 Kernel、DTB 和 initramfs
- 组织 `bootargs` 并跳转到内核
- 支持烧录、恢复、A/B 启动和启动计数等产品功能

不应把所有硬件都在 U-Boot 中完整初始化。通常只初始化启动所必需或开机画面所需的部分，避免启动慢和与内核重复管理。

## 5. `bootcmd`、`bootargs` 和环境变量是什么关系？

- `bootcmd`：U-Boot 自动启动时执行的命令序列。
- `bootargs`：传给 Linux 的内核命令行。
- 环境变量：保存启动介质、控制台、分区、加载地址等可变配置。

典型 `bootargs`：

```text
console=ttyS2,1500000 root=PARTUUID=... rootwait rw loglevel=7
```

排查时需要核对运行时实际参数：

```bash
cat /proc/cmdline
```

不能只看源码中的默认配置，因为环境分区里的旧变量可能覆盖新默认值。

## 6. Kernel、DTB 和 Rootfs 如何配套？

三者必须在接口和版本上匹配：

- Kernel 配置决定控制器、文件系统和驱动是否可用。
- DTB 描述板级资源与连接关系。
- Rootfs 提供模块、固件、库、工具和服务。

常见不匹配：

- Kernel 已更新但 DTB 仍是旧版。
- `/lib/modules/$(uname -r)` 与运行内核版本不同。
- 外部模块 vermagic 或 `Module.symvers` 不匹配。
- 固件缺失导致 Wi-Fi、GPU、NPU 等驱动 probe 失败。
- 用户态库与内核驱动 ABI 不兼容。

## 7. 设备树在 BSP 中解决什么问题？

设备树描述“板上有什么、如何连接、使用哪些资源”，驱动描述“这一类设备如何工作”。常用属性包括：

- `compatible`：匹配驱动。
- `reg`：寄存器地址或总线地址。
- `interrupts`：中断信息。
- `clocks`、`resets`、`power-domains`：时钟、复位和电源域。
- `pinctrl-*`：引脚复用和电气属性。
- `*-supply`：regulator 供电关系。
- `status`：节点是否启用。

板级 DTS 应尽量引用 SoC `.dtsi`，只覆盖板级差异，避免复制大段公共节点。

## 8. defconfig、Kconfig 和 `.config` 的关系

- Kconfig：定义配置项、依赖关系和菜单。
- defconfig：平台维护的一组最小默认配置。
- `.config`：本次实际构建使用的完整配置。

常用流程：

```bash
make ARCH=arm64 board_defconfig
make ARCH=arm64 menuconfig
make ARCH=arm64 savedefconfig
```

交付时应提交精简后的 defconfig 或明确的 config fragment，不应只保留本地 `.config`。

## 9. 驱动应该编进内核还是编成模块？

适合内建 `=y`：

- 启动早期必需的存储、文件系统和根分区依赖
- console、关键时钟、电源和总线驱动
- 无 initramfs 时挂载 Rootfs 前必须使用的驱动

适合模块 `=m`：

- 非启动必需外设
- 需要独立更新、按需加载或便于调试的驱动
- 不同产品型号可选的功能

判断核心是“首次挂载根文件系统前是否需要”，而不是简单追求内核镜像越小越好。

## 10. initramfs 和 Rootfs 有什么区别？

initramfs 是内核启动早期解包到内存的临时根文件系统，常用于：

- 加载真实 Rootfs 所需模块
- 解密磁盘、组 RAID 或 LVM
- 恢复、升级和故障救援
- 切换到真实根文件系统

Rootfs 是系统长期运行使用的根文件系统。initramfs 中的 `/init` 完成准备后，一般通过 `switch_root` 进入真实 Rootfs。

## 11. Buildroot、Yocto 和 Debian/Ubuntu Rootfs 怎么选？

| 方案 | 优点 | 适用场景 |
|---|---|---|
| Buildroot | 简单、构建快、镜像小 | 固定功能设备、快速产品化 |
| Yocto | 分层和配方完善、可复现、适合多产品 | 大型产品线、长期维护 |
| Debian/Ubuntu | 软件生态丰富、开发方便 | 边缘计算、服务器型嵌入式设备 |

Debian/Ubuntu 不是免维护：仍要处理内核模块、固件、包源、版本锁定、只读保护和升级策略。

## 12. 交叉编译工具链需要关注什么？

- 目标架构和 ABI，例如 `aarch64-linux-gnu`。
- GCC、binutils 与内核/用户态要求。
- libc 类型和版本，例如 glibc、musl。
- sysroot 中的头文件和库。
- 浮点 ABI、字节序和 CPU 指令集。

出现“能编译、板上不能运行”时检查：

```bash
file app
readelf -h app
readelf -l app | grep interpreter
ldd app
```

## 13. 板级 Bring-up 的推荐顺序

1. 电源、时钟、复位和调试串口。
2. DDR 和启动存储。
3. U-Boot 与 Kernel 基本启动。
4. eMMC/SD、Rootfs 和看门狗。
5. pinctrl、GPIO、I2C、SPI、UART。
6. 网口、USB、PCIe 等高速接口。
7. 显示、触摸、摄像头和音频。
8. thermal、DVFS、休眠唤醒和稳定性。
9. 系统服务、升级、老化测试和量产。

这个顺序体现依赖关系。底层供电或时钟未稳定时，不应直接在上层反复改驱动。

## 14. 新板上电前后要做什么？

上电前：

- 审原理图、GPIO 电平、上拉下拉和电源时序。
- 确认启动模式、电源限流、调试串口和测试点。
- 对比参考设计与板级 DTS。

上电后：

- 分阶段测量各路电源、复位和关键时钟。
- 保留完整串口日志和软件版本。
- 先做最小系统，再逐项开启外设。
- 每解决一项就固化配置并回归，避免同时修改多个变量。

## 15. 外设 probe 失败如何排查？

按依赖链排查：

```text
节点是否启用
-> compatible 是否匹配
-> 总线控制器是否工作
-> pinctrl 是否正确
-> clock/reset/regulator/power-domain 是否就绪
-> GPIO 与 IRQ 极性是否正确
-> 驱动是否内建或已加载
-> probe 返回值和 deferred probe
```

常用命令：

```bash
dmesg | grep -iE "fail|error|defer|probe"
cat /sys/kernel/debug/devices_deferred
ls /sys/bus/platform/devices
ls /sys/bus/i2c/devices
ls /sys/bus/spi/devices
```

## 16. 如何调试 Kernel panic？

先完整记录 panic 前后的调用栈，然后确认：

- panic 类型：空指针、越界、锁死、找不到 Rootfs 等。
- `PC/LR`、寄存器和 call trace。
- 内核、DTB、模块和符号文件是否来自同一次构建。
- 是否可以稳定复现，以及最近变更是什么。

用带符号的 `vmlinux` 定位：

```bash
scripts/faddr2line vmlinux function+0xoffset
aarch64-linux-gnu-addr2line -e vmlinux address
```

必要时启用 `earlycon`、KASAN、lockdep、dynamic debug、pstore/ramoops 或 kdump。

## 17. systemd 服务启动失败怎么查？

```bash
systemctl status service-name
journalctl -u service-name -b
systemctl cat service-name
systemctl list-dependencies service-name
```

重点检查：

- `After=` 只定义顺序，`Requires=` / `Wants=` 才定义依赖拉起关系。
- 程序是否使用绝对路径。
- 服务用户、文件权限、工作目录和环境变量。
- 设备节点或网络是否真正 ready。
- `Type=`、退出码和重启策略是否合理。

不要用固定 `sleep` 掩盖依赖问题，应使用 udev、device unit、network-online target 或显式健康检查。

## 18. Linux 镜像通常包含哪些分区？

因平台而异，常见包括：

- loader / bootloader
- environment / parameter
- boot：Kernel、DTB、initramfs
- rootfs
- recovery
- userdata / data
- misc / metadata

设计时关注偏移、大小、擦除块、文件系统、只读策略、扩容、升级原子性和掉电保护。

## 19. A/B 升级如何保证可靠性？

核心思想是保留当前可用槽位，在非活动槽写入新版本：

1. 下载并校验升级包。
2. 写入 inactive slot。
3. 设置下一次启动槽和有限重试次数。
4. 新系统启动后执行健康检查。
5. 成功则标记 slot successful；失败则回滚。

还要考虑签名验证、版本防回退、配置迁移、断电恢复和 bootloader 自身升级风险。

## 20. 如何保证 BSP 构建可复现？

- 固定源码 commit、工具链、依赖包和容器环境。
- 保存 defconfig、DTS、补丁和 Rootfs 配方。
- 由脚本统一构建、打包、生成校验值和版本清单。
- 将 Git commit、构建时间、产品型号写入版本信息。
- 禁止依赖个人目录中的未提交文件。
- 对发布镜像执行启动、外设、升级和回滚测试。

## 21. 量产测试应该覆盖什么？

- 唯一标识、MAC/序列号和安全密钥写入。
- DDR、eMMC/flash 容量与坏块。
- USB、网口、Wi-Fi、蜂窝网络。
- 显示、触摸、摄像头、音频和传感器。
- RTC、风扇、温度、看门狗和按键 LED。
- 重启、掉电、老化、温循和异常恢复。
- 测试结果与设备序列号绑定并可追溯。

## 22. BSP 常见的性能和稳定性问题

- CPU 频率上不去：检查 OPP、regulator、thermal 和 cpufreq governor。
- 设备高负载掉线：检查电源完整性、时钟、温度、IOMMU 和总线错误。
- 内存不足：区分匿名页、page cache、slab、CMA 和进程泄漏。
- 启动慢：分析 U-Boot 时间、Kernel initcall 和 systemd critical chain。
- 随机死机：保留 pstore、watchdog、内核栈和硬件复位原因。

常用命令：

```bash
cat /sys/kernel/debug/clk/clk_summary
cat /sys/kernel/debug/regulator/regulator_summary
cat /sys/kernel/debug/pinctrl/*/pinmux-pins
cat /proc/meminfo
slabtop
systemd-analyze critical-chain
```

## 23. Linux BSP 高频追问题

### 为什么设备树改了却不生效？

- 编译的不是当前板型 DTS。
- 烧录或加载的仍是旧 DTB。
- U-Boot 从另一个分区或文件加载 DTB。
- overlay 覆盖了属性。
- 修改了源码但增量构建没有更新产物。

应对比运行时设备树：

```bash
dtc -I fs -O dts /sys/firmware/devicetree/base
```

### `-EPROBE_DEFER` 是错误吗？

它表示依赖的 provider 尚未就绪，内核会稍后重试。启动早期少量出现可以正常；如果最终仍在 `devices_deferred` 中，就要查缺失的 regulator、clock、GPIO、PHY 等依赖。

### 为什么模块加载时报 `invalid module format`？

常见原因是 vermagic、架构、编译器特性、模块签名或 `CONFIG_MODVERSIONS` 不匹配。比较：

```bash
uname -r
modinfo module.ko
dmesg | tail
```

### `rootwait` 和 `rootdelay` 有什么区别？

`rootwait` 一直等待根设备出现；`rootdelay=N` 固定等待 N 秒。对枚举时间不确定的存储设备，`rootwait` 更可靠，但它也可能让错误配置表现为永久等待。

## 24. Linux 设备驱动模型与 platform 总线

Linux 设备模型的核心对象是：

```text
bus（总线）
├── device（设备）
└── driver（驱动）
```

总线负责维护设备和驱动，并执行匹配。匹配成功后，驱动核心调用驱动提供的 `probe()` 回调完成设备实例初始化。

不是所有驱动都是 platform driver：

| 设备 | 驱动类型 | 常见结构体 |
| --- | --- | --- |
| SoC 内部 UART、GPIO、PWM 控制器 | platform | `struct platform_driver` |
| I2C 触摸、RTC、传感器 | I2C | `struct i2c_driver` |
| SPI Flash、LCD、ADC | SPI | `struct spi_driver` |
| PCIe 网卡、算力卡 | PCI | `struct pci_driver` |
| USB 外设 | USB | `struct usb_driver` |
| 以太网 PHY | MDIO | `struct phy_driver` |

platform bus 主要承载无法通过硬件自动发现、需要由设备树或 ACPI 描述的 SoC/板级设备。

例如，SoC 的 I2C 控制器通常是 platform device，而挂在该控制器上的触摸芯片是 I2C device：

```text
platform bus
└── I2C Controller
    └── I2C bus
        └── Touch Controller
```

### platform 设备如何匹配驱动？

常见匹配依据：

1. 设备树 `compatible` 与驱动 `of_match_table`。
2. ACPI 匹配表。
3. `platform_device_id`。
4. 设备名与驱动名。

```dts
demo@10000000 {
    compatible = "vendor,demo";
    reg = <0x10000000 0x1000>;
    interrupts = <10>;
};
```

```c
static const struct of_device_id demo_of_match[] = {
    { .compatible = "vendor,demo" },
    { }
};
MODULE_DEVICE_TABLE(of, demo_of_match);

static struct platform_driver demo_driver = {
    .probe = demo_probe,
    .remove = demo_remove,
    .driver = {
        .name = "demo",
        .of_match_table = demo_of_match,
    },
};
```

## 25. `probe()` 的调用链与职责

`probe` 既表示“探测并绑定设备”的动作，也表示驱动结构体中的函数指针。驱动实现的 `xxx_probe()` 是由驱动核心调用的回调函数。

```text
注册 device / driver
        ↓
bus 执行 match
        ↓
匹配成功
        ↓
驱动核心调用 probe
        ├── 返回 0：设备与驱动绑定成功
        ├── 返回普通错误：绑定失败
        └── 返回 -EPROBE_DEFER：依赖未就绪，稍后重试
```

模块加载成功只代表驱动已注册，不代表一定存在匹配设备，也不代表 `probe()` 一定执行。

### `probe()` 通常做什么？

1. 分配并初始化驱动私有数据。
2. 获取 MMIO、IRQ、GPIO、clock、reset、regulator、PHY。
3. 读取并校验设备树属性。
4. 初始化硬件、申请中断和 DMA 资源。
5. 注册字符设备、input、netdev、DRM 等上层接口。
6. 使用 `platform_set_drvdata()` 保存私有数据。

```c
static int demo_probe(struct platform_device *pdev)
{
    struct demo_device *demo;
    int ret;

    demo = devm_kzalloc(&pdev->dev, sizeof(*demo), GFP_KERNEL);
    if (!demo)
        return -ENOMEM;

    demo->base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(demo->base))
        return PTR_ERR(demo->base);

    demo->irq = platform_get_irq(pdev, 0);
    if (demo->irq < 0)
        return demo->irq;

    ret = devm_request_irq(&pdev->dev, demo->irq,
                           demo_irq_handler, 0,
                           dev_name(&pdev->dev), demo);
    if (ret)
        return ret;

    platform_set_drvdata(pdev, demo);
    return 0;
}
```

### 为什么会出现 `-EPROBE_DEFER`？

consumer 驱动依赖的 provider 尚未完成注册，例如 regulator、clock、reset、GPIO expander 或 PHY 还没准备好。驱动核心会在后续重新尝试。

排查长期 deferred probe：

```bash
cat /sys/kernel/debug/devices_deferred
dmesg | grep -i defer
```

推荐使用 `dev_err_probe()`，它能够正确处理 deferred probe 日志：

```c
clk = devm_clk_get(dev, NULL);
if (IS_ERR(clk))
    return dev_err_probe(dev, PTR_ERR(clk),
                         "failed to get clock\n");
```

## 26. MMIO、寄存器与 `volatile`

MMIO（Memory-Mapped I/O）是把外设控制器寄存器映射到 CPU 地址空间。SDMMC、SDIO、UART、I2C、SPI、USB 和 PCIe 是控制器或总线类型，它们的控制器寄存器通常通过 MMIO 访问，但这些协议本身不是 MMIO。

```text
CPU --MMIO--> SDMMC Controller --SD/MMC 协议--> eMMC/SD 卡
CPU --MMIO--> I2C Controller   --I2C 协议----> RTC
CPU --MMIO--> PCIe Controller  --PCIe 链路---> Endpoint
```

设备树 `reg` 描述控制器的物理寄存器区域：

```dts
controller@fe2b0000 {
    reg = <0x0 0xfe2b0000 0x0 0x4000>;
};
```

Linux 驱动先映射资源，再通过 I/O accessor 访问：

```c
base = devm_platform_ioremap_resource(pdev, 0);
if (IS_ERR(base))
    return PTR_ERR(base);

status = readl(base + STATUS_REG);
writel(value, base + CONTROL_REG);
```

裸机程序经常使用 `volatile` 指针访问寄存器，但 Linux 内核应优先使用 `readl()`、`writel()` 等接口，因为它们还表达 I/O 地址、访问宽度、端序和顺序语义。

寄存器操作需要检查数据手册中的：

- RO、WO、RW 权限。
- W1C（写 1 清零）、W0C、读清零和自清零位。
- 保留位的处理要求。
- 访问宽度和对齐。
- 上电默认值与复位值。
- 操作顺序、延时和状态轮询超时。

读改写并不适用于所有寄存器：W1C 或读清零寄存器可能因读改写产生副作用；并发读改写还可能丢失其他执行流的更新。

## 27. clock、reset、regulator、pinctrl 和 GPIO

外设 Bring-up 不只是写驱动代码，还要确保硬件依赖按正确顺序就绪。

### clock

- 驱动通过 clock framework 获取和使能时钟。
- 注意父时钟、目标频率、共享时钟和 enable/disable 平衡。
- 时钟频率错误会表现为通信超时、波特率错误或协议不稳定。

```c
clk = devm_clk_get(dev, NULL);
ret = clk_prepare_enable(clk);
```

### reset

- reset controller 管理外设复位线。
- 常见顺序为：供电稳定、时钟准备、解除复位、初始化寄存器。
- 具体顺序必须以芯片手册为准。

```c
reset = devm_reset_control_get_exclusive(dev, NULL);
reset_control_deassert(reset);
```

### regulator

- regulator 表示可控电源轨。
- 检查电压范围、上电延时、共享消费者和 always-on/boot-on 属性。
- 驱动关闭共享电源前必须正确维护引用关系。

### pinctrl 与 GPIO

- pinctrl 决定引脚复用、电气属性、上下拉和驱动能力。
- GPIO 是引脚被复用为通用输入输出后的功能。
- 一个引脚不能同时既作为 UART TX，又作为普通 GPIO 使用。

常用排查：

```bash
cat /sys/kernel/debug/clk/clk_summary
cat /sys/kernel/debug/regulator/regulator_summary
cat /sys/kernel/debug/pinctrl/*/pinmux-pins
cat /sys/kernel/debug/gpio
```

## 28. 中断、线程化中断与下半部

硬中断处理函数应尽可能短：

- 读取并确认中断原因。
- 清除或屏蔽中断源。
- 保存必要状态。
- 唤醒后续处理，不执行可睡眠或耗时操作。

```c
static irqreturn_t demo_irq_handler(int irq, void *data)
{
    struct demo_device *demo = data;
    uint32_t status = readl(demo->base + IRQ_STATUS);

    if (!(status & DEMO_IRQ_PENDING))
        return IRQ_NONE;

    writel(DEMO_IRQ_PENDING, demo->base + IRQ_STATUS);
    schedule_work(&demo->work);
    return IRQ_HANDLED;
}
```

常见后续处理机制：

| 机制 | 能否睡眠 | 适用场景 |
| --- | --- | --- |
| 硬中断 handler | 否 | 最短的中断确认与状态保存 |
| threaded IRQ | 通常可以 | 大部分中断处理需要睡眠接口 |
| workqueue | 可以 | 延后到进程上下文执行 |
| tasklet/softirq | 否 | 短小且不能睡眠的下半部 |

排查中断问题：

```bash
cat /proc/interrupts
cat /proc/irq/<irq>/smp_affinity_list
```

重点确认中断号、触发类型、电平是否持续有效、状态位是否正确清除，以及共享中断中是否返回了正确的 `IRQ_NONE/IRQ_HANDLED`。

## 29. DMA、Cache 一致性与 IOMMU

DMA 是设备直接访问内存的数据通路，不能简单把 CPU 指针转换成整数后交给硬件。

原因包括：

- 设备看到的是 DMA 地址，不一定等于 CPU 物理地址。
- 系统可能启用 IOMMU。
- 设备可能只支持 32 位或更窄地址。
- CPU Cache 与设备访问可能不一致。
- 内存可能不连续或不满足设备对齐要求。

两类常见 DMA API：

### 一致性映射

```c
cpu_addr = dma_alloc_coherent(dev, size, &dma_addr, GFP_KERNEL);
```

适合描述符、控制块等 CPU 和设备频繁共享的数据。CPU 使用 `cpu_addr`，设备使用 `dma_addr`。

### 流式映射

```c
dma_addr = dma_map_single(dev, buffer, size, DMA_TO_DEVICE);
if (dma_mapping_error(dev, dma_addr))
    return -EIO;

/* 提交给设备 */

dma_unmap_single(dev, dma_addr, size, DMA_TO_DEVICE);
```

映射方向必须正确，并严格匹配 map/unmap。需要在 CPU 与设备之间反复转移所有权时，按 API 要求执行同步。

常见故障表现：

- 小数据正常、大数据损坏。
- 开 Cache 后异常，关闭 Cache 后正常。
- 低地址内存正常，高地址内存失败。
- 开启 IOMMU 后设备访问 fault。
- 描述符内容正确但设备看到旧数据。

排查时检查 DMA mask、IOMMU fault、buffer 生命周期、映射方向、对齐、长度和所有权切换。

## 30. 驱动并发、锁与异步生命周期

驱动并发来源包括：

- 多个进程同时调用文件操作。
- IRQ 与进程上下文同时访问状态。
- timer、workqueue 与 `remove()` 并发。
- runtime PM 与正常 I/O 并发。
- 设备热插拔和异步回调。

常见同步选择：

| 原语 | 特点 | 典型场景 |
| --- | --- | --- |
| `mutex` | 可睡眠 | 进程上下文中的较长临界区 |
| `spinlock` | 忙等、不可睡眠 | IRQ 与进程共享的短临界区 |
| `atomic_t` | 单个原子计数/状态 | 引用计数、简单状态更新 |
| `completion` | 等待一次事件完成 | 等待传输完成或 IRQ |
| wait queue | 条件等待 | 阻塞式读写、状态变化 |

`remove()` 的关键不是只释放内存，而是先阻止新的访问，再同步取消 IRQ、timer、workqueue、DMA 和用户接口，最后释放资源，防止 use-after-free。

```text
停止新请求
  -> 注销上层接口
  -> 屏蔽硬件中断
  -> synchronize_irq()
  -> cancel_work_sync()/del_timer_sync()
  -> 停止 DMA 和硬件
  -> 释放资源
```

## 31. 电源管理与 suspend/resume

Linux 电源管理常分为：

- System suspend/resume：整机进入和退出休眠。
- Runtime PM：设备空闲时单独掉电或关时钟。

驱动在 suspend 时通常需要：

1. 停止新请求并等待在途操作完成。
2. 保存不能由硬件保留的寄存器状态。
3. 配置 wakeup source。
4. 屏蔽不需要的中断。
5. 按顺序关闭时钟、电源或拉复位。

resume 时按相反的硬件依赖顺序恢复，并重新初始化丢失状态。

常见问题：

- 休眠后设备不再 probe：通常是误解，普通 resume 不会重新执行首次 `probe()`。
- 唤醒后寄存器恢复不完整。
- IRQ 在设备未恢复时提前到达。
- runtime PM 引用计数不平衡。
- clock/regulator 被过早关闭。
- GPIO wakeup 极性或 pinctrl sleep 状态错误。

排查可结合：

```bash
cat /sys/kernel/debug/wakeup_sources
cat /sys/power/wakeup_count
cat /sys/bus/platform/devices/<device>/power/runtime_status
dmesg -w
```

## 32. 用户态、内核态与驱动接口

### 用户态和内核态有什么区别？

Linux 通过 CPU 特权级和虚拟内存机制隔离用户程序与内核：

| 对比项 | 用户态 | 内核态 |
| --- | --- | --- |
| CPU 权限 | 低特权级 | 高特权级 |
| 地址空间 | 每个进程相对独立 | 内核地址空间由系统共享 |
| 硬件访问 | 不能直接随意访问 | 可通过内核接口访问硬件 |
| 故障影响 | 通常终止当前进程 | 可能导致 oops、panic 或整机异常 |
| 可用接口 | libc、系统调用 | 内核 API，不能直接使用用户态 libc |
| 调度与睡眠 | 通常允许阻塞 | 取决于当前执行上下文 |

用户态不能直接访问设备物理地址、执行特权指令或任意操作内核数据。需要通过系统调用进入内核，由内核验证参数和权限后完成操作。

### 用户态如何进入内核态？

常见入口包括：

- 系统调用，例如 `open()`、`read()`、`write()`、`ioctl()`、`mmap()`。
- 异常，例如缺页异常。
- 硬件中断，例如设备完成一次 DMA 传输。

以字符设备读取为例：

```text
用户程序调用 read(fd, buffer, size)
            ↓
libc 封装系统调用
            ↓
CPU 切换到内核态
            ↓
VFS 查找 struct file
            ↓
调用 file_operations.read
            ↓
驱动读取设备并复制数据
            ↓
系统调用返回用户态
```

从用户态进入内核态不等于创建新线程。系统调用通常仍在当前进程的上下文中执行，只是 CPU 特权级和执行代码发生了变化。

### 什么是进程上下文和中断上下文？

**进程上下文**：

- 代表某个当前进程执行。
- 有有效的 `current`。
- 通常允许睡眠和被调度。
- 系统调用和大多数 workqueue 回调属于进程上下文。

**中断上下文**：

- 由硬件中断触发，不代表普通用户进程执行。
- 不能睡眠，不能调用可能阻塞的接口。
- 应尽快处理中断源并退出。

判断内核代码能否睡眠，关键是当前上下文以及是否持有自旋锁、是否关闭抢占或中断，不能只看函数位于哪个驱动文件。

### 为什么不能直接解引用用户态指针？

驱动从系统调用收到的用户指针可能：

- 指向未映射或无权访问的地址。
- 跨越合法与非法页面边界。
- 在检查之后被其他线程改变映射或内容。
- 来自恶意程序，故意构造越界地址。

因此内核不能直接执行：

```c
/* 错误示例 */
value = *user_pointer;
```

应使用专用接口：

```c
if (copy_from_user(kernel_buffer, user_buffer, size))
    return -EFAULT;

if (copy_to_user(user_buffer, kernel_buffer, size))
    return -EFAULT;
```

`copy_from_user()` 和 `copy_to_user()` 返回的是**未成功复制的字节数**，返回 `0` 才表示全部成功。

复制用户内存可能触发缺页并睡眠，所以通常不能在硬中断、软中断或持有自旋锁的上下文中调用。

### `get_user()` 和 `put_user()` 什么时候使用？

它们适合访问单个简单值：

```c
int value;

if (get_user(value, user_value))
    return -EFAULT;

if (put_user(value, user_value))
    return -EFAULT;
```

结构体或缓冲区通常使用 `copy_from_user()`、`copy_to_user()`。无论哪种接口，都需要先验证长度、范围、命令类型和对象状态。

### 字符设备的 `file_operations` 是什么？

`struct file_operations` 是一组函数指针，用于把用户态文件操作分发给具体驱动：

```c
static const struct file_operations demo_fops = {
    .owner          = THIS_MODULE,
    .open           = demo_open,
    .release        = demo_release,
    .read           = demo_read,
    .write          = demo_write,
    .unlocked_ioctl = demo_ioctl,
    .poll           = demo_poll,
    .mmap           = demo_mmap,
};
```

常见对象关系：

- `struct inode` 表示文件系统中的设备节点信息。
- `struct file` 表示一次打开实例。
- `file->private_data` 常用于保存本次打开关联的驱动对象或上下文。
- 多次 `open()` 会产生不同的 `struct file`，但可能访问同一个硬件设备。

### `ioctl()` 适合做什么？

`read/write` 适合流式数据，`ioctl` 适合设备配置和控制命令，例如设置模式、查询状态、启动特殊操作。

```c
#define DEMO_IOC_MAGIC  'D'
#define DEMO_SET_MODE   _IOW(DEMO_IOC_MAGIC, 1, struct demo_mode)
#define DEMO_GET_STATUS _IOR(DEMO_IOC_MAGIC, 2, struct demo_status)
```

驱动需要：

- 检查命令类型和编号。
- 检查参数长度与方向。
- 使用用户内存复制接口。
- 检查字段范围和保留字段。
- 考虑 32/64 位兼容，必要时实现 `compat_ioctl`。
- 保持用户态 ABI 稳定，不能随意改变已发布结构体布局。

对外 ABI 建议使用固定宽度整数类型，避免直接暴露内核指针、`long` 或带不确定填充的结构体。

### 阻塞 I/O 和非阻塞 I/O 有什么区别？

当设备暂无数据时：

- 阻塞模式：驱动让当前进程睡眠，数据到达后唤醒。
- 非阻塞模式：立即返回 `-EAGAIN`。

```c
if (buffer_empty(device)) {
    if (file->f_flags & O_NONBLOCK)
        return -EAGAIN;

    ret = wait_event_interruptible(device->read_queue,
                                   !buffer_empty(device));
    if (ret)
        return ret;
}
```

中断或生产者写入数据后：

```c
wake_up_interruptible(&device->read_queue);
```

等待条件必须在循环或 `wait_event*()` 条件中重新检查，因为唤醒不一定代表资源仍然可用，也可能收到信号或发生竞争。

### `poll/select/epoll` 与驱动有什么关系？

用户态使用 `poll()`、`select()` 或 `epoll` 等待文件描述符事件。驱动的 `.poll` 回调需要：

1. 使用 `poll_wait()` 把当前等待者加入驱动等待队列。
2. 检查当前设备状态。
3. 返回可读、可写或错误事件掩码。

```c
static __poll_t demo_poll(struct file *file, poll_table *wait)
{
    struct demo_device *device = file->private_data;
    __poll_t mask = 0;

    poll_wait(file, &device->read_queue, wait);

    if (!buffer_empty(device))
        mask |= EPOLLIN | EPOLLRDNORM;
    if (!buffer_full(device))
        mask |= EPOLLOUT | EPOLLWRNORM;

    return mask;
}
```

`.poll` 通常不负责长期阻塞等待，而是注册等待队列并报告当前状态。

### `mmap()` 为什么比 `read/write` 快？

`read/write` 通常需要在内核缓冲区与用户缓冲区之间复制数据。`mmap()` 可以把一组页映射进用户进程地址空间，使用户态直接访问共享缓冲区，减少复制和系统调用次数。

但 `mmap()` 不代表用户态可以任意访问所有物理内存。驱动必须严格限制：

- 映射长度和偏移。
- 允许映射的页范围。
- 页面权限和 Cache 属性。
- 缓冲区生命周期。
- 设备移除和进程退出时的并发关系。

DMA 缓冲区应优先使用 `dma_mmap_coherent()` 等匹配的 DMA API，不要随意用 `virt_to_phys()` 推导映射地址。

### `/dev/mem` 和 UIO 能否替代内核驱动？

- `/dev/mem` 可让特权用户映射部分物理地址，安全性和可移植性差，正式产品通常应限制使用。
- UIO 适合逻辑简单、主要在用户态处理的设备，可提供受控 MMIO 映射和中断通知。
- 涉及时钟、复位、电源管理、DMA、复杂中断、内核子系统或安全边界时，应使用正规内核驱动。

### 用户态与内核态问题的排查工具

```bash
strace -f ./application
lsof /dev/demo
cat /proc/<pid>/maps
cat /proc/<pid>/status
ls -l /dev/demo
udevadm info /dev/demo
dmesg -w
```

- `strace`：确认系统调用参数、返回值及阻塞位置。
- `lsof`：确认设备节点被哪些进程打开。
- `/proc/<pid>/maps`：查看用户进程地址映射。
- `dmesg`：查看驱动错误、oops 和访问失败。
- ftrace、tracepoint、perf：进一步分析内核调用和性能。

### 面试标准回答

> 用户态运行在低特权级，不能直接访问内核数据和硬件；内核态具有高权限，驱动负责验证用户请求并操作设备。用户程序通过系统调用进入内核，VFS 再通过 `file_operations` 中的函数指针调用具体驱动。内核不能直接解引用用户指针，应使用 `copy_from_user()`、`copy_to_user()` 等接口。阻塞 I/O 使用等待队列，事件通知通过 `poll`，大块共享数据可以使用受控的 `mmap`。同时必须区分进程上下文和中断上下文，因为只有允许睡眠的上下文才能执行可能阻塞的操作。

## 33. Linux BSP 面试速记

```text
BSP 边界：Bootloader + Kernel + DTS + Driver + Rootfs + Image + Test
启动定位：以最后一条可靠日志确定阶段
驱动定位：供电 -> 时钟/复位 -> pinctrl -> 总线 -> probe -> 用户态
驱动模型：bus 匹配 device 与 driver，匹配成功后调用 probe
MMIO：控制器寄存器访问方式，不等同于 I2C/SPI/SDIO 等协议
中断处理：上半部短小，耗时工作放 threaded IRQ 或 workqueue
DMA：CPU 地址不等于 DMA 地址，必须使用 DMA API
移除顺序：停止新请求 -> 同步异步执行 -> 停硬件 -> 释放资源
态切换：用户态通过系统调用进入内核，通常仍在当前进程上下文
用户指针：不能直接解引用，使用 copy_from_user/copy_to_user
字符设备：file_operations 把 read/write/ioctl/poll/mmap 分发给驱动
阻塞通知：等待队列负责睡眠唤醒，poll 负责报告当前事件状态
版本一致：Kernel + DTB + modules + firmware + userspace
交付闭环：可复现构建 -> 烧录 -> 验证 -> 升级 -> 回滚 -> 量产追溯
```
