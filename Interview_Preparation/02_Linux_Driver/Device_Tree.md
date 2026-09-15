# Device Tree Interview

## 1. DTS、DTB、DTC 分别是什么？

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

## 2. compatible 的作用？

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

## 3. 常见属性怎么理解？

| 属性 | 作用 |
|---|---|
| `status` | 是否启用设备，常见 `okay` / `disabled` |
| `compatible` | 用于和驱动匹配 |
| `reg` | 描述寄存器地址或总线地址 |
| `interrupts` | 描述中断号和触发方式 |
| `clocks` | 描述时钟依赖 |
| `pinctrl` | 描述引脚复用和电气属性 |
| `reset-gpios` | 描述复位 GPIO |
| `*-supply` | 描述 regulator 供电 |

## 4. pinctrl 和 GPIO 有什么区别？

`pinctrl`：

- 决定 pin 用作 GPIO、I2C、SPI、UART、PWM 还是其他复用功能
- 配置上下拉、驱动能力等电气属性

GPIO：

- 当 pin 被配置为通用输入输出后，对高低电平进行读写

## 5. 怎么确认运行中的设备树？

```bash
ls /proc/device-tree
dtc -I fs -O dts /proc/device-tree -o /tmp/running.dts
```

这样能确认实际烧录和启动加载的 DTB 是否就是修改后的版本。

## 6. 设备树常见错误

- `compatible` 写错，驱动不匹配。
- `status` 没有 `okay`，设备不会启用。
- `pinctrl` 没配对，可能没有波形。
- `reset-gpios` 极性写反，外设可能一直被复位。
- `interrupts` 触发方式写错，可能无中断或中断风暴。
- `clock-frequency`、`spi-max-frequency`、`phy-mode`、`fixed-link` 和硬件不一致，会导致隐性问题。
