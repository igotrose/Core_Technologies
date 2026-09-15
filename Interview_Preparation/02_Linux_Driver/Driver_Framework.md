# Linux Driver Framework Interview

## 1. 用户态怎么访问驱动？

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

## 2. 字符设备基本流程

现代字符设备常见流程：

```c
alloc_chrdev_region();
cdev_init();
cdev_add();
class_create();
device_create();
```

主设备号：表示一类驱动。

次设备号：表示该驱动管理的具体设备实例。

## 3. insmod 和 modprobe 区别？

`insmod`：

- 只加载指定 `.ko`
- 不处理依赖

`modprobe`：

- 根据 `/lib/modules/$(uname -r)/modules.dep` 处理依赖
- 通常需要先执行 `depmod -a`

## 4. platform driver 的 probe 什么时候调用？

内核设备模型完成 device 和 driver 匹配后调用 `probe`。

设备树平台通常通过：

```text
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

## 5. deferred probe 是什么？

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

内核稍后重试。这是板级 Bring-up 中常见现象。

## 6. I2C / SPI 驱动匹配

I2C / SPI 外设通常由总线控制器根据设备树子节点创建 device，再匹配对应 driver。

I2C 设备树示例：

```dts
&i2c2 {
    status = "okay";

    rtc@68 {
        compatible = "dallas,ds1307";
        reg = <0x68>;
    };
};
```

SPI 设备树示例：

```dts
&spi0 {
    status = "okay";

    display@0 {
        compatible = "hynetek,gc9a01-boe-1.28";
        reg = <0>;
        spi-max-frequency = <4000000>;
        reset-gpios = <&portd 9 GPIO_ACTIVE_HIGH>;
        dc-gpios = <&portd 12 GPIO_ACTIVE_HIGH>;
    };
};
```
