# P2 — Infer：模型任务封装与统一推理接口

**目标：** 理解上层业务算法如何使用检测、分类、关键点、跟踪、DINO、SAM2 和 VLM 等能力；把“模型文件”与“推理任务封装”区分开。

## 状态跟踪

- [ ] 未开始　[ ] 进行中　[ ] 已完成
- 开始日期：待填写
- 完成日期：待填写
- 首个研究模型：建议 YOLOv8 person detector

## 核心问题

1. 模型资源模板如何描述模型类型、输入输出、标签和平台产物？
2. 上层如何创建/初始化一个模型推理对象？
3. 预处理、推理、后处理分别在哪里发生？
4. 检测框、分类标签、关键点、embedding 等结果如何统一表达？
5. Tracker 与 Detector 的职责边界是什么？
6. 异步推理、批处理、线程池和错误状态如何处理？

## 阅读顺序

1. `src/infer/AiCommon.*`、`AiComponment.*`：公共定义与组件封装。
2. `AiDetectInterface.*`、`AiDetectorUnify.*`：检测接口和统一实现。
3. `AiClassifierForward.cc`、`AiClassifierUnify.*`：分类链路。
4. `AiLandmarkInterface.*`、`AiLandmarkerUnify.*`：关键点任务。
5. `AiTrackerUnify.*`：跟踪封装。
6. `DinoDetectorUnify.*`、`Sam2SegmenterUnify.*`、`Qwen3VLUnify.*`：扩展模型家族。
7. `InferPoolTypes.h`：推理任务/线程池相关类型。
8. `data/resource/aiboxresource_*/model_template/`：将代码接口与真实模板对应起来。

## 动手任务

- [ ] 选择一个 YOLO 检测模板，记录输入尺寸、归一化、颜色通道、输出张量和标签映射。
- [ ] 从 Flow/调用者反向追踪 detector 的创建、初始化、推理和销毁。
- [ ] 对照分类模板，说明分类器接收整帧还是 ROI，以及 ROI 如何裁剪/缩放。
- [ ] 找出检测结果的坐标系、置信度、类别 ID 和坐标还原逻辑。
- [ ] 比较 YOLO 与 GroundingDINO 的输入契约和输出语义。
- [ ] 选择一个 VLM 调用点，确认图像输入、文本 prompt、响应解析和平台限制。

## 统一接口契约记录

| 任务类型 | 输入 | 输出 | 预处理 | 后处理 | 平台限制 |
|---|---|---|---|---|---|
| Detector | 待研究 | 待研究 | 待研究 | 待研究 | 待研究 |
| Classifier | 待研究 | 待研究 | 待研究 | 待研究 | 待研究 |
| Tracker | 待研究 | 待研究 | 待研究 | 待研究 | 待研究 |
| Keypoint | 待研究 | 待研究 | 待研究 | 待研究 | 待研究 |
| DINO / SAM2 / VLM | 待研究 | 待研究 | 待研究 | 待研究 | 待研究 |

## 产出物

- [ ] 模型模板字段说明与一个真实模板样例。
- [ ] detector 和 classifier 的调用时序图。
- [ ] 至少一种检测输出和分类输出的数据结构说明。
- [ ] 模型类型、统一封装类、底层 runtime 的映射表。

## 验收标准

能够不依赖 UI，解释一次 detector 或 classifier 调用从配置到结果的完整路径；能指出预处理/后处理和平台差异的代码位置。

## 研究记录

| 日期 | 文件/类/函数 | 发现与结论 | 验证方式 | 遗留问题 |
|---|---|---|---|---|
| | | | | |

## 源码入口

- `src/infer/`
- `data/resource/aiboxresource_x86/model_template/`
- `data/resource/aiboxresource_bm1688/model_template/`
- `data/resource/aiboxresource_rknn/`
