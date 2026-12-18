# P1 — Media：视频接入、解码与帧生命周期

**目标：** 从输入源追踪到统一视频帧，理解 demux、decode、像素格式、设备内存和帧处理之间的边界。

## 状态跟踪

- [ ] 未开始　[ ] 进行中　[ ] 已完成
- 开始日期：待填写
- 完成日期：待填写
- 测试输入：待填写

## 核心问题

1. RTSP、文件、USB 等输入如何抽象？谁负责连接、重连和读取？
2. Demux 输出什么，Decoder 输入/输出什么？
3. `VideoPacket`、`VideoFrame` 的字段和所有权如何定义？
4. CPU、Sophon、Rockchip 解码和帧处理实现如何切换？
5. 帧的像素格式、时间戳、stride、plane、设备内存如何表达？
6. OSD、缩放、色彩转换、编码是否会复制帧？何时发生同步？

## 阅读顺序

1. `src/media/IDemuxStrategy.h`、`RtspDemuxStrategy.*`、`FileDemuxStrategy.*`、`NetworkDemuxStrategy.*`。
2. `VideoDemuxer.*`、`VideoDemuxerStream.cc`：读取与 packet 分发。
3. `VideoPacket.*`、`PacketTime.*`、`TimestampMath.h`：压缩数据与时间戳。
4. `VideoDecoder.*`、`VideoDecoderCreate*.cc`、`VideoDecoderCpu.*`、`VideoDecoderSophon.*`、`VideoDecoderRockchip.*`。
5. `VideoFrame.*`、`PixelFormat.*`、`PixelFormatUtils.*`：帧数据模型。
6. `VideoFrameProcFactory*.cc`、`VideoFrameProc*.cc`：转换、缩放、绘制与平台实现。
7. `VideoEncoder.*`、`OsdTextRenderer.*`、`PreviewPipelineMetrics.*`。

## 动手任务

- [ ] 选择一段本地视频，画出 demux → packet → decoder → frame 的时序。
- [ ] 追踪一帧从创建到释放的完整生命周期，标明引用/共享/拷贝边界。
- [ ] 对比 CPU 与 Rockchip 或 Sophon 的帧内存表示（硬件 SDK 不可用时做静态对照）。
- [ ] 记录 PTS/DTS、time base、帧率和丢帧处理的关键代码。
- [ ] 找到解码错误、断流、重连或文件结束的处理分支。
- [ ] 使用最小实验验证一次像素格式转换或 OSD 绘制结果。

## 重点检查清单

- [ ] 缓冲区所有者与释放函数明确。
- [ ] CPU 指针和设备句柄没有混用。
- [ ] stride/plane/对齐约束明确。
- [ ] 时间戳单位和 time base 明确。
- [ ] 跨线程传递时对象生命周期安全。
- [ ] 错误路径不会泄漏 packet/frame 或永久阻塞。

## 产出物

- [ ] 媒体输入到帧输出的数据流图。
- [ ] `VideoPacket` 与 `VideoFrame` 字段说明。
- [ ] 各平台解码/帧处理后端对照表。
- [ ] 一份帧生命周期和内存所有权说明。
- [ ] 至少一个可复现的媒体处理实验。

## 验收标准

能够回答“一个 RTSP 视频帧从网络到达后，经过哪些对象、线程/队列和内存区域，最终交给谁使用”，并能定位关键代码。

## 研究记录

| 日期 | 文件/类/函数 | 发现与结论 | 验证方式 | 遗留问题 |
|---|---|---|---|---|
| | | | | |

## 源码入口

- `src/media/`
- `src/mem/`
- `docs/en/guide/architecture.md`
