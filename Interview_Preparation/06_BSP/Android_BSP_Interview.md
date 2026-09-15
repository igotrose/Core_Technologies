# Android BSP Interview

> 目标：在 Linux 内核基础上，讲清 Android 从启动到 Framework 的分层、Treble/HAL/Binder/SELinux，以及显示、音频、相机等典型链路。

## 1. Android BSP 和 Linux BSP 有什么区别？

两者都包含 Bootloader、Kernel、设备树和底层驱动，但 Android BSP 还需要对接 Android 平台约束：

- Android 分区、启动镜像和 Verified Boot
- init `.rc`、property 和 Android 服务
- HAL、Binder、AIDL/HIDL 与 Treble
- SELinux、权限、VINTF 和兼容性要求
- SurfaceFlinger、AudioFlinger、CameraService 等框架链路
- CTS、VTS、GTS 等兼容性测试

Linux BSP 常以标准子系统接口和发行版 Rootfs 为交付中心；Android BSP 更强调 vendor 与 system 的稳定接口及整机兼容性。

## 2. Android 从上电到 Launcher 的启动流程

```text
BootROM -> Bootloader -> Kernel -> first-stage init -> second-stage init
-> servicemanager / hwservicemanager -> zygote -> system_server
-> ActivityManager -> SystemUI / Launcher
```

关键点：

- Bootloader 校验并加载 boot/vendor_boot 等镜像。
- Kernel 挂载初始根文件系统并启动 `/init`。
- first-stage init 完成早期挂载和 SELinux 准备。
- second-stage init 解析 rc，启动 native daemon 和 zygote。
- zygote 预加载 Java 类和资源，fork system_server 与应用进程。
- system_server 启动 AMS、PMS、WMS 等核心系统服务。

## 3. Android 常见分区及作用

| 分区 | 典型内容 |
|---|---|
| boot | Kernel、ramdisk、boot header |
| vendor_boot | vendor ramdisk、部分 DTB/启动配置，取决于版本 |
| init_boot | 新版本中承载通用 ramdisk，取决于设备启动架构 |
| dtbo | 设备树 overlay |
| vbmeta | AVB 验证元数据 |
| super | dynamic partitions 容器 |
| system | Android 通用系统组件 |
| vendor | SoC/设备厂商 HAL、库、配置和服务 |
| product | 产品级应用与配置 |
| odm | ODM 板级差异 |
| userdata | 用户数据 |
| metadata | 加密、快照等元数据 |

具体布局取决于 Android 版本、GKI 和厂商实现，回答时不要把某个平台结构说成所有版本都固定如此。

## 4. boot.img 里有什么？

传统 boot image 通常包含 header、Kernel、ramdisk 和启动参数。较新 Android 版本将部分内容拆到 `vendor_boot`、`init_boot` 等镜像。

排查重点：

- header version 是否匹配 bootloader。
- page size、load address 和 cmdline 是否正确。
- ramdisk 中 init 和 fstab 是否正确。
- boot、vendor_boot、dtbo、vbmeta 是否来自同一套构建。

不能只替换 Kernel 后忽略 AVB 和其他启动镜像的配套关系。

## 5. Android init 和 Linux systemd 有什么区别？

Android 默认使用自己的 init，而不是 systemd。Android init 负责：

- 解析 `init.rc` 及导入的 rc 文件。
- 根据 event/action 执行命令。
- 启停 native service。
- 管理 property trigger。
- 配合 SELinux、ueventd 和 fs_mgr 完成挂载与权限设置。

服务示例：

```rc
service vendor.demo /vendor/bin/demo
    class hal
    user system
    group system
    disabled
    oneshot

on property:vendor.demo.enable=1
    start vendor.demo
```

调试时看：

```bash
getprop init.svc.vendor.demo
setprop ctl.start vendor.demo
logcat -b all | grep demo
```

## 6. Android property 系统是什么？

property 是 Android 跨进程共享的轻量键值配置机制：

```bash
getprop
getprop ro.build.version.release
setprop vendor.demo.mode test
```

常见前缀：

- `ro.*`：通常只读。
- `persist.*`：需要持久化。
- `vendor.*`：vendor 域属性。
- `ctl.*`：控制 init 服务的特殊属性。

