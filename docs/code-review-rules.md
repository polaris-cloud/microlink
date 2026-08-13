# MicroLink 代码审查规则

本文是 Codex Code Review 的详细规则源。根 `AGENTS.md` 只保留路由；审查时应优先寻找会导致协议失效、
越界访问、身份混淆、资源泄漏或设备失联的具体回归，不把风格偏好和建议性重构作为 finding。

## 协议与数据包

- 所有外部包在读取字段前必须验证最小长度、声明长度、字节序、索引、MTU 和缓冲区容量；错误包应被有界丢弃。
- 未经认证或未经协议确认的数据不得更新 peer 身份、可信 endpoint、路由、会话密钥或持久化状态。
- WireGuard、DERP、DISCO、STUN 和控制面状态转换必须区分临时网络失败、认证失败和永久配置错误，避免错误重试或永久离线。
- 加密和握手改动不得降低随机数、nonce、key 生命周期、重放保护或认证检查；日志中不得出现密钥、auth key、完整控制面响应或可复用身份材料。

## 生命周期与并发

- 检查 task、timer、socket、队列、buffer、peer、NVS handle 和 lwIP 对象在初始化失败、重连、停止和重复启动路径上的唯一所有权。
- callback 和跨 task 共享状态必须遵守 ESP-IDF/lwIP 的线程上下文与同步要求；不能在不安全线程直接调用仅限 TCP/IP 线程的 API。
- allocation、task 创建、队列发送和 ESP-IDF API 的失败必须有明确处理；失败不得导致空指针使用、重复释放、忙循环或无界等待。
- retry、keepalive 和恢复逻辑必须有界并可取消，不能因控制面或 DERP 不可用而饿死普通 Wi-Fi 业务。

## 公共 API、配置与持久化

- `components/microlink/include/microlink.h`、Kconfig、CMake 和 NVS schema 的变化必须保持消费方兼容，或明确提供迁移和版本约束。
- 新增配置必须有安全默认值；禁用功能时不能残留源码、依赖、任务或监听端口。
- NVS 数据必须处理首次启动、缺失、损坏、旧版本和写入中断；不得静默复用不匹配的节点身份。
- MicroLink 必须保持通用 ESP-IDF component 边界，不能引入 StackChan 产品逻辑或依赖消费方私有目录结构。

## 依赖与仓库结构

- 修改 `wireguard_lwip` 时检查许可证、upstream 来源和兼容软链接；不得从两个路径生成分叉副本。
- 依赖必须固定到已审阅的 commit 或不可变版本，不能让消费方构建跟随浮动 upstream 分支。
- 不直接提交生成的 `sdkconfig`、构建产物、设备日志、下载内容或真实网络身份。

## 验证证据

- 公共 header、CMake、Kconfig 或源码变化至少需要 `quick` 和 `build-basic` 的覆盖。
- 网络、crypto、NVS、路由、重连、direct path 或 DERP path 改动需要对应硬件场景；编译成功不能证明协议互通和恢复行为。
- 只在缺少验证会掩盖本次具体高风险回归时报告测试缺口，并明确缺少的场景与预期观测结果。
