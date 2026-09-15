   # Linux BSP Interview

> 基于 `简历260716.docx` 整理。目标不是泛泛八股，而是围绕简历项目，把面试官可能追问的问题整理成可复述、可扩展、可继续补充的笔面试宝典。

## 目录

- [1. 面试主线](#1-面试主线)
- [2. 项目总结与追问](#2-项目总结与追问)
- [3. Linux BSP 基础八股](#3-linux-bsp-基础八股)
- [4. 常见硬件接口](#4-常见硬件接口)
- [5. Rootfs / systemd / 网络](#5-rootfs--systemd--网络)
- [6. 排查流程模板](#6-排查流程模板)
- [7. 常用命令速查](#7-常用命令速查)
- [8. 笔试速记](#8-笔试速记)
- [9. 反向提问](#9-反向提问)

---

## 1. 面试主线

### 1.1 候选人定位

目标岗位：

- 嵌入式软件工程师
- Linux BSP 工程师
- Android BSP 工程师
- 板级 Bring-up / 驱动适配工程师

核心卖点：

- 能看原理图
- 能改设备树
- 能读 Linux 内核外设驱动源码
- 能调 PCIe / USB / I2C / SPI / UART / 网口 / PWM / RTC 等外设
- 能做 Debian / Ubuntu Rootfs 客制化
- 能集成 systemd 服务、网络脚本、驱动自加载
- 能输出可烧录、可交付、可复现的系统镜像

边界要说清：

- 不主打算法开发
- 不主打复杂上层应用业务
- 强项是底层 BSP、外设链路、系统服务和产品化交付

### 1.2 60 秒自我介绍

我叫邱培钦，目前在中芯智能做嵌入式软件工程师，主要方向是 Linux / Android BSP、板级调试和驱动适配。

工作中接触比较多的是 Rockchip 和 Sophgo 平台，包括 RK3588、RK3566、RK3288、BM1684X、BM1688 等。我的工作内容主要包括设备树和内核配置调整，PCIe、USB、I2C、SPI、UART、网口等外设 Bring-up，Rootfs 定制，systemd 服务集成，4G/5G 和 WiFi 网络链路调试，以及客户版本镜像交付。

最近做得比较完整的是 RK3588 多算力边缘计算一体机和 BM1688 ClawStar 定制项目。前者偏 PCIe 算力卡集成和 Linux 系统移植，后者偏 USB Gadget、WiFi 配网、SPI 圆屏、ADC、LED、风扇和系统服务集成。

### 1.3 项目优先级

| 优先级 | 项目 | 面试价值 | 重点讲法 |
|---|---|---|---|
| 1 | RK3588 多算力边缘计算一体机 | 最贴 Linux BSP / PCIe / Rootfs | 主控 Bring-up + 算力卡集成 + 系统交付 |
| 2 | BM1684X / BM1688 边缘 AI 终端 | 量产和客户交付价值高 | BSP 产品化 + 外设 + 网络 + systemd |
| 3 | ClawStar BM1688 定制 | 链路完整，能讲深 | USB Gadget + WiFi 配网 + SPI 屏 + Star-LLM |
| 4 | RK3588 Android 13 BSP | 补 Android BSP | 显示、触摸、摄像头、串口 |
| 5 | HC16C3100 + HCRTOS | 补 RTOS 和外设基础 | 显示、投屏、输入、电源、音频 |

---

## 2. 项目总结与追问

## 2.1 RK3588 多算力边缘计算一体机

时间：`2026.05 - 2026.07`

### 项目一句话

基于 RK3588 做 Linux BSP 适配和系统移植，集成 BM1684X PCIe 算力模块、M50 算力卡、4G/5G、USB、以太网、音频、PWM 风扇等外设，运行 Debian 11 / Ubuntu 22.04，主要承担内核、设备树、Rootfs、驱动集成和镜像交付。

### 面试讲法

这个项目可以按三层讲：

1. RK3588 主控 Bring-up：PCIe、USB、网口、风扇等外设。
2. 算力卡集成：PCIe 链路训练、枚举、复位、驱动加载。
3. 系统交付：Debian / Ubuntu Rootfs、内核模块、deb 包、开机服务、镜像可复现。

注意边界：

> 我不负责算法模型，主要负责底层 BSP 和系统环境，让上层应用能稳定看到算力卡、网络和外设。

### 高频追问

#### PCIe 算力卡不枚举，你怎么排查？

先看硬件链路：

- 算力卡供电是否正常
- `PERST#` 复位时序是否正确
- PCIe 参考时钟是否存在
- lane 数和插卡方向是否正确
- 主控和算力卡之间是否有电平、连接、焊接问题

再看设备树：

- PCIe controller 是否 `status = "okay"`
- `phys` / `phy-names` 是否正确
- `reset-gpios` / `vpcie3v3-supply` / clock 是否配置
- lane、模式、regulator 是否正确

系统侧验证：

```bash
dmesg | grep -i pcie
lspci -vvv
ls /sys/bus/pci/devices
```

如果 link 不起来，重点查 LTSSM、时钟、复位时序、ASPM。

如果能枚举但驱动不上，重点查：

- 内核配置
- `.ko` 是否存在
- `depmod` 是否执行
- `modprobe` 是否能加载
- 固件和驱动版本是否匹配

#### Debian / Ubuntu Rootfs 移植具体做了什么？

主要是把原厂 SDK 的内核、模块和用户态环境对齐：

- 构建 Rootfs
- 放入 `/lib/modules/$(uname -r)`
- 补齐 `modules.order`、`modules.builtin`
- 执行 `depmod -a`
- 集成 `linux-headers`
- 集成第三方驱动 deb
- 配置 systemd 自启动
- 配置网络、DNS、挂载、首次启动脚本
- 最后打包成可烧录镜像

#### 为什么第三方驱动经常需要 linux headers？

外部内核模块编译需要和当前运行内核一致的：

- Kbuild
- 内核配置
- Module.symvers
- 头文件
- 符号版本信息

headers 不匹配时可能编译失败，或者能编译但符号版本不一致，导致 `insmod` / `modprobe` 失败。

---

## 2.2 算能 BM1684X / BM1688 边缘 AI 终端

时间：`2025.06 - 2026.07`

### 项目一句话

基于算能 BM1684X / BM1688 原厂 SDK 做 BSP 二次开发和客户版本交付，覆盖 Kernel DTS、defconfig、U-Boot DTS、Rootfs overlay、USB 外设、4G/5G、以太网、RTC、GPIO、HDMI UI、OpenSSH、系统服务和镜像打包。

### 面试讲法

BM1684X 和 BM1688 都是边缘 AI 终端类项目，我的工作偏 BSP 产品化。重点不是算法，而是让不同客户版本的硬件外设、系统服务、网络链路和升级镜像稳定可交付。

可以重点讲四件事：

1. KSZ9563 DSA 交换机适配
2. USB / 串口 / GPIO 外设集成
3. 4G / 5G 自动拨号
4. Rootfs 与系统服务客制化

### 高频追问

#### KSZ9563 交换机怎么适配？

先确认硬件访问方式。

KSZ9563 如果要访问完整寄存器，I2C / SPI 更合适，MDIO 主要访问 PHY 寄存器。

软件上：

- 设备树挂 `i2c-gpio`
- 交换机节点 `compatible = "microchip,ksz9563"`
- 配置 `reset-gpios`
- 配置 `interrupts`
- 配置 `ports`
- 配置 CPU port
- 配置 `fixed-link`
- 配置 `phy-mode = "rgmii-id"`
- 内核打开 DSA 和 Microchip KSZ 驱动

验证：

```bash
dmesg | grep -E "ksz|dsa|Link is"
ip link show
bridge link
bridge fdb show
ethtool -S lan1
tcpdump -i lan1 -e -n
```

#### DSA 架构下为什么 DHCP 不能随便跑在 master 口？

DSA 中 master 口是 CPU MAC 到交换芯片的承载口，用户真正面对的是 slave 口，比如 `lan1`、`lan2`，或者由 slave 口组成的 `br-lan`。

DHCP、IP 地址和业务通常应该配置在 slave 口或 bridge 上。

如果把 IP 配在 master 口，可能出现链路看起来通，但数据路径和交换芯片端口模型不一致，导致网络异常。

#### 4G / 5G 模组自动拨号怎么做？

整体流程：

1. 上电后先复位模组
2. 等待 USB 枚举
3. 根据 VID/PID、网卡驱动和控制设备判断模组类型
4. QMI 模组走 `qmi_wwan`、`wwan0`、`/dev/cdc-wdm0`
5. NCM 模组走 `cdc_ncm` 网卡
6. 使用 `quectel-CM` 或 `qmicli` 拉起数据链路
7. DHCP 获取 IP
8. 配置默认路由和 DNS
9. systemd 做开机启动和掉线重连

常用检查：

```bash
lsusb
dmesg -w
ip link
ls /dev/cdc-wdm*
ls /dev/ttyUSB*
systemctl status quectel-*.service
journalctl -u quectel-*.service -b
```

#### OpenSSH 客制化的风险点是什么？

风险主要在：

- 动态库路径
- 旧 ssh 服务冲突
- host key
- `sshd_config`
- 端口
- systemd 服务
- 防火墙

验证顺序：

```bash
ldd /usr/local/openssh-10.2p1/sbin/sshd
/usr/local/openssh-10.2p1/sbin/sshd -t -f /usr/local/openssh-10.2p1/etc/sshd_config
/usr/local/openssh-10.2p1/sbin/sshd -D -e -f /usr/local/openssh-10.2p1/etc/sshd_config
systemctl status openssh-prebuilt.service
ss -lntp | grep ssh
ssh -V
```

---

## 2.3 ClawStar 基于 BM1688 定制项目

时间：`2026.05 - 2026.07`

### 项目一句话

在 BM1688 公板基础上为 ClawStar 应用平台做从零 BSP 适配，完成 USB-C / USB Gadget、RNDIS、Mass Storage、WiFi AP/STA 配网、PWM 风扇、GPIO LED、电量 ADC、GC9A01 SPI 圆屏和 Star-LLM 服务集成。

### 面试讲法

这个项目最适合讲完整系统链路：

- 硬件侧：Type-C、SPI 屏、LED、ADC、风扇
- 系统侧：USB Gadget、WiFi 配网、NetworkManager、hostapd、dnsmasq、systemd
- 应用侧：Star-LLM 开机服务和 USB 网络访问

我的价值在于把外设、网络、系统服务和应用运行环境串成可开机自恢复的产品状态。

### 高频追问

#### USB Gadget RNDIS 和 Mass Storage 本质是什么？

USB Gadget 是让 Linux 设备工作在 USB device 侧，通过 configfs 动态组合功能。

RNDIS：

- 把设备模拟成 USB 网卡
- PC 侧识别为网络接口
- 可以通过 USB 访问板端服务

Mass Storage：

- 把镜像文件或块设备通过 USB 暴露成 U 盘
- PC 侧识别为存储设备

核心步骤：

```bash
mount none /tmp/usb -t configfs
cd /tmp/usb/usb_gadget
mkdir cvitek
cd cvitek

echo 0x3346 > idVendor
echo 0x1009 > idProduct

mkdir configs/c.1
mkdir functions/rndis.usb0
ln -s functions/rndis.usb0 configs/c.1
echo 39010000.usb > UDC
```

#### GC9A01 SPI 圆屏怎么接入 Linux？

驱动层：

- DRM tiny
- MIPI DBI
- SPI
- fbdev emulation

设备树配置：

- SPI 控制器
- CS
- reset GPIO
- DC GPIO
- backlight GPIO
- rotation

内核配置：

```bash
CONFIG_BACKLIGHT_CLASS_DEVICE=y
CONFIG_DRM_MIPI_DBI=y
CONFIG_TINYDRM_GC9A01=y
CONFIG_DRM_FBDEV_EMULATION=y
```

驱动成功后提供：

```bash
/dev/fb0
```

应用或 LVGL 只需要 mmap framebuffer，并按 RGB565 写入。

#### SPI 屏花屏怎么排查？

先查硬件：

- SPI 线是否接对
- `DC/RS` 是否接对
- `CS` 极性是否正确
- `RST` 时序是否正确
- 背光是否打开

再查软件：

- SPI mode
- SPI 频率
- CS 控制方式
- 初始化寄存器
- 像素格式 `0x3A`
- MADCTL 方向
- RGB / BGR
- 是否局部刷新残留

如果 framebuffer 只刷一半或有残留，重点看：

- damage rect
- 是否需要全屏 flush
- `line_length`
- RGB565 格式是否一致

---

## 2.4 RK3588 Android 13 BSP

时间：`2025.11 - 2025.12`

### 项目一句话

基于 Rockchip RK3588 Android 13 SDK 做 kernel-5.10 层适配，覆盖 MIPI LCD、MIPI-to-LVDS、GT9271 触摸、GC2093 摄像头、RS485、PL2303 USB 转串口等外设。

### 高频追问

#### MIPI 屏不亮怎么排查？

硬件：

- 供电
- reset
- enable
- 背光
- lane 连接
- 时钟

设备树：

- panel compatible
- lane 数
- timing
- init command
- reset GPIO
- backlight
- power supply

系统：

```bash
dmesg | grep -i panel
dmesg | grep -i drm
ls /sys/class/backlight
cat /sys/kernel/debug/gpio
```

#### 触摸不准或无响应怎么查？

先确认 I2C：

```bash
i2cdetect -r -y <bus>
dmesg | grep -i goodix
getevent
```

重点检查：

- reset GPIO
- interrupt GPIO
- pinctrl
- compatible
- 驱动是否 probe
- input 节点是否生成
- x/y 是否交换
- x/y 是否反向
- 分辨率和旋转是否一致

#### Android BSP 和 Linux BSP 怎么区分讲？

Linux BSP 重点：

- kernel
- device tree
- rootfs
- systemd
- 网络
- 模块加载

Android BSP 除了这些，还要补充：

- boot / vendor / system 镜像
- init rc
- HAL
- 权限
- SELinux
- logcat
- getevent
- dumpsys

---

## 2.5 RK3566 / RK3288 考务设备维护

时间：`2025.04 - 2025.06`

### 项目一句话

维护考务一体机和考务安检棒，涉及 GPIO、pinctrl、I2C、UART、USB、RTC、显示、电源、触摸、摄像头链路，以及与代理商和模组厂协作解决预览绿屏、模糊等问题。

### 高频追问

#### 摄像头绿屏或模糊可能是什么原因？

绿屏可能来自：

- sensor 输出格式
- RAW / YUV 格式不匹配
- MIPI lane 配置
- ISP 参数
- 驱动格式协商
- 应用预览格式不匹配

模糊可能来自：

- 模组焦距
- 分辨率配置
- ISP tuning
- 曝光 / 对焦参数
- 应用选择了低分辨率流

排查路径：

1. 确认硬件连接和供电
2. 确认 sensor 是否枚举
3. 看 dmesg
4. 看 camera HAL log
5. 查 media graph
6. 确认实际输出格式和分辨率

#### 维护项目怎么体现价值？

维护项目的价值不是写了多少新代码，而是能快速定位量产问题，把硬件、驱动、系统、应用和供应商责任边界分清，给出可验证的修改和回归方法。

---

## 2.6 HC16C3100 + HCRTOS 投屏显示终端

时间：`2025.01 - 2025.03`

### 项目一句话

基于 HC16C3100 音视频 SoC 和 HCRTOS SDK 做投屏显示终端，支持 WiFi P2P、USB 有线同屏、MIPI 屏、LVGL UI、ADC 按键、电量检测、背光、待机、ACM8623 数字功放和旋钮编码器。

### 面试讲法

这是一个 RTOS 音视频终端项目，适合体现基础外设和产品闭环能力。

可以按五条链路讲：

1. 显示：MIPI 屏、分辨率、旋转、镜像、LVGL、LOGO
2. 投屏：WiFi P2P、Miracast、AirCast、DLNA、USB Mirror
3. 输入：ADC 按键、旋钮编码器
4. 电源：背光、软开关、待机、电量检测
5. 音频：I2C 配功放、I2S 传音频

### 高频追问

#### WiFi P2P 和投屏协议是什么关系？

WiFi P2P 是连接方式，不是完整投屏协议。

Miracast 常跑在 WiFi P2P 链路上；AirPlay / AirCast / DLNA 是更上层的投屏或媒体推送能力。

#### ADC 按键怎么做？

多个按键通过不同分压电阻接到同一个 ADC 通道，不同按键形成不同电压区间。

软件流程：

1. 周期读取 ADC 值
2. 根据阈值映射按键
3. 做消抖
4. 判断按下、释放、长按
5. 转成应用层按键事件

#### I2C 和 I2S 在功放调试里分别做什么？

I2C：

- 配置功放寄存器
- 音量
- 静音
- 工作模式
- 退出关断

I2S：

- 传输真正的数字音频数据
- 关注 BCLK、LRCLK、DATA、MCLK、采样率、位宽、主从模式

没有声音时要同时查：

- 供电
- I2C 地址
- 寄存器配置
- I2S 时钟
- 音频路由
- 静音状态
- 应用层音量

---

## 3. Linux BSP 基础八股

## 3.1 C 语言

### 指针和数组有什么区别？

数组名在多数表达式中会退化为首元素指针，但数组本身有完整对象大小。

```c
int a[10];
int *p = a;

sizeof(a); // 40，假设 int 4 字节
sizeof(p); // 4 或 8，取决于平台指针宽度
```

数组不能整体赋值，指针可以重新指向其他地址。

### static 有哪些用法？

局部变量：

- 延长生命周期到整个程序运行期
- 作用域仍然在函数内部

全局变量 / 函数：

- 限制链接属性
- 只在当前 `.c` 文件可见
- 减少命名冲突

### volatile 为什么重要？

`volatile` 告诉编译器变量可能被当前执行流之外的因素修改，不能随意优化读写。

常见场景：

- 寄存器映射
- 中断共享变量
- 多线程状态标志
- DMA 状态标志

注意：

> volatile 不等于原子操作，也不保证线程安全。

### struct 对齐怎么回答？

结构体成员按各自对齐要求放置，整体大小通常按最大成员对齐值补齐。

目的：

- 提高 CPU 访问效率
- 避免非对齐访问异常或性能下降

嵌入式注意：

- 硬件寄存器结构体
- 协议包
- 文件格式

这些场景要谨慎使用 `packed`，因为可能引入非对齐访问风险。

### memcpy 和 memmove 区别？

`memcpy` 假设源和目的内存不重叠，重叠时行为未定义。

`memmove` 能处理重叠，会根据地址关系选择从前往后或从后往前拷贝。

### 大小端是什么？

大端：

- 高字节放低地址

小端：

- 低字节放低地址

网络字节序通常是大端，ARM/Linux 常见小端。

处理寄存器、网络包、二进制协议时必须明确端序。

---

## 3.2 Linux 驱动模型

### 用户态怎么访问驱动？

用户态通常通过 `/dev` 节点进行：

- `open`
- `read`
- `write`
- `ioctl`
- `mmap`
- `poll`

内核侧通过 `file_operations` 对应实现。

驱动运行在内核态，用户态数据需要：

```c
copy_from_user();
copy_to_user();
```

### insmod 和 modprobe 区别？

`insmod`：

- 只加载指定 `.ko`
- 不处理依赖

`modprobe`：

- 根据 `/lib/modules/$(uname -r)/modules.dep` 处理依赖
- 通常需要先执行 `depmod -a`

### 主设备号和次设备号是什么？

主设备号：

- 表示一类驱动

次设备号：

- 表示该驱动管理的具体设备实例

现代字符设备常见流程：

```c
alloc_chrdev_region();
cdev_init();
cdev_add();
class_create();
device_create();
```

### platform driver 的 probe 什么时候调用？

内核设备模型完成 device 和 driver 匹配后调用 `probe`。

设备树平台通常通过：

```c
compatible <-> of_match_table
```

匹配成功后进入 `probe`。

`probe` 中常做：

- 获取寄存器资源
- 获取 GPIO
- 获取 IRQ
- 获取 clock
- 获取 regulator
- 初始化硬件
- 注册子系统对象

### deferred probe 是什么？

某个驱动 probe 时依赖的资源还没准备好，比如：

- regulator
- clock
- GPIO controller
- PHY
- pinctrl

驱动返回：

```c
-EPROBE_DEFER
```

内核稍后重试。

这是板级 Bring-up 中常见现象。

---

## 3.3 设备树

### DTS、DTB、DTC 分别是什么？

| 名称 | 含义 |
|---|---|
| DTS | Device Tree Source，设备树源码 |
| DTB | Device Tree Blob，编译后的二进制设备树 |
| DTC | Device Tree Compiler，设备树编译器 |

编译示例：

```bash
make ARCH=arm64 dtbs
make ARCH=arm64 xxx.dtb
```

### compatible 的作用？

`compatible` 用于设备和驱动匹配。

设备树：

```dts
rtc@68 {
    compatible = "dallas,ds1307";
    reg = <0x68>;
};
```

驱动：

```c
static const struct of_device_id xxx_of_match[] = {
    { .compatible = "dallas,ds1307" },
    {}
};
```

匹配成功后驱动 `probe` 被调用。

### reg、interrupts、clocks、pinctrl 怎么理解？

| 属性 | 作用 |
|---|---|
| `reg` | 描述寄存器地址或总线地址 |
| `interrupts` | 描述中断号和触发方式 |
| `clocks` | 描述时钟依赖 |
| `pinctrl` | 描述引脚复用和电气属性 |
| `reset-gpios` | 描述复位 GPIO |
| `status` | 是否启用设备 |

### pinctrl 和 GPIO 有什么区别？

`pinctrl`：

- 决定 pin 用作 GPIO、I2C、SPI、UART、PWM 还是其他复用功能
- 配置上下拉、驱动能力等电气属性

GPIO：

- 当 pin 被配置为通用输入输出后，对高低电平进行读写

### 怎么确认运行中的设备树？

```bash
ls /proc/device-tree
dtc -I fs -O dts /proc/device-tree -o /tmp/running.dts
```

这样能确认实际烧录和启动加载的 DTB 是否就是修改后的版本。

---

## 4. 常见硬件接口

## 4.1 I2C

关键点：

- 两线：SCL / SDA
- 同步半双工
- 开漏输出
- 外部上拉
- 7 位地址左移 1 位，最低位表示读写

读寄存器典型流程：

1. start
2. 发送设备地址 + write
3. 发送寄存器地址
4. repeated start
5. 发送设备地址 + read
6. 读取数据
7. stop

排查命令：

```bash
i2cdetect -l
i2cdetect -r -y 2
i2cget -y -f 2 0x68 0x00
i2cset -y -f 2 0x68 0x00 0x12
i2cdump -f -y 2 0x68 b
```

常见问题：

- 没有上拉
- 地址写错
- 7 位地址和 8 位地址混淆
- pinctrl 没配
- 电平不匹配
- 被内核驱动占用，`i2cdetect` 显示 `UU`

## 4.2 SPI

关键点：

- SCK
- MOSI
- MISO
- CS
- 全双工
- mode 0 / 1 / 2 / 3
- CPOL / CPHA
- CS 极性
- 频率

屏幕花屏常见原因：

- SPI mode 错
- CS 极性错
- 频率过高
- DC/RS 线错
- reset 时序错
- RGB565 / RGB888 不一致
- RGB / BGR 顺序不一致

## 4.3 UART / RS485

UART 参数：

- 波特率
- 数据位
- 校验位
- 停止位

RS485：

- 差分
- 半双工
- 需要 DE/RE 方向控制

排查：

- TX/RX 是否交叉
- GND 是否共地
- 波特率是否一致
- 电平是否匹配
- RS485 方向 GPIO 是否正确

## 4.4 I2S

常见信号：

- BCLK
- LRCLK
- DATA
- MCLK

重点：

- 主从模式
- 采样率
- 位宽
- 左右声道格式
- 音频路由

功放调试时：

- I2C 配寄存器
- I2S 传音频

## 4.5 USB

Host：

- 板子枚举外设
- 例如 U 盘、USB 网卡、USB 串口

Gadget：

- 板子模拟成 USB 设备
- 例如 RNDIS、Mass Storage、ADB、USB 串口

Type-C 额外关注：

- role switch
- vbus
- CC 控制
- HUSB311 等 Type-C 控制芯片

## 4.6 PCIe

排查关键词：

- 供电
- `PERST#`
- `REFCLK`
- lane
- PHY
- LTSSM
- link speed
- link width
- ASPM
- MSI
- 驱动绑定

命令：

```bash
dmesg | grep -i pcie
lspci
lspci -vvv
setpci
ls /sys/bus/pci/devices
```

---

## 5. Rootfs / systemd / 网络

## 5.1 Rootfs 移植核心

Rootfs 移植核心是让用户态、内核模块、驱动、服务和镜像打包匹配。

重点内容：

- 架构和 libc 匹配
- `/lib/modules/$(uname -r)`
- firmware
- udev
- systemd
- 网络
- 挂载
- 权限
- 启动脚本
- 软件源
- deb 包
- overlay

## 5.2 systemd 服务排查

先看状态：

```bash
systemctl status xxx.service
```

再看日志：

```bash
journalctl -u xxx.service -b
journalctl -u xxx.service -b -f
```

常见问题：

- `ExecStart` 路径不对
- 脚本没有执行权限
- 工作目录不对
- 环境变量缺失
- 依赖顺序不对
- 需要网络但网络未 ready
- 服务类型 `simple` / `oneshot` / `forking` 选错

## 5.3 netplan / NetworkManager / systemd-networkd

`netplan`：

- 配置生成层
- 后端可以是 NetworkManager 或 systemd-networkd

`NetworkManager`：

- 适合 WiFi、热点、动态网络、桌面/复杂网络

`systemd-networkd`：

- 适合固定网络、嵌入式简单网络、服务端网络

## 5.4 DHCP 成功但不能上网怎么查？

```bash
ip addr
ip route
cat /etc/resolv.conf
ping <gateway>
ping 8.8.8.8
ping www.baidu.com
tcpdump -i <iface> -n
```

判断：

- 能 ping 网关：二层基本 OK
- 能 ping 公网 IP：路由 OK
- 不能解析域名：DNS 问题
- DHCP 没拿到 IP：抓 DHCP 包

## 5.5 驱动自动加载怎么做？

方式：

- 放入 `/lib/modules/$(uname -r)`
- 执行 `depmod -a`
- 使用 `modprobe`
- `/etc/modules-load.d/*.conf`
- udev 规则
- systemd service

外部驱动要确保：

- `vermagic` 匹配
- 符号依赖匹配
- headers 匹配
- Module.symvers 匹配

---

## 6. 排查流程模板

## 6.1 通用外设不工作

1. 硬件确认
   - 供电
   - 电平
   - 时钟
   - 复位
   - 连接方向
   - 原理图和实际焊接

2. 设备树确认
   - `status`
   - `compatible`
   - `reg`
   - `pinctrl`
   - GPIO
   - clock
   - reset
   - interrupt
   - phy
   - power

3. 驱动确认
   - defconfig 是否打开
   - `.ko` 是否存在
   - probe 是否调用
   - 是否 deferred probe
   - 是否缺依赖

4. 用户态确认
   - 设备节点
   - 权限
   - systemd 服务
   - 应用参数
   - 网络配置
   - HAL 配置

5. 验证闭环
   - 用最小命令或测试程序证明链路是否正常
   - 再回到业务应用

## 6.2 回答不会的问题

模板：

> 这个点我没有完整负责过，但我会按硬件链路、设备树资源、驱动 probe、用户态验证四层去查。比如先确认供电、时钟、复位，再看 DTS 的 compatible、pinctrl、interrupt 和 clock，然后看 dmesg 是否 probe，最后用最小工具验证设备节点和数据链路。

---

## 7. 常用命令速查

| 方向 | 命令 | 用途 |
|---|---|---|
| 内核日志 | `dmesg -w` | 看 probe、报错、deferred probe、驱动绑定 |
| systemd 日志 | `journalctl -u xxx -b` | 看服务启动失败原因 |
| 模块 | `lsmod` | 查看模块是否加载 |
| 模块信息 | `modinfo xxx.ko` | 查看 vermagic、依赖、描述 |
| 加载模块 | `modprobe xxx` | 按依赖加载模块 |
| 依赖生成 | `depmod -a` | 生成 modules.dep |
| 设备树 | `ls /proc/device-tree` | 查看运行设备树 |
| 反编译运行 DTB | `dtc -I fs -O dts /proc/device-tree -o running.dts` | 确认实际设备树 |
| GPIO | `cat /sys/kernel/debug/gpio` | 查看 GPIO 占用和状态 |
| I2C 总线 | `i2cdetect -l` | 查看 I2C bus |
| I2C 扫描 | `i2cdetect -r -y N` | 扫描设备地址 |
| USB | `lsusb` | 查看 USB 枚举 |
| UDC | `ls /sys/class/udc` | 查看 USB Gadget 控制器 |
| PCIe | `lspci -vvv` | 查看 PCIe 设备和链路 |
| 网络地址 | `ip addr` | 查看 IP |
| 路由 | `ip route` | 查看默认路由 |
| 网口状态 | `ethtool eth0` | 查看 speed、duplex、carrier |
| 抓包 | `tcpdump -i eth0 -n -e` | 看 DHCP、ARP、ICMP |
| Android 日志 | `logcat` | 看 Android 用户态日志 |
| Android 输入 | `getevent` | 看 input 事件 |

---

## 8. 笔试速记

## 8.1 C 语言易错点

- `sizeof(array)` 和 `sizeof(pointer)` 不同。
- 函数参数里的数组形参会退化为指针。
- `volatile` 不保证原子性。
- 中断上下文不能睡眠。
- 内核态不能直接解引用用户态指针。
- 清零位用 `reg &= ~mask`。
- 置位用 `reg |= mask`。
- 更新字段用 `reg = (reg & ~mask) | value`。

## 8.2 设备树易错点

- `compatible` 写错会导致驱动不匹配。
- `status` 没有 `okay`，设备不会启用。
- `pinctrl` 没配对，可能完全没有波形。
- `reset-gpios` 极性写反，外设可能一直被复位。
- `interrupts` 触发方式写错，可能无中断或中断风暴。
- `clock-frequency`、`spi-max-frequency`、`phy-mode`、`fixed-link` 和硬件不一致，会导致隐性问题。

## 8.3 systemd 易错点

- 服务路径用绝对路径。
- 脚本要有执行权限。
- 需要网络时区分 `network.target` 和 `network-online.target`。
- `Type=simple`、`oneshot`、`forking` 要和程序行为匹配。
- 环境变量不要只依赖交互 shell。
- 失败时先看 `journalctl -u 服务名 -b`。

---

## 9. 反向提问

可以问面试官：

- 这个岗位更偏 BSP Bring-up、驱动开发，还是后期客户问题维护？
- 主要平台是 Rockchip、NXP、全志、MTK、Qualcomm 还是自研 SoC？
- 内核版本和 Android / Linux 版本大概是什么？
- 团队里硬件、驱动、系统、应用的职责边界怎么划分？
- 版本交付是基于原厂 SDK 二次开发，还是维护主线内核 / Yocto / Buildroot？
- 项目中最常见的现场问题是外设稳定性、启动速度、网络、功耗，还是量产测试？

---

## 10. 最后复习清单

- [ ] 能用 60 秒讲清自己定位。
- [ ] 每个项目能讲：项目做什么、你负责什么、最难的问题、怎么排查、最后结果。
- [ ] 设备树能讲：`compatible`、`pinctrl`、`reg`、`interrupt`、`clock`、`reset`、`status`。
- [ ] 驱动能讲：`probe`、`file_operations`、模块加载、`copy_from_user`、platform / I2C / SPI 匹配。
- [ ] Rootfs 能讲：`/lib/modules`、`depmod`、systemd、网络配置和镜像打包。
- [ ] 网络能讲：DSA、QMI / NCM、RNDIS、DHCP、路由、DNS、tcpdump。