新增属性时通常还要配置 property context 和 SELinux 访问规则，不能随意跨 system/vendor 使用未定义属性。

## 7. 什么是 Treble？

Project Treble 将 Android OS Framework 与厂商实现分离，并通过稳定的接口约束二者：

```text
System / Framework <-> Stable HAL Interface <-> Vendor Implementation
```

主要价值：

- system 与 vendor 可以相对独立升级。
- 降低新 Android 版本适配成本。
- 用 VINTF manifest/matrix 描述与校验接口兼容性。
- 通过 VTS 验证 vendor 接口实现。

Treble 不是“system 和 vendor 完全没有依赖”，而是依赖必须通过受约束、可验证的接口表达。

## 8. HAL 是什么？AIDL 和 HIDL 有什么区别？

HAL 将 Framework 需要的硬件能力抽象为稳定接口，vendor 服务在下层调用内核驱动或厂商库。

- 传统 HAL：共享库形式，进程边界和版本管理较弱。
- HIDL：Treble 早期主要接口描述语言，支持 binderized/passthrough。
- Stable AIDL：新接口首选，支持稳定版本管理，统一 Java/NDK/CPP Binder 生态。

面试中可以描述调用链：

```text
App -> Framework API -> System Service -> AIDL/HIDL HAL -> Kernel Driver -> Hardware
```

## 9. Binder 的基本原理

Binder 是 Android 的核心 IPC：

- ServiceManager 提供服务注册和查询。
- Client 持有 Binder proxy，Server 提供 Binder stub。
- 请求通过 Binder driver 在线程之间传递。
- 支持同步/异步调用、引用计数、死亡通知和身份传递。

一次典型调用：

```text
Client Proxy -> transact -> Binder Driver -> Server Binder Thread -> Stub
```

需要避免在 Binder 线程中执行长时间阻塞操作，也要注意线程池耗尽、调用方身份和大数据传输限制。

## 10. servicemanager、hwservicemanager 和 vndservicemanager

- `servicemanager`：管理 framework AIDL Binder 服务。
- `hwservicemanager`：主要管理 HIDL HAL 服务。
- `vndservicemanager`：历史上用于 vendor Binder 域，是否存在取决于版本和架构。

现代 Android 正逐步以 Stable AIDL 替代新 HIDL 接口。回答应结合目标 Android 版本，不要机械套用旧架构。

## 11. VINTF manifest 和 compatibility matrix 有什么作用？

- manifest：声明设备或 framework 提供哪些 HAL、版本和实例。
- compatibility matrix：声明另一侧要求哪些接口和版本。

启动或兼容性测试失败时，要检查：

- HAL 服务是否真正注册。
- manifest 中 format、version、interface、instance 是否一致。
- system/vendor matrix 是否兼容。
- SELinux 是否阻止服务注册或访问。

常用命令因版本而异，例如：

```bash
lshal
service list
dumpsys -l
```

## 12. Android SELinux 为什么经常导致“功能明明正常却访问失败”？

Android 通常运行 SELinux enforcing。即使 Unix 用户和文件权限允许，SELinux policy 仍可能拒绝访问。

排查：

```bash
getenforce
logcat -b all | grep "avc: denied"
dmesg | grep "avc: denied"
ls -Z /dev/example
ps -AZ | grep service_name
```

修复步骤：

1. 确认 source context、target context、class 和 operation。
2. 判断访问是否符合架构和最小权限原则。
3. 补充正确的 type、file/property/service context。
4. 添加最小 allow 规则并执行 neverallow 检查。

不能把 `setenforce 0` 或直接照抄 `audit2allow` 当成最终方案。

## 13. ueventd 的作用是什么？

ueventd 接收内核 uevent，创建和管理 `/dev` 节点，并根据 `ueventd.rc` 设置 owner、group 和 mode。

设备节点访问失败时分层检查：

- 内核是否注册设备并发出 uevent。
- `/dev` 节点是否存在。
- DAC 的 owner/group/mode 是否正确。
- SELinux label 和访问规则是否正确。
- HAL 进程是否处于预期用户、组和 domain。

## 14. Android 编译系统 Soong 是什么？

现代 Android 主要使用 Soong，模块由 `Android.bp` 描述，构建工具基于 Blueprint/Go；旧项目仍可能包含 `Android.mk`。

常用模块类型：

