# Technical Interview Map

> 这份文档只做技术面经总地图，用来决定复习顺序和定位高频追问。具体答案放到各子目录文件里维护。

## 1. 高频技术问题分类

### C / C++

- 指针和数组
- `static` / `const` / `volatile`
- struct 对齐
- 内存管理
- 链表
- 位操作
- 大小端
- 编译链接
- Makefile

### Linux 驱动

- 字符设备
- platform driver
- `probe` / `remove`
- 设备号 / `cdev` / `class` / `device`
- `file_operations`
- `ioctl` / `mmap` / `poll`
- `copy_from_user` / `copy_to_user`
- `insmod` / `modprobe` / `depmod`

### 设备树

- DTS / DTB / DTC
- `compatible`
- `status`
- `reg`
- `interrupts`
- `pinctrl`
- `clocks`
- `reset-gpios`
- `regulator`
- `aliases` / `chosen`
- 如何确认运行中的设备树

### Linux 子系统

- GPIO / pinctrl
- I2C
- SPI
- UART / RS485
- USB Host / Gadget
- PCIe
- input
- DRM / framebuffer
- RTC
- thermal / pwm-fan
- network / DSA

### Rootfs / 系统

- Debian / Ubuntu Rootfs
- `/lib/modules`
- `depmod`
- systemd service
- udev
- netplan
- NetworkManager
- systemd-networkd
- DHCP / route / DNS

### Linux BSP

- BootROM / SPL / U-Boot / Kernel / init 启动链
- bootargs / bootcmd / Kernel / DTB / Rootfs 配套关系
- defconfig / Kconfig / 模块与内建驱动
- initramfs、分区表、镜像打包和烧录
- 板级 Bring-up 顺序
- A/B 升级、回滚、可复现构建和量产测试

### Android BSP

- Android init / zygote / system_server 启动链
- boot / vendor_boot / dtbo / vbmeta / super 分区
- Treble / VINTF / HAL / AIDL / HIDL / Binder
- property / ueventd / SELinux
- SurfaceFlinger / AudioFlinger / CameraService
- AVB / Dynamic Partitions / A/B OTA / GKI
- CTS / VTS 与 userdebug / user 差异

### 项目追问

- RK3588 PCIe 算力卡不枚举怎么查
- BM1688 KSZ9563 交换机怎么适配
- USB Gadget RNDIS / MSC 怎么做
- GC9A01 SPI 屏花屏怎么查
- 4G/5G 模组拨号怎么做
- MIPI LCD 不亮怎么查
- 触摸无响应怎么查

## 2. 推荐复习优先级

### 第一优先级：设备树

你的简历项目里，PCIe、USB、I2C、SPI、屏幕、触摸、摄像头、RTC、风扇、交换机都绕不开 DTS。

先把这些问题讲顺：

- 设备树是做什么的？
- `compatible` 怎么匹配驱动？
- `pinctrl` 和 GPIO 区别？
- `reg`、`interrupts`、`clocks`、`reset-gpios` 怎么理解？
- 如何确认系统实际加载的设备树？

### 第二优先级：驱动框架

重点掌握：

- platform driver 匹配和 probe 流程
- 字符设备和 `file_operations`
- I2C / SPI driver 匹配流程
- 模块加载、依赖和 `depmod`
- 用户态和内核态数据交互

### 第三优先级：项目追问

项目必须能讲出：

```text
项目背景 -> 我的职责 -> 技术链路 -> 难点 -> 排查过程 -> 结果
```

优先准备：

1. RK3588 多算力边缘计算一体机
2. BM1684X / BM1688 边缘 AI 终端
3. ClawStar BM1688 定制项目

### 第四优先级：Rootfs / systemd / 网络

因为你的简历里有 Rootfs、systemd、4G/5G、WiFi 配网、客户镜像交付，这部分会被问到。

重点掌握：

- `/lib/modules/$(uname -r)` 和 `depmod`
- systemd service 排查
- netplan / NetworkManager / systemd-networkd
- DHCP、route、DNS、tcpdump

### 第五优先级：C / C++ 基础

C 语言是笔试和基础面的底线，不需要比算法岗深，但高频题必须稳。

### 第六优先级：BSP 全链路

单个驱动问题讲顺后，用下面两份文档建立系统视角：

- [06_BSP/Linux_BSP_Interview.md](06_BSP/Linux_BSP_Interview.md)：重点掌握启动阶段定位、板级 Bring-up、镜像和升级。
- [06_BSP/Android_BSP_Interview.md](06_BSP/Android_BSP_Interview.md)：重点掌握 Android 分层、HAL/Framework 接口、安全与兼容性。

## 3. 技术回答模板

### 概念题

```text
定义 -> 工作流程 -> 项目中怎么用 -> 常见问题 -> 排查方法
```

### 排查题

```text
硬件 -> 设备树 -> 驱动 -> 用户态 -> 最小验证 -> 业务验证
```

### 项目题

```text
项目背景 -> 我负责什么 -> 核心链路 -> 难点 -> 排查过程 -> 结果 -> 复盘
```
