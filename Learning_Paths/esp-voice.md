# Voice Lab ESP 端：逐课学习路线

范围：作为团队成员掌握 ESP 设备端采集、传输、控制、播放及联调。平台只先读与设备相关的接口。

每课建议拆成2～3次、每次30～60分钟。按编号推进；完成标准未达到就继续，不用按周赶进度。所有任务初始未完成，阅读不等于真机验收。源码路径相对于对应项目仓库，以函数名定位，实验记录提交与未提交差异。

基础概念写在本仓库既有分类，学习实验写在 `Learning_Paths/notes/`。Develop_Recoder 只保存工作中实际发生的问题、环境、日志和修复验证。下列建议主题尚未创建，学到再写，不把计划当成果。

## E01 版本、构建与启动

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** Git 提交/工作区；编译、链接、固件、NVS；CMake 与 sdkconfig。

**代码入口：** main/application.cc；板级 config.h；项目构建说明。

**阅读动作：** 记录实际源码目录、分支、SHA、SDK、板型；找到启动到 Application 的调用。

**最小练习：** 查询 Git 并保存已使用的构建/烧录命令；无板卡只记录编译环境，不标记烧录完成。

**通过标准：** 能解释改源码、改配置和清 NVS 的区别，指出当前固件来源。

**落笔位置：** Core_Technologies 的 `Development_Tools/GIT/；Programming/Makefile/`；学习实验写在本仓库 `Learning_Paths/notes/e01-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E02 读懂一段 C++

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 类、引用、指针、vector、回调、RAII、move、所有权。

**代码入口：** main/application.cc 中 SendPcmAudio 调用；main/voice_lab_client.h。

**阅读动作：** 画出回调到 SendPcmAudio 的参数传递，区分对象生命周期与函数作用域。

**最小练习：** 写一个独立小程序，比较 vector 复制与 move；不要依赖移动后 vector 一定为空。

**通过标准：** 解释 int16_t、样本数和字节数；说清谁拥有缓冲区。

**落笔位置：** Core_Technologies 的 `Programming/C_CPP/`；学习实验写在本仓库 `Learning_Paths/notes/e02-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E03 PCM 的单位与格式

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 采样率、位深、声道、字节序、PCM/WAV/Opus。

**代码入口：** main/voice_lab_client.h 的音频常量；main/audio/audio_service.cc。

**阅读动作：** 核实送平台格式与板级格式是否相同，标记转换位置。

**最小练习：** 手算 16kHz 单声道 PCM16：20ms=320样本=640字节；检查一段录音时长与大小，不含容器头。

**通过标准：** 给出10秒数据量320000字节，并解释实际文件为何可能不同。

**落笔位置：** Core_Technologies 的 `Media/Audio/pcm-basics.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/e03-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E04 I2S 与 Codec

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** I2C 配置、I2S 时序、slot、有效位宽、DMA、采集/播放。

**代码入口：** main/boards/waveshare/esp32-s3-audio-board/config.h、esp32-s3-audio_board.cc；main/audio/audio_codec.cc。

**阅读动作：** 查明实际 Codec 类型、主从、采样率、引脚；沿 GetAudioCodec 或实际工厂追到具体驱动。

**最小练习：** 结合配置算 BCLK；有仪器时测 WS/BCLK，无仪器保存配置证据。槽宽不直接等于有效位数。

**通过标准：** 能够区分配置不生效、时钟错误、通道错误和数据解释错误。

**落笔位置：** Core_Technologies 的 `Embedded_Systems/On_Chip_Peripherals/IIS/iis.md；IIC/iic.md`；学习实验写在本仓库 `Learning_Paths/notes/e04-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E05 采集与发送的任务

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** FreeRTOS 任务、生产者消费者、队列、互斥、原子。

**代码入口：** main/audio/audio_service.cc；main/voice_lab_client.cc；voice_lab_pcm_buffer.h。

**阅读动作：** 为采集、入队、发送、ACK 标注执行任务、锁、缓冲区生命周期。