- `cc_binary`、`cc_library_shared`
- `java_library`、`android_app`
- `aidl_interface`
- `prebuilt_etc`、`cc_prebuilt_library_shared`

常用构建流程：

```bash
source build/envsetup.sh
lunch product_name-userdebug
m -j
m module_name
```

新增模块后还要确认它是否通过 `PRODUCT_PACKAGES` 进入目标镜像，以及安装分区是否正确。

## 15. `eng`、`userdebug` 和 `user` 有什么区别？

- `eng`：开发便利性最高，调试开关多，性能和安全配置不代表产品状态。
- `userdebug`：接近 user，同时保留常用调试能力，BSP 联调最常用。
- `user`：正式发布配置，权限和调试能力最严格。

功能只能在 `eng` 工作时，要检查是否依赖 root、宽松 SELinux、debuggable 属性或未声明的权限。

## 16. 如何把一个 native 服务加入 Android？

完整链路通常包括：

1. 用 `Android.bp` 定义 binary/library 和依赖。
2. 加入 `PRODUCT_PACKAGES`。
3. 将 init rc 安装到正确分区。
4. 定义 service 用户、组、class 和启动触发条件。
5. 配置可执行文件与数据文件的 SELinux label。
6. 为进程建立独立 domain 和最小权限规则。
7. 如注册 Binder 服务，补 service context 与访问规则。
8. 在 userdebug/user 构建分别验证。

## 17. AVB 和 dm-verity 是什么？

- AVB：对启动和系统相关分区建立签名信任链，检测镜像篡改，并可配合防回退。
- dm-verity：按哈希树校验块设备读取的数据完整性。

刷入自编译镜像后无法启动，常见原因：

- vbmeta 与分区签名不匹配。
- rollback index 不符合要求。
- dynamic partition/快照状态异常。
- 只更新了其中一个互相依赖的镜像。

开发阶段可以使用匹配的测试签名和明确的解锁流程，但量产方案不能依赖关闭验证。

## 18. Dynamic Partitions 和 `super` 分区是什么？

Dynamic Partitions 将 system、vendor、product、odm 等逻辑分区放在 super 物理分区内，通过 metadata 动态分配空间。

优点是 OTA 时能更灵活调整各分区大小。排查刷写失败时检查：

- super 总大小和 group 配额。
- 逻辑分区镜像实际大小。
- sparse/raw 镜像格式。
- fastboot 与 fastbootd 阶段是否正确。
- Virtual A/B 快照是否占用空间。

## 19. Android OTA 和 A/B 更新流程

典型无缝更新：

1. update_engine 校验 OTA 包。
2. 将新数据写入 inactive slot 或快照。
3. 设置新 slot 为下次启动目标。
4. 重启并执行系统健康检查。
5. 成功后标记 slot successful，失败由 bootloader 回滚。

Android 新版本可能使用 Virtual A/B，以 snapshot/COW 降低双份动态分区的空间成本。BSP 侧要关注 boot control HAL、分区配置、AVB、掉电恢复和数据迁移。

## 20. Android 显示链路怎么讲？

```text
App Buffer -> Surface/BufferQueue -> SurfaceFlinger
-> Hardware Composer HAL -> DRM/KMS or vendor display driver
-> DSI/eDP/HDMI -> Panel
```

还涉及 Gralloc 分配图形缓冲区、GPU 合成和 vsync。

屏幕不亮按层排查：

1. 背光、电源、复位和 MIPI/显示时钟。
2. panel DTS：lane、format、mode、初始化命令和时序。
3. DRM connector/encoder/CRTC 是否绑定。
4. HWC 是否启动、是否有 fence 或合成错误。
5. SurfaceFlinger 是否识别 display。

```bash
dmesg | grep -iE "drm|dsi|panel|display"
cat /sys/kernel/debug/dri/0/state
dumpsys SurfaceFlinger
logcat | grep -iE "SurfaceFlinger|Composer"
```

## 21. Android 触摸链路怎么讲？

```text
Touch IC -> I2C/SPI Driver -> Linux input event
-> EventHub -> InputReader -> InputDispatcher -> Window/App
```

排查顺序：

- I2C 地址、供电、reset/irq GPIO 和中断是否正常。
- `/dev/input/event*` 是否产生原始事件。
- `.idc`、显示旋转、坐标范围和触摸映射。
- InputReader 与窗口焦点状态。

