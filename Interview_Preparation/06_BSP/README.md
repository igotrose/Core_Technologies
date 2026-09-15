# BSP Interview

这个目录补充 Linux BSP 与 Android BSP 的完整知识链路，重点回答“如何把一块板从能启动做到可交付”，而不是重复单个外设驱动的 API。

1. [Linux_BSP_Interview.md](Linux_BSP_Interview.md)：启动链、Bootloader、Kernel、设备树、Rootfs、板级 Bring-up、镜像、升级与量产。
2. [Android_BSP_Interview.md](Android_BSP_Interview.md)：Android 启动、分区、Treble、HAL、Binder、SELinux、显示、音频、相机、编译烧录与调试。

## BSP 问题的统一回答框架

```text
启动链 -> 硬件描述 -> 内核与驱动 -> 系统服务 -> 用户态验证 -> 镜像交付
```

遇到故障排查题时使用：

```text
现象分层 -> 找到最早异常阶段 -> 收集日志 -> 最小化验证 -> 定位根因 -> 回归与固化
```