**最小练习：** 用纸面时间线模拟生产快于消费；查代码满队列分支，不在运行设备随意添加阻塞。

**通过标准：** 说明缓存只能吸收有限抖动，并解释网络等待为什么会影响采集。

**落笔位置：** Core_Technologies 的 `Operating_System/Rtos_Develop/Queue_Management/queue_management.md；Semaphore_Management/semaphore_management.md`；学习实验写在本仓库 `Learning_Paths/notes/e05-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E06 连上平台

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** DNS/TCP/HTTP/WebSocket/TLS；JSON 与 binary。

**代码入口：** main/voice_lab_client.cc 的连接和消息回调；平台 src/voice_lab/api.py。

**阅读动作：** 列实际控制/媒体端点、认证来源、消息类型；地址或凭据只保留脱敏示例。

**最小练习：** 对照一条控制消息和一包音频，记录方向、字段、接收函数、回应。

**通过标准：** 解释连接在线为什么不代表获准录音，WSS 与 WS 有何关系。

**落笔位置：** Core_Technologies 的 `Network_Programming/socket.md；Network_Programming/websocket-basics.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/e06-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E07 开始与停止录音

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 状态机、异步请求、幂等、超时、租约。

**代码入口：** RequestStartRecording、StartRecording、StopRecording；recording_guard.h、recording_lease.h。

**阅读动作：** 从实际按键回调画等待授权、开始、停止、失败分支；确认 UI 状态的依据。

**最小练习：** 测试设备正常开始/停止、快速重复按键；记录预期、日志、实际状态。

**通过标准：** 能解释开始请求和开始采集的区别，以及旧响应为何不能改变新录音。

**落笔位置：** Core_Technologies 的 `Operating_System/Concurrency/recording-state-machine.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/e07-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E08 ACK、缓存与重连

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 应用确认、序号、采样时间轴、去重、重传、背压。

**代码入口：** voice_lab_client.cc、voice_lab_pcm_buffer.h；平台音频 ACK 接收/发送位置。

**阅读动作：** 追一包音频从入队到释放；核实 ACK 是接收、持久化还是其他含义。

**最小练习：** 先纸面模拟丢 ACK/重复包，再于测试设备断网与重连；检查缺口和尾音。

**通过标准：** 区分 TCP 确认和应用确认，说明缓存耗尽时真实行为。

**落笔位置：** Core_Technologies 的 `Network_Programming/reliable-streaming.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/e08-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E09 播放链路

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 编码与容器、解码、重采样、输出、采播竞争。

**代码入口：** RequestPlayback、StopPlayback；audio_service.cc；实际 Codec 输出。

**阅读动作：** 沿 URL 请求追踪到扬声器，确认格式与错误返回，判断是否有 ASR/TTS 参与。

**最小练习：** 播放一段格式已知音频，验证结束、停止及录音时播放行为，不将预期写成结果。

**通过标准：** 解释有播放接口不代表已实现 LLM/TTS 闭环。

**落笔位置：** Core_Technologies 的 `Media/Audio/playback-basics.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/e09-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## E10 平台与 ASR 边界

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 路由、异步、元数据/文件；VAD、ASR、partial/final、CER。

**代码入口：** 平台 src/voice_lab/api.py、service.py、device_recording.py；docs/API.md。

**阅读动作：** 只追一个设备会话到音频和文字，标出 VAD/Provider/展示边界。

**最小练习：** 用同一录音和人工参考文本检查一次识别，分别记录音频完整性与文字误差。

**通过标准：** 漏句时能提出分层取证方法，不把平台全部代码作为本人负责部分。

**落笔位置：** Core_Technologies 的 `AI/Inference/asr-basics.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/e10-esp.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## 阶段验收

选一个已完成任务，不看 AI 解释输入、输出、执行位置、内存/状态归属和失败处理；让 AI 对照源码找错。随后完成一个小改动的预期、差异审查和正常/失败验证。没有验证的结论明确标记待验证。

[返回学习入口](README.md) · [基础笔记模板](../templates/foundation-note.md)