```bash
getevent -lp
getevent -lt /dev/input/eventX
dumpsys input
```

有事件但坐标不准，多半转向 `.idc`、坐标范围、旋转和屏幕尺寸；完全无事件则先留在硬件、DTS 和内核驱动层。

## 22. Android 音频链路怎么讲？

```text
App -> AudioTrack/AudioRecord -> AudioFlinger
-> Audio Policy -> Audio HAL -> ALSA/ASoC -> Codec/I2S/PCM
```

无声排查：

- ASoC card、DAI link、codec、MCLK/BCLK/LRCK 是否正常。
- mixer route 是否打开，音量和 mute 状态。
- Audio Policy 是否选择了正确设备和 profile。
- Audio HAL 打开的采样率、声道数和格式是否匹配。
- SELinux 是否阻止 HAL 访问设备节点。

```bash
cat /proc/asound/cards
tinymix
tinyplay test.wav
dumpsys audio
logcat | grep -iE "AudioFlinger|audio_hw"
```

## 23. Android Camera 链路怎么讲？

```text
Camera App -> CameraManager -> CameraService
-> Camera Provider / Camera HAL3 -> V4L2 / Media Controller
-> CSI-2 D-PHY -> Sensor
```

排查：

1. sensor 供电、MCLK、reset、pwdn 和 I2C 通信。
2. endpoint、lane、link-frequency、pixel-rate 是否匹配。
3. media graph 是否完整，V4L2 是否能独立出图。
4. Camera provider 是否注册并枚举 camera ID。
5. stream configuration、buffer、format 和 metadata 是否满足 HAL3。
6. SELinux 与 camera permission 是否正确。

绿屏常见于像素格式、stride、色彩空间、buffer cache 或 ISP 参数不匹配；模糊还应检查对焦、镜头、曝光和 ISP tuning。

## 24. Android USB 的 host、device 和 accessory 模式

- Host：Android 主机枚举 U 盘、摄像头、网卡等设备。
- Device/Gadget：Android 作为设备提供 ADB、MTP、RNDIS 等 function。
- Accessory：外部 USB 主机按 Android Open Accessory 协议与设备通信。

Gadget 常由 configfs、init rc 和 property 共同配置。ADB 不出现时检查：

- USB role、Type-C/OTG 状态和 PHY。
- configfs function、UDC 绑定。
- `sys.usb.config` / `sys.usb.state`。
- adbd 状态、授权、线材和主机驱动。

## 25. suspend/resume 问题怎么排查？

Android 层与内核层都要看：

- PowerManager/Wakelock 是否阻止休眠。
- native wakelock 和 kernel wakeup source。
- 外设驱动 suspend/resume 回调。
- regulator、clock、GPIO 在休眠时的状态。
- 唤醒 IRQ 是否配置，是否发生异常唤醒。

```bash
dumpsys power
dumpsys alarm
cat /sys/kernel/debug/wakeup_sources
cat /sys/power/wakeup_count
```

问题要区分“进不了休眠”“进入后立即唤醒”“无法唤醒”“唤醒后某外设失效”。

## 26. Android 日志体系怎么用？

- `logcat`：main、system、radio、events、crash 等用户态日志。
- `dmesg`：当前内核 ring buffer。
- `pstore/ramoops`：重启后保留上次内核崩溃日志。
- tombstone：native crash。
- ANR traces：应用或 system_server 无响应。
- bugreport：整机状态快照。

常用命令：

```bash
adb logcat -b all -v threadtime
adb shell dmesg -w
adb shell dumpsys activity processes
adb shell debuggerd -b PID
adb bugreport bugreport.zip
```

日志必须带构建版本、复现步骤和时间点，否则很难把多层日志对齐。

## 27. native crash 如何定位？

先保留 tombstone 和同版本未 strip 符号：

- 看 signal、fault address、线程和 backtrace。
- 确认可执行文件与 so 的 Build ID。
- 用 `ndk-stack`、`addr2line` 或符号化工具还原源码位置。
- 判断空指针、越界、UAF、栈破坏或 abort。
- 必要时使用 ASan/HWASan、GWP-ASan、malloc debug。

不能只根据最后一行日志判断根因；内存破坏的实际发生点可能早于崩溃点。

