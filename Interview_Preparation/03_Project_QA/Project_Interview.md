# Project Interview QA

> 项目问题按“项目背景 -> 我的职责 -> 技术链路 -> 难点 -> 排查过程 -> 结果”来准备。不要只背项目描述，重点是能回答面试官往下追问的技术细节。

## 1. RK3588 多算力边缘计算一体机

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

### PCIe 算力卡不枚举，你怎么排查？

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

如果能枚举但驱动不上，重点查内核配置、模块依赖、`depmod`、固件和驱动版本。

### Debian / Ubuntu Rootfs 移植具体做了什么？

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

## 2. 算能 BM1684X / BM1688 边缘 AI 终端

### 项目一句话

基于算能 BM1684X / BM1688 原厂 SDK 做 BSP 二次开发和客户版本交付，覆盖 Kernel DTS、defconfig、U-Boot DTS、Rootfs overlay、USB 外设、4G/5G、以太网、RTC、GPIO、HDMI UI、OpenSSH、系统服务和镜像打包。

### 面试讲法

BM1684X 和 BM1688 都是边缘 AI 终端类项目，我的工作偏 BSP 产品化。重点不是算法，而是让不同客户版本的硬件外设、系统服务、网络链路和升级镜像稳定可交付。

可以重点讲四件事：

1. KSZ9563 DSA 交换机适配
2. USB / 串口 / GPIO 外设集成
3. 4G / 5G 自动拨号
4. Rootfs 与系统服务客制化

### KSZ9563 交换机怎么适配？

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

### DSA 架构下为什么 DHCP 不能随便跑在 master 口？

DSA 中 master 口是 CPU MAC 到交换芯片的承载口，用户真正面对的是 slave 口，比如 `lan1`、`lan2`，或者由 slave 口组成的 `br-lan`。

DHCP、IP 地址和业务通常应该配置在 slave 口或 bridge 上。

如果把 IP 配在 master 口，可能出现链路看起来通，但数据路径和交换芯片端口模型不一致，导致网络异常。

### 4G / 5G 模组自动拨号怎么做？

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

## 3. ClawStar 基于 BM1688 定制项目

### 项目一句话

在 BM1688 公板基础上为 ClawStar 应用平台做从零 BSP 适配，完成 USB-C / USB Gadget、RNDIS、Mass Storage、WiFi AP/STA 配网、PWM 风扇、GPIO LED、电量 ADC、GC9A01 SPI 圆屏和 Star-LLM 服务集成。

### USB Gadget RNDIS 和 Mass Storage 本质是什么？

USB Gadget 是让 Linux 设备工作在 USB device 侧，通过 configfs 动态组合功能。

RNDIS：

- 把设备模拟成 USB 网卡
- PC 侧识别为网络接口
- 可以通过 USB 访问板端服务

Mass Storage：

- 把镜像文件或块设备通过 USB 暴露成 U 盘
- PC 侧识别为存储设备

### GC9A01 SPI 圆屏怎么接入 Linux？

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

驱动成功后提供 `/dev/fb0`，应用或 LVGL 只需要 mmap framebuffer，并按 RGB565 写入。

### SPI 屏花屏怎么排查？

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

## 4. RK3588 Android 13 BSP

### 项目一句话

基于 Rockchip RK3588 Android 13 SDK 做 kernel-5.10 层适配，覆盖 MIPI LCD、MIPI-to-LVDS、GT9271 触摸、GC2093 摄像头、RS485、PL2303 USB 转串口等外设。

### MIPI 屏不亮怎么排查？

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

### 触摸不准或无响应怎么查？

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

## 5. HC16C3100 + HCRTOS 投屏显示终端

### 项目一句话

基于 HC16C3100 音视频 SoC 和 HCRTOS SDK 做投屏显示终端，支持 WiFi P2P、USB 有线同屏、MIPI 屏、LVGL UI、ADC 按键、电量检测、背光、待机、ACM8623 数字功放和旋钮编码器。

### WiFi P2P 和投屏协议是什么关系？

WiFi P2P 是连接方式，不是完整投屏协议。

Miracast 常跑在 WiFi P2P 链路上；AirPlay / AirCast / DLNA 是更上层的投屏或媒体推送能力。

### ADC 按键怎么做？

多个按键通过不同分压电阻接到同一个 ADC 通道，不同按键形成不同电压区间。

软件流程：

1. 周期读取 ADC 值
2. 根据阈值映射按键
3. 做消抖
4. 判断按下、释放、长按
5. 转成应用层按键事件

### I2C 和 I2S 在功放调试里分别做什么？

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
