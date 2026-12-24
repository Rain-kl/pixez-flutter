# 定制功能行为契约：android-build-and-ci

- **标题**：Fork 独立 CI 构建、Android 包名后缀与签名工具
- **侵入等级**：`L3`
- **关键等级**：`load_bearing: true`
- **负责人**：ryan
- **关联 Manifest**：`.fork/manifest.yaml` -> `android-build-and-ci`
- **迁移来源**：commits `6ce33625`、`dff28451`、`2b29b491`、`72f2dcb6`、`1786363d` 与原 `AGENTS.md` CI 保护约束

---

## 1. 业务目标与非目标

- **目标**：保障 Fork 版 Android APK 可与官方版并存安装（`.feat` / `.debug` 后缀），维护独立 Android Release 自动发布流程；随着 `rhttp-dio-mock` 退出并切回上游 `rhttp 0.18.0`，Android / iOS / Windows / Linux CI 均保留 Rust 工具链与 `plugins/rhttp/rhttp` 代码生成步骤。
- **非目标**：同步上游时不盲目覆盖 Fork `.github/workflows/build_android.yml` 及 `release` `.feat` 后缀；如上游有安全修复或 runner 变更，应逐行审阅取舍。

## 2. 必须保留的不变量（Invariants）

- **MUST**：`android/app/build.gradle.kts` 中 `release` 保持 `applicationIdSuffix = ".feat"`、`debug` 保持 `applicationIdSuffix = ".debug"`，且 `signingConfig` 仅在 `keystorePropertiesFile.exists()` 时应用。
- **MUST**：保留 `.github/workflows/build_android.yml` 及 `scripts/setup_android_secrets.py`。
- **MUST**：在使用上游 `rhttp 0.18.0` native assets 期间，CI 工作流保留 `setup-rust-toolchain` 及 `plugins/rhttp/rhttp` 构建/代码生成步骤。
- **MUST_NOT**：严禁将真实签名密码、Secret 值写入代码或文档。

> **安全待办**：`scripts/release.jks` 当前被跟踪在 Git 仓库中（历史提交引入）。本次迁移未擅自删除以免影响用户既有签名流程；建议人工核实是否为正式签名私钥，如是则尽快移出仓库、轮换密钥并仅保留 CI Secrets。

## 3. 输入 / 输出与边界条件

| 场景 | 输入/前置条件 | 期望行为 | 失败/降级行为 |
|---|---|---|---|
| Android Tag 发布 | 推送 `v*` tag 或手动触发，且配置 `RELEASE_KEY_*` Secrets | 自动构建并签名 `.feat` APK 上传至 GitHub Release | 未配置 `RELEASE_KEY_STORE` 时跳过 `build` job |
| iOS / Windows 构建 | `build_ios.yml` / `build_windows.yml` | 直接 `flutter pub get` 与 `build_runner`，跳过 `plugins/rhttp` 与 Rust | 若上游新增真实原生依赖再单独评估 |
| 同步上游 | 上游修改 `.github/workflows/*` | 对比差异，保留 Fork 策略；遇 runner 变更等取舍先向用户说明 | 禁止一键接受上游覆盖导致 Fork 发布流程丢失 |

## 4. 依赖的上游契约（Upstream Dependencies）

| 上游目标（文件/符号/配置） | 依赖类型 | 期望契约 | 上游变动时的潜在静默冲突 |
|---|---|---|---|
| `android/app/build.gradle.kts:android.buildTypes` | config | Gradle Kotlin DSL 结构保持可配置 `applicationIdSuffix` | 上游重写 buildTypes 可能导致 `.feat` 后缀丢失，覆盖用户官方版安装 |
| `.github/workflows/build_windows.yml` | default | `runs-on: windows-latest`；上游目前固定为 `windows-2022`（`caf292d9`），需留意构建环境差异 | 若 `windows-latest` 出现 VS/SDK 不兼容，可经用户确认对齐上游 `windows-2022` |
| `.github/workflows/build_ios.yml` | default | 无 `plugins/rhttp` 步骤 | 合并冲突时误恢复 rhttp 步骤会拉长或破坏构建 |

## 5. 验证方式

| 用户入口或触发事件 | 调用链与接入点 | 用户能观察到的结果 | 禁用定制后的对照结果 |
|---|---|---|---|
| `git diff upstream/master -- .github/workflows/ android/app/build.gradle.kts` | CI 与 Gradle 配置 | 无 `setup-rust-toolchain`，保留 `.feat`/`.debug` 与 `build_android.yml` | 与官方包冲突且 CI 恢复 Rust 步骤 |

- **自动化检查**：`flutter analyze`、`git diff upstream/master -- .github/workflows/ android/app/build.gradle.kts`
- **手工验证**：在 GitHub Actions 验证 `workflow_dispatch` 构建产物包名、版本号及签名正常。

## 6. 降级与退出条件（Retirement Trigger）

- **可降级条件**：上游支持通过参数/环境变量区分包名后缀及跳过 rhttp 构建。
- **可完全退出条件**：不再通过该 Fork 仓库发布定制构建包，或与 `rhttp-dio-mock` 一并退出。