## 28. ANR 是什么？怎么定位？

ANR 表示关键线程在规定时间内无法响应输入、广播或服务等事件。排查时：

- 找 ANR reason 和触发进程。
- 看主线程 stack 是否锁等待、Binder 调用、I/O 或死循环。
- 检查 CPU、内存压力和 Binder 线程池。
- 对齐 system_server、目标进程和 kernel 日志。

BSP 相关 ANR 可能来自 HAL Binder 调用长期阻塞、驱动 ioctl 卡死、设备节点 I/O 超时或系统资源紧张。

## 29. CTS、VTS、GTS 分别是什么？

- CTS：验证 Android API 和应用兼容性。
- VTS：重点验证 HAL、内核及 vendor 接口等 Treble 相关兼容性。
- GTS：与 Google 移动服务和认证要求相关，需要相应授权环境。

修复测试失败不能只“豁免 case”，应区分产品配置错误、接口不兼容、SELinux、时序不稳定和真实功能缺陷，并保留可复现的测试命令和结果。

## 30. GKI 是什么？

GKI 即 Generic Kernel Image，目标是减少 Android 内核碎片化：

- 通用核心内核由统一方式构建和维护。
- SoC/板级功能更多通过 vendor modules 提供。
- 通过稳定的 KMI 和符号列表约束模块接口。

BSP 侧要关注模块分区、加载顺序、KMI 兼容、受保护导出符号和内核配置 fragment，不能继续假设任意修改内核接口后外部模块都可直接工作。

## 31. Android BSP 常见故障定位题

### 卡在开机动画怎么办？

先确认不是 Kernel/init 阶段，然后检查：

- zygote、system_server 是否反复 crash。
- data 分区是否挂载、解密和空间正常。
- PackageManager 扫描是否卡住。
- SurfaceFlinger/HWC 是否正常刷新。
- HAL 服务或 Binder 调用是否长期阻塞。
- SELinux denial、native tombstone 和 watchdog。

```bash
getprop sys.boot_completed
getprop init.svc.zygote
logcat -b all
dumpsys activity processes
```

### HAL 服务启动了但 Framework 找不到怎么办？

- 进程是否真的存活，还是被 init 重启。
- 服务名、interface/instance 是否一致。
- VINTF manifest 是否声明且版本兼容。
- 服务是否注册到正确的 ServiceManager/Binder 域。
- SELinux 是否拒绝 add/find/call。
- Framework 请求的接口版本是否与实现一致。

### 修改文件后为什么没有进镜像？

- 修改的源码不属于当前 lunch product。
- 模块没有加入 `PRODUCT_PACKAGES`。
- 安装路径落在 system/vendor/product 的错误分区。
- overlay 优先级或 product inheritance 覆盖了修改。
- 增量编译和实际刷写分区不一致。
- dynamic partition 中仍是旧逻辑分区镜像。

### 为什么 userdebug 正常，user 版本失败？

- 依赖 adb root 或可写系统分区。
- SELinux 或权限在 user 更严格。
- 使用了 `ro.debuggable` 控制的代码路径。
- debug 库、工具或属性没有进入 user 镜像。
- 签名、privapp permission 或 hidden API 使用不合规。

## 32. Android BSP 面试回答模板

### 概念题

```text
所在层级 -> 上下游接口 -> 关键进程/文件 -> 数据流 -> 调试手段
```

### 外设题

```text
硬件信号 -> DTS/Kernel -> HAL -> Framework Service -> App 验证
```

### 启动题

```text
Bootloader -> Kernel -> init -> native services -> zygote/system_server -> Launcher
```

### 交付题

```text
构建配置 -> 分区镜像 -> AVB -> 烧录/OTA -> CTS/VTS -> 量产回归
```

## 33. Android BSP 面试速记

```text
Android BSP = Linux 底座 + Android HAL/Framework 接口 + 安全与兼容性
启动主线 = bootloader -> kernel -> init -> zygote -> system_server -> launcher
Treble 主线 = system/vendor 分离 + VINTF + stable HAL
权限主线 = UID/GID + Android permission + SELinux
外设主线 = hardware -> kernel -> HAL -> service -> app
交付主线 = image -> AVB -> OTA/A-B -> CTS/VTS -> production
```

