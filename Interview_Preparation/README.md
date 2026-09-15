# Interview Preparation

这个目录集中存放技术面经、笔试八股、项目追问和排查模板。

当前主线以技术问题为主，不把个人情况、薪资、离职状态放在核心复习路径里。HR 问题后续可以单独放到 `99_HR_Interview.md`。

## 推荐复习顺序

1. [00_Technical_Interview_Map.md](00_Technical_Interview_Map.md)：先看技术问题总地图，明确哪些问题高频。
2. [02_Linux_Driver/Device_Tree.md](02_Linux_Driver/Device_Tree.md)：优先复习设备树，因为你的项目几乎都绕不开 DTS。
3. [02_Linux_Driver/Driver_Framework.md](02_Linux_Driver/Driver_Framework.md)：复习驱动框架、probe、字符设备、模块加载。
4. [02_Linux_Driver/Kernel_Subsystems.md](02_Linux_Driver/Kernel_Subsystems.md)：复习 GPIO、I2C、SPI、USB、PCIe、DRM 等子系统。
5. [03_Project_QA/Project_Interview.md](03_Project_QA/Project_Interview.md)：按简历项目准备追问。
6. [04_Rootfs_System/README.md](04_Rootfs_System/README.md)：复习 Rootfs、systemd、网络和驱动自加载。
7. [01_C_CPP/C_CPP_Interview.md](01_C_CPP/C_CPP_Interview.md)：补 C/C++ 高频基础题。
8. [05_Multimedia/FFmpeg_Basic.md](05_Multimedia/FFmpeg_Basic.md)：音视频 / FFmpeg 作为边缘 AI 和视频设备加分项。
9. [06_BSP/Linux_BSP_Interview.md](06_BSP/Linux_BSP_Interview.md)：串起 Linux 从 Bootloader 到镜像交付的 BSP 全链路。
10. [06_BSP/Android_BSP_Interview.md](06_BSP/Android_BSP_Interview.md)：补 Android 启动、Treble、HAL、Binder、SELinux 和多媒体链路。

## 文件结构

```text
Interview_Preparation/
├── 00_Technical_Interview_Map.md
├── 01_C_CPP/
│   └── C_CPP_Interview.md
├── 02_Linux_Driver/
│   ├── README.md
│   ├── Device_Tree.md
│   ├── Driver_Framework.md
│   ├── Kernel_Subsystems.md
│   └── Debugging_Checklist.md
├── 03_Project_QA/
│   └── Project_Interview.md
├── 04_Rootfs_System/
│   ├── README.md
│   ├── Rootfs.md
│   ├── Systemd.md
│   └── Network.md
├── 05_Multimedia/
│   └── FFmpeg_Basic.md
├── 06_BSP/
│   ├── README.md
│   ├── Linux_BSP_Interview.md
│   └── Android_BSP_Interview.md
└── Linux_BSP_Interview.md
```

根目录的 `Linux_BSP_Interview.md` 是最早整理的、包含个人项目话术的完整大纲版；通用知识后续主要维护各子目录中的专题文件。
