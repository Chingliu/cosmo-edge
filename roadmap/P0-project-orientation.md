# P0 — 工程地图与可复现构建

**目标：** 建立对仓库整体结构、构建方式、启动流程和调试入口的准确认识。此阶段不深入算法实现。

## 状态跟踪

- [ ] 未开始　[ ] 进行中　[ ] 已完成
- 开始日期：待填写
- 完成日期：待填写
- 当前 checkout / commit：待填写

## 需要回答的问题

1. 仓库交付的完整产品由哪些进程、服务和资源组成？
2. `cosmo-engine` 如何启动？服务在哪里注册、初始化和启动？
3. CMake 如何选择目标平台、推理后端和媒体后端？
4. x86 Docker 开发路径如何构建、启动、查看日志和停止？
5. 单元测试如何构建和运行？当前有哪些测试边界？

## 阅读顺序

1. `README.md`：产品范围、平台矩阵、Quick Start、版本说明。
2. `docs/guide/architecture.md` 与 `docs/en/guide/build.md`：架构和构建入口。
3. `CMakeLists.txt`、`cmake/`、`scripts/build_cpu.sh`、`Dockerfile.x86`、Compose 文件：构建选项如何传递。
4. `src/app/main.cc` → `src/app/application.cc` → `src/app/app_init.cc`：启动主链。
5. `src/service/`：ServiceRegistry、服务接口和服务实现。
6. `tests/`、构建指南中的 CPU test build：测试组织与执行入口。

## 重点目录地图

| 路径 | 先理解什么 |
|---|---|
| `src/app` | 应用入口、初始化、生命周期 |
| `src/service` | 服务注册、依赖装配、启动/停止 |
| `src/api`、`src/network` | HTTP、WebSocket、MQTT 等入口 |
| `src/media` | 媒体处理 |
| `src/infer` | 模型任务封装 |
| `src/nn` | 推理后端、设备和 Pipeline 基础设施 |
| `src/flow` | 任务与算法动作链路 |
| `src/db` | 数据持久化 |
| `src/web` | Vue 3 管理界面 |
| `data/resource` | 模型模板、场景/算法资源和平台覆盖 |
| `scripts`、`docker-compose*.yml` | 构建和部署 |

## 动手任务

- [ ] 记录当前分支、commit、版本标签和工作区状态。
- [ ] 按官方指南完成 x86 Docker 构建并启动。
- [ ] 打开 Console，确认后端服务正常；记录实际端口和健康检查方式。
- [ ] 追踪 `main.cc` 到至少 3 个核心服务的注册/初始化位置。
- [ ] 找到 CPU 单元测试构建命令，运行一遍并保存结果。
- [ ] 从 CMake 配置中找出 CPU、Sophon、Rockchip 的关键开关及其互斥/组合关系。

## 产出物

- [ ] 一张仓库模块依赖图（模块级即可）。
- [ ] 一张应用启动时序图（main → Application → app_init → ServiceRegistry → services）。
- [ ] 一份本机可复现的构建/启动/停止/测试命令记录。
- [ ] 一份“构建选项 → 目标后端 → 依赖库/资源目录”的对照表。

## 验收标准

- 能在不照抄命令的情况下说明如何从干净环境构建 x86 开发版本。
- 能指出服务注册与启动的实际代码位置，而不是只复述文档。
- 能解释一次构建失败应先检查宿主环境、Docker、SDK、CMake 选项还是模型资源。
- 至少成功运行一次测试，并记录失败项而不是隐藏失败。

## 研究记录

| 日期 | 文件/类/函数 | 发现与结论 | 验证方式 | 遗留问题 |
|---|---|---|---|---|
| | | | | |

## 风险与边界

- macOS Preview 使用 amd64 模拟，不代表原生 Apple Silicon 性能。
- x86 CPU 路径适合学习和功能验证，不代表边缘芯片性能。
- 不要在未确认 SDK/交叉编译环境前尝试所有硬件构建。
