# BM1684X 视频 Demo：逐课学习路线

范围：从单卡单路启动到解码、推理、展示、指标及多卡。重点是理解 AI 辅助实现的代码并能验证，不要求先学习模型训练。

每课建议拆成2～3次、每次30～60分钟。按编号推进；完成标准未达到就继续，不用按周赶进度。所有任务初始未完成，阅读不等于真机验收。源码路径相对于对应项目仓库，以函数名定位，实验记录提交与未提交差异。

基础概念写在本仓库既有分类，学习实验写在 `Learning_Paths/notes/`。Develop_Recoder 只保存工作中实际发生的问题、环境、日志和修复验证。下列建议主题尚未创建，学到再写，不把计划当成果。

## V01 复现启动计划

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** Git、Linux 路径/进程/退出码、Python argparse/subprocess。

**代码入口：** README.md；docs/setup.md；demos/hdmi_wall/run.py。

**阅读动作：** 把启动参数对应到 C++ 命令、目录、日志及停止逻辑。

**最小练习：** 运行 python demos/hdmi_wall/run.py --root /userdata/1684X-EP-demo --duration 20 --streams 1 --device 0 --dry-run；注明这不是板端执行。

**通过标准：** 能解释脚本、可执行文件、驱动、SDK、模型各自职责。

**落笔位置：** Core_Technologies 的 `Development_Tools/GIT/；Programming/Python/launcher-basics.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v01-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V02 构建与依赖

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** CMake、编译链接、头文件/动态库、ABI。

**代码入口：** demos/hdmi_wall/CMakeLists.txt、build.sh；scripts/prepare.sh。

**阅读动作：** 列目标程序、源文件、SOPHON 与 FFmpeg 依赖来源。

**最小练习：** 读构建输出或已有记录，区分找不到头文件、链接失败与运行时库缺失；SDK版本从项目核实。

**通过标准：** 解释 Windows dry-run 为什么不能证明 Linux 硬件程序可运行。

**落笔位置：** Core_Technologies 的 `Programming/Makefile/；Development_Tools/Build/cmake-linking.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v02-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V03 视频解码与像素

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 容器/编码、packet/frame、时间戳、RGB/YUV、stride。

**代码入口：** demos/hdmi_wall/main.cpp 中解码入口；demos/decode/。

**阅读动作：** 画压缩数据到 bm_image 路径，确认像素格式及释放位置。

**最小练习：** 算1920×1080 RGB24紧密排列为6220800字节/帧，再查实际对齐；比较压缩文件大小与解码内存。

**通过标准：** 解释码率和解码内存带宽不是同一个量。

**落笔位置：** Core_Technologies 的 `Media/Video/pixels-and-decode.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v03-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V04 图像资源与并发

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 句柄、RAII、主机/设备内存、线程、队列。

**代码入口：** demos/hdmi_wall/main.cpp；detector/yolov8_det.cpp。

**阅读动作：** 跟踪一帧创建、传递、复用、销毁，标注主机和设备位置。

**最小练习：** 画所有权表；检查正常结束和提前失败两条资源释放路径。

**通过标准：** 指出潜在悬空引用或重复释放的判断依据，不仅凭函数命名推断。

**落笔位置：** Core_Technologies 的 `Programming/C_CPP/；Operating_System/Linux_Develop/Application/Linux Application Basic Knowledge.md`；学习实验写在本仓库 `Learning_Paths/notes/v04-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V05 模型与张量

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 训练/推理、bmodel、shape/dtype/layout、batch、量化。

**代码入口：** YoloV8_det::Detect；模型初始化及 netinfo 读取。

**阅读动作：** 从当前模型/代码记录实际输入输出，不假设所有 YOLO 都有相同布局。

**最小练习：** 手算选定张量元素数和字节数，核对实际 dtype；注明量化 scale 的读取和使用位置。

**通过标准：** 解释模型加载成功为什么不代表输入语义正确。

**落笔位置：** Core_Technologies 的 `AI/Inference/tensor-basics.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v05-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V06 预处理

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** resize、letterbox、颜色顺序、归一化、量化。

**代码入口：** YoloV8_det::pre_process（当前检索约349行，后续以函数名为准）。

**阅读动作：** 核实缩放比例、padding、通道顺序、张量布局与转换系数。

**最小练习：** 选一张非正方形图，按代码手算缩放和padding，再与实际输入尺寸比对。

**通过标准：** 解释直接拉伸与letterbox的区别，以及偏色/框错位可能的原因。

**落笔位置：** Core_Technologies 的 `Media/Video/image-preprocess.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v06-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V07 推理与回读

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 异步执行、同步、设备输出、回读、计时边界。

**代码入口：** Detect；bmrt_launch_tensor 调用；readback 分支。

**阅读动作：** 画提交、等待、回读的顺序；标明开关是否改变结果可用性。

**最小练习：** 在固定输入下比较可用的readback配置，先查命令支持；无硬件只写预测。

**通过标准：** 解释关闭回读的吞吐不能直接等价于完整检测展示吞吐。

**落笔位置：** Core_Technologies 的 `AI/Inference/runtime-and-transfer.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v07-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V08 检测后处理

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 置信度、IoU、NMS、类别、坐标还原。

**代码入口：** YoloV8_det::post_process、NMS。

**阅读动作：** 追输出张量到检测框，核实阈值、类别处理与还原公式。

**最小练习：** 手算两个框的 IoU，例如面积均100、交集50时 IoU=1/3；对照代码阈值规则判断保留。

**通过标准：** 能解释原图框偏移与NMS抑制是不同问题。

**落笔位置：** Core_Technologies 的 `AI/Inference/detection-postprocess.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v08-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V09 预览与指标

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** 吞吐、端到端延迟、队列、抽帧、统计窗口。

**代码入口：** main.cpp 的预览输出与统计；demos/hdmi_wall/README.md。

**阅读动作：** 找解码、推理、显示计数的实际更新点，记录字段和分母。

**最小练习：** 单卡单路跑固定时长，核对输出统计和观察；无硬件只定位计数代码。

**通过标准：** 说明各 FPS 是否可比较，低预览 FPS 为什么未必意味着推理慢。

**落笔位置：** Core_Technologies 的 `Operating_System/Performance/latency-throughput.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v09-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## V10 单变量与多卡

- [ ] 已核实基础与源码
- [ ] 已完成练习（无硬件的实测项保持未完成）
- [ ] 能不看 AI 解释结论

**先补基础：** PCIe、带宽、瓶颈、资源隔离、负载分配。

**代码入口：** multi_run.py；单卡结果与运行日志。

**阅读动作：** 先建立单卡基线，再读多卡进程分配、退出与汇总逻辑。

**最小练习：** 固定模型/视频/时长，只改变一路参数如路数或预览；记录吞吐、延迟、内存、错误。

**通过标准：** 能用证据解释差异；32×24FPS与4小时稳定性仍须独立验收。

**落笔位置：** Core_Technologies 的 `Operating_System/Performance/latency-throughput.md（新主题）`；学习实验写在本仓库 `Learning_Paths/notes/v10-video.md`。实际工作故障再写入 Develop_Recoder，不重复抄通用定义。

## 阶段验收

选一个已完成任务，不看 AI 解释输入、输出、执行位置、内存/状态归属和失败处理；让 AI 对照源码找错。随后完成一个小改动的预期、差异审查和正常/失败验证。没有验证的结论明确标记待验证。

[返回学习入口](README.md) · [基础笔记模板](../templates/foundation-note.md)
