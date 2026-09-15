# FFmpeg / Multimedia Basic for BSP

> 对 Linux / Android BSP 工程师来说，FFmpeg 不需要作为主线深入源码，但需要了解基本音视频概念、常用命令和硬件编解码排查边界。

## 1. 需要掌握到什么程度？

必须会：

- `ffmpeg` / `ffprobe` 基本命令
- H.264 / H.265、MP4 / FLV / TS / RTSP 基本概念
- 编码、解码、封装、转封装区别
- 帧率、码率、分辨率、GOP、I/P/B 帧
- 软解和硬解区别
- 拉流、推流、抽帧、保存文件的基本命令

加分项：

- Rockchip MPP / 算能 sophon_media / VPU 硬件编解码概念
- GStreamer 和 FFmpeg 的区别
- RTSP 延迟、花屏、丢帧、解码失败的排查思路

暂时不建议深挖：

- FFmpeg 源码架构
- libavcodec 内部实现
- 复杂滤镜开发
- 自己写播放器
- 编码器算法细节

## 2. 基本概念

编码：把原始音视频压缩成 H.264、H.265、AAC 等编码格式。

解码：把 H.264、H.265、AAC 等压缩数据还原成原始帧。

封装：把音频、视频、字幕、时间戳等打包进 MP4、FLV、TS、MKV 等容器。

转封装：不重新编码，只换容器格式。

```bash
ffmpeg -i input.mp4 -c copy output.ts
```

转码：重新解码再编码，CPU / 硬件开销更大。

```bash
ffmpeg -i input.mp4 -c:v libx264 -c:a aac output.mp4
```

## 3. 常用命令

查看媒体信息：

```bash
ffprobe -hide_banner input.mp4
ffprobe -show_streams -show_format input.mp4
```

拉 RTSP 保存：

```bash
ffmpeg -rtsp_transport tcp -i rtsp://user:pass@ip/stream -c copy out.mp4
```

抽帧：

```bash
ffmpeg -i input.mp4 -vf fps=1 frame_%04d.jpg
```

看解码是否正常：

```bash
ffmpeg -i input.mp4 -f null -
```

查看摄像头设备：

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --list-formats-ext
```

## 4. BSP 工程师怎么回答 FFmpeg 问题？

可以这样说：

> 我不是主做 FFmpeg 应用开发，但在边缘 AI 和视频类设备里需要了解基本音视频链路。我的关注点是底层是否能稳定提供视频输入、硬件解码、VPU/驱动、内存和设备节点，上层可以通过 FFmpeg、GStreamer 或厂商 SDK 拉流、解码、抽帧和推流。如果出现花屏、丢帧、延迟，我会先区分是码流/协议问题、编解码问题，还是底层驱动/硬件链路问题。

## 5. RTSP 延迟 / 花屏 / 丢帧排查

先分层：

1. 网络层：丢包、带宽、TCP/UDP、交换机、路由。
2. 协议层：RTSP URL、认证、transport、时间戳。
3. 编解码层：H.264/H.265 profile、码率、GOP、B 帧、硬解支持。
4. BSP 层：VPU、内存、DMA、驱动、设备节点、硬件加速库。
5. 应用层：缓存策略、队列、线程调度、显示刷新。

常用验证：

```bash
ping <camera_ip>
ffprobe rtsp://...
ffmpeg -rtsp_transport tcp -i rtsp://... -f null -
tcpdump -i eth0 host <camera_ip>
```
