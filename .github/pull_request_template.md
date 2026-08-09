## 变更摘要

说明改变了什么行为，以及为什么它应放在 MicroLink，而不是消费方仓库中。

## 影响范围

- 公共 API：
- NVS 或身份：
- 任务、内存或时序：
- 路由、direct UDP 或 DERP：
- 安全或凭据处理：

## 校验

- [ ] `./scripts/repo-harness quick`
- [ ] 修改源码、header、CMake、Kconfig 或 example 时运行 `./scripts/repo-harness build-basic`
- [ ] 修改网络、crypto、NVS、恢复或路由逻辑时，记录对应的真实设备测试

执行的命令与结果：

```text
PASS / FAIL / BLOCKED / SKIPPED
```

## 剩余风险

列出尚未测试的硬件、底层网络、Tailnet 路径、peer 数量或长期运行条件。缺少必要验证时，PR 保持 Draft。
