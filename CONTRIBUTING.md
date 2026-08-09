# 贡献指南

MicroLink 是嵌入式网络组件。变更即使编译成功，仍可能只在 NAT、DERP、重连、内存压力或长期硬件运行中失败。请保持改动聚焦，并记录审阅所需的证据。

## 本地环境

克隆维护中的 fork，并确认远端：

```bash
git clone https://github.com/polaris-cloud/microlink.git
cd microlink
git remote -v
```

标准远端布局：

- `origin`：`polaris-cloud/microlink`，用于发布功能分支和 PR。
- `upstream`：`Csontikka/microlink`，通过独立 PR 审阅并同步。

构建校验前激活 ESP-IDF 环境：

```bash
source <path-to-esp-idf>/export.sh
./scripts/repo-harness doctor
```

harness 只会报告构建环境是否阻塞，不会自动安装或选择 SDK。

## 变更流程

从维护 fork 的最新 `main` 开始：

```bash
git fetch origin upstream
git switch main
git pull --ff-only origin main
git switch -c agent/<short-description>
```

upstream 同步应与功能、修复分开。先审阅 upstream commit 并明确处理行为差异，验证完成后再更新消费方固定的 commit。

提交前运行：

```bash
./scripts/repo-harness quick
./scripts/repo-harness build-basic
git diff --check
git diff --stat
```

推送分支后创建 Draft PR。PR 应说明变更行为、受影响的协议或资源边界、已经执行的校验，以及尚未覆盖的硬件或网络场景。

## 校验矩阵

| 变更范围 | 必要校验 |
| --- | --- |
| 指南、脚本或 CI | `./scripts/repo-harness quick` |
| C 源码、header、CMake、Kconfig 或 example | `quick` 和 `build-basic` |
| 公共 API 或 NVS 布局 | 上述校验、兼容性审阅及迁移/重置影响 |
| WireGuard、crypto、endpoint 信任、DERP、STUN、DISCO、路由或恢复 | 上述校验及聚焦的真实设备测试 |
| 内存尺寸或任务生命周期 | 上述校验及 heap、stack high-water、重启和 soak 证据 |

硬件验证必须记录开发板、ESP-IDF 版本、固件 commit、底层网络、peer、direct/DERP 路径、持续时间和实际结果。刷写和 NVS 擦除只能手动执行，不得隐藏在仓库校验脚本中。

## 凭据与设备数据

凭据应写入已忽略的 `sdkconfig`、`sdkconfig.credentials` 或本地 menuconfig。不得向 commit、Issue 或 PR 粘贴可复用 auth key、私钥、Wi-Fi 密码、SIM 标识、真实 peer 名称、控制面响应，或包含这些内容的设备日志。

示例凭据文件必须使用清晰的占位符。如果密钥已经提交，应先撤销密钥，再重写历史，并通过仓库的安全渠道报告泄露。

## Pull Request

- 实际可行时，一个 PR 只处理一个行为变更。
- 关联对应的 Issue 或消费方需求。
- 明确说明公共 API、NVS、任务、内存、路由和安全影响。
- 列出实际运行过的命令，并区分 `PASS`、`FAIL`、`BLOCKED` 和 `SKIPPED`。
- 仍缺少必要硬件或网络验证时，PR 保持 Draft。
