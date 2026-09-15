# Linux Driver Interview

Linux 驱动面试可以拆成四类：

1. [Device_Tree.md](Device_Tree.md)：设备树、pinctrl、clock、reset、interrupt、regulator。
2. [Driver_Framework.md](Driver_Framework.md)：字符设备、platform driver、I2C / SPI driver、probe/remove、模块加载。
3. [Kernel_Subsystems.md](Kernel_Subsystems.md)：GPIO、pinctrl、I2C、SPI、USB、PCIe、input、DRM、network、thermal、RTC。
4. [Debugging_Checklist.md](Debugging_Checklist.md)：板级 Bring-up 和驱动问题排查流程。

## 回答驱动类问题的通用结构

```text
驱动模型 -> 设备树资源 -> probe 初始化 -> 子系统注册 -> 用户态验证 -> 常见问题排查
```
