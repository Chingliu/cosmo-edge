# P3 — NN：推理后端抽象、设备内存与执行机制

**目标：** 深入理解 `src/nn` 如何屏蔽不同硬件运行时，重点研究设备/内存抽象、Pipeline 执行、同步与资源生命周期。

## 状态跟踪

- [ ] 未开始　[ ] 进行中　[ ] 已完成
- 开始日期：待填写
- 完成日期：待填写
- 首个后端：建议 CPU/ONNX

## 核心问题

1. `src/nn` 与 `src/infer` 的职责边界是什么？
2. 模型加载、输入绑定、执行、输出读取由哪些接口负责？
3. CPU、Sophon BMRT、Rockchip RKNN 的设备/上下文/内存对象如何抽象？
4. Host ↔ Device 数据传输何时发生？哪些路径可零拷贝？
5. 同步、异步、队列、资源池和线程安全如何保证？
6. 模型销毁、异常退出和设备重置时如何释放资源？

## 阅读顺序

1. `src/nn/core/`：核心抽象和公共类型。
2. `src/nn/device/naive/`：基础/host 内存实现。
3. `src/nn/device/cpu/`、`src/nn/device/host/`：CPU 执行路径。
4. `src/nn/device/sophon/`：BMRT/BMCV 相关设备实现。
5. `src/nn/device/rknn/`：RKNN 设备实现。
6. `src/nn/node/`、`src/nn/pipeline/`：节点和执行 Pipeline。
7. `src/nn/guard/`、`src/nn/utils/`：模型保护和辅助设施。
8. 对照 `src/nn/CMakeLists.txt`、`src/infer/CMakeLists.txt` 和各平台 build 脚本。

## 后端差异基线

| 平台 | 推理运行时 | 模型产物 | 研究重点 |
|---|---|---|---|
| x86 CPU | ONNX Runtime | `.onnx` | Session、Tensor、Host 内存、CPU 预处理 |
| Sophon | BMRT（及相关 BMCV/BMLIB） | 芯片匹配模型（如 `.bmodel/.nn`，以资源实际格式为准） | Device/Context、设备内存、图像算子和同步 |
| Rockchip | RKNN Runtime | 芯片匹配 `.rknn` | RKNN context、输入输出内存、MPP/RGA 互操作 |
| RK3576 VLM | 独立 RKLLM 路径 | 匹配的 LLM/VLM 资源 | 与 CV 推理路径的边界和资源竞争 |

## 动手任务

- [ ] 从 `AiComponment` 或具体模型封装追踪到底层 NN API。
- [ ] 在 CPU 路径记录模型 Session/输入 Tensor/输出 Tensor 的创建与释放位置。
- [ ] 找到统一 Device/Buffer/Memory 的抽象，画出继承或组合关系。
- [ ] 追踪一次 Host→Device 或 Device→Host 拷贝，标注同步点。
- [ ] 对比 CPU 与一个硬件后端的模型加载和推理时序。
- [ ] 找出错误码、超时、设备异常和资源清理路径。
- [ ] 研究 MPP/RGA 与 RKNN 的 DMA-BUF/帧输入快速路径（适用于 Rockchip）。

## 重点检查清单

- [ ] Buffer 的容量、有效长度、stride 和对齐要求清晰。
- [ ] Device/Context 生命周期长于其资源使用周期。
- [ ] 异步任务完成前不释放输入/输出缓冲区。
- [ ] 跨线程共享对象有明确同步策略。
- [ ] 失败路径释放 runtime 句柄和设备内存。
- [ ] 所谓“零拷贝”有代码路径和测量证据支撑。

## 产出物

- [ ] NN 核心类图。
- [ ] CPU、BMRT、RKNN 后端映射表。
- [ ] 一次模型推理的底层时序图。
- [ ] Host/Device 内存所有权和同步说明。
- [ ] 至少一个可复现的推理/内存性能实验。

## 验收标准

能够解释一次模型执行如何从统一接口落到具体 runtime，并说明输入帧如何到达模型、输出如何返回，以及中间发生了哪些拷贝和同步。

## 研究记录

| 日期 | 文件/类/函数 | 发现与结论 | 验证方式 | 遗留问题 |
|---|---|---|---|---|
| | | | | |

## 源码入口

- `src/nn/`
- `src/infer/AiComponment.cc`
- `src/nn/CMakeLists.txt`
- `src/infer/CMakeLists.txt`
