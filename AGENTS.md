# 仓库 Agent 指南

本文件是 coding agent 在 MicroLink 仓库中的入口。保持内容精简，并将细节问题路由到仓库内的知识源。

## 开始工作

1. 运行 `git status --short --branch`，确认当前分支和本地改动。
2. 修改源码、构建文件、凭据或工作流前，先阅读 `CONTRIBUTING.md`。
3. 根据变更范围选择校验；编译成功不等于硬件验收通过。

## 仓库地图

- `components/microlink/`：公共 API、协议状态、控制面、DERP、DISCO、STUN、NVS 和传输集成。
- `components/microlink/components/wireguard_lwip/`：仓库内维护的 WireGuard/lwIP 实现。保留其许可证；只有无法在 MicroLink 边界修复时才直接修改。
- `components/wireguard_lwip`：指向上述组件的受版本控制兼容软链接。不要从两个路径重复编辑，也不要替换为复制目录。
- `examples/`：用于编译和硬件验证的独立 ESP-IDF 应用，不是自动化测试。
- `docs/ARCHITECTURE.md`：任务模型、数据路径和模块职责。
- `docs/LARGE_TAILNET.md`：peer、NVS、缓冲区和扩展约束。
- `docs/TAILSCALE_REFERENCE.md`：协议解释资料；当前行为仍以可执行代码为准。
- `TESTING_GUIDE.md`：硬件场景和预期观测结果。

## 知识源路由

- 当前行为：`components/microlink/` 下的源码和实际测试输出。
- 公共契约：`components/microlink/include/microlink.h`。
- 构建与配置：各级 `CMakeLists.txt`、`Kconfig` 和示例中的 `sdkconfig.defaults`。
- 预期行为：Issue、PR 验收条件和明确的设计说明。
- 解释资料：README、docs、注释和 upstream 历史。文档与代码冲突时应报告冲突，不要静默选择其一。

## 安全边界

- 不得提交 auth key、Wi-Fi 凭据、私钥、SIM 数据、生成的 `sdkconfig`、构建产物、设备日志或真实 peer 身份。
- 未经明确授权，不得刷写、擦除 flash、重置 NVS、轮换身份或连接带凭据的控制面。
- crypto、WireGuard 数据包、endpoint 信任、DERP 回退、NVS 布局、公共 API、任务生命周期和内存尺寸属于高风险范围；除编译外还需要聚焦审阅和硬件证据。
- 保持本仓库可作为通用 ESP-IDF component 使用。StackChan 产品逻辑留在消费方仓库，本仓库只暴露通用能力。
- 消费方构建不得跟随浮动 upstream 分支，必须固定到已审阅的 commit。

## 工作流

- 在聚焦的功能分支上工作，不直接向 `main` 提交功能改动。
- upstream 同步使用独立 PR，确保导入改动和本地改动可以分别审阅。
- 遵循相邻 C 代码的现有风格；仓库目前没有统一 formatter。
- 对安全相关、用户可见或容易复发的问题，补充或更新校验。
- 分别记录编译、硬件、Tailnet、direct path 和 DERP path 的验证结果。

## 校验入口

```bash
./scripts/repo-harness doctor
./scripts/repo-harness quick
./scripts/repo-harness build-basic
./scripts/repo-harness all
```

`quick` 是 PR 必须通过的检查。修改源码、CMake、Kconfig 或公共 header 时还要运行 `build-basic`。修改网络、crypto、NVS、恢复或路由逻辑时，还要按照 `TESTING_GUIDE.md` 在真实硬件上执行对应测试矩阵。

## Code Review Rules

- GitHub Code Review 的总结、标题、问题说明、影响和修复建议必须使用简体中文。
- 代码标识符、文件路径、命令、日志、API 名称和 `P0`/`P1`/`P2` 严重度标签保持原文；引用英文错误信息时保留原句并用中文解释。
- 审查 PR 时必须读取 [`docs/code-review-rules.md`](docs/code-review-rules.md)，并只应用与变更路径匹配的章节。
- 只报告由本次变更新增、可操作且影响行为的问题；格式、lint 和确定性构建检查交给 CI。
