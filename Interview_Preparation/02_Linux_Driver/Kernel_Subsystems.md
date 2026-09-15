# Kernel Subsystems Interview

## 1. GPIO / pinctrl

常见排查：

```bash
cat /sys/kernel/debug/gpio
ls /sys/kernel/debug/pinctrl
```

重点：

- pin 是否复用到正确功能
- GPIO 是否被其他驱动占用
- GPIO 极性是否正确
- 上下拉、驱动能力是否正确

## 2. I2C

关键点：

- SCL / SDA
- 开漏输出
- 外部上拉
- 7 位地址
- ACK / NACK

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

## 3. SPI

关键点：

- SCK
- MOSI
- MISO
- CS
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

## 4. UART / RS485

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

## 5. USB

Host：板子枚举外设，例如 U 盘、USB 网卡、USB 串口。

Gadget：板子模拟成 USB 设备，例如 RNDIS、Mass Storage、ADB、USB 串口。

Type-C 额外关注：

- role switch
- vbus
- CC 控制
- HUSB311 等 Type-C 控制芯片

## 6. PCIe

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

## 7. DRM / framebuffer

项目相关：GC9A01 SPI 圆屏。

链路：

```text
LVGL 应用
  -> /dev/fb0
  -> DRM fbdev emulation
  -> DRM tiny gc9a01 driver
  -> MIPI DBI
  -> SPI0
  -> GC9A01 屏幕
```

重点：

- 分辨率
- RGB565
- line_length
- rotation
- full flush / damage rect
- backlight
