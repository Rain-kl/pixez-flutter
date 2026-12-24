# 定制功能行为契约：pixez-sync-core

- **标题**：PixEzServer/Wavelet 账号与本地数据同步核心
- **侵入等级**：`L3`（另含 `lib/models/illust_persist.dart:getAccount` 查询列补齐，列为后续收敛关注点）
- **关键等级**：`load_bearing: true`
- **负责人**：ryan
- **关联 Manifest**：`.fork/manifest.yaml` -> `pixez-sync-core`
- **迁移来源**：commit `17ee0354` 及原 `docs/guideline/development-constraints.md` 客户端 envelope 约定

---

## 1. 业务目标与非目标

- **目标**：与自建伴生后端 PixezServer/Wavelet 同步 Pixiv 登录凭证与 7 张本地业务表（`ban_comments`、`ban_illusts`、`ban_tags`、`ban_users`、`illust_histories`、`novel_histories`、`tag_histories`），支持多端一键恢复登录与按表哈希增量备份/恢复。
- **非目标**：不污染上游 `ApiClient`，不把同步后端协议逻辑扩散到上游页面；伴生后端自身代码位于独立仓库 `PixivSync`，不在本仓库管理。

## 2. 必须保留的不变量（Invariants）

- **MUST**：应用启动时在 `WidgetsFlutterBinding.ensureInitialized()` 后执行 `SyncConfig.ensureInitialized()`，仅当 `SyncConfig.enabled == true` 时启动周期同步定时器。
- **MUST**：`/api/pixez/**` 业务请求统一在 `lib/custom/services/sync_api.dart` 中使用 `Authorization: Bearer <access_token>` 携带 Wavelet AccessToken，并统一解包 `{ "error_msg": "", "data": ... }` envelope（`error_msg == ""` 为成功）。
- **MUST**：`/mirror/**` 请求保持 Pixiv 官方响应形态或二进制流输出，不使用系统 envelope；鉴权头仅由 `SyncUtils.addAuthHeaderIfNeeded` 在 URL 匹配同步服务器地址时注入。
- **MUST_NOT**：禁止重新引入已废弃的旧版 Basic Auth 认证头，禁止把同步服务器 AccessToken 发送到官方 pixiv.net / pximg.net 或其他第三方域名。
- **MUST_NOT**：后台异步同步（Token 刷新上传、切号上传/拉取、周期任务）不得阻塞或中断宿主 App 主流程。

## 3. 输入 / 输出与边界条件

| 场景 | 输入/前置条件 | 期望行为 | 失败/降级行为 |
|---|---|---|---|
| 未启用同步 | `SyncConfig.enabled == false` 或 `serverUrl` 为空 | 定时器不启动、鉴权头不注入、同步调用直接返回 | 宿主 App 行为与纯上游一致 |
| Token 登录 / 刷新 | `TokenPage` 或 `RefreshTokenInterceptor` 更新 `AccountPersist` | 异步调用 `SyncService.upsertUser` 上报最新凭证 | 网络失败时静默返回 `false`，不影响本地登录/续期 |
| 切换账号 | `AccountSelectPage` 选中其他账号 | 立即完成本地切号，后台异步上传旧账号并拉取恢复新账号 | 同步失败不回滚本地切号 |
| 同步设置与登录 | 设置页 -> 数据同步 / 登录页 -> 后端同步登录 | 使用 `ping` 验证服务器与 AccessToken，成功后保存配置 | 无法连接时提示失败且不覆盖已保存配置 |
| 哈希对比同步 | `localHash` / `remoteHash` / `lastSyncedHash` | 按表决定下载或上传，避免覆盖未变更表 | 单表读取异常时视作 `'empty'`，不中断其他表 |

## 4. 依赖的上游契约（Upstream Dependencies）

| 上游目标（文件/符号/配置） | 依赖类型 | 期望契约 | 上游变动时的潜在静默冲突 |
|---|---|---|---|
| `lib/main.dart:main` | order | 在 `WidgetsFlutterBinding.ensureInitialized()` 之后初始化 `SyncConfig` | 合并时被挪到绑定初始化前会导致 `SharedPreferences` 异常 |
| `lib/er/hoster.dart:Hoster.header` | signature | 返回可修改的 `Map<String, String>` | 上游改为 `const` map 或更换 header 构造路径会导致镜像请求丢 token |
| `lib/models/account.dart:AccountPersist` | schema | 保留 `userId`/`accessToken`/`refreshToken` 等字段 | 字段重命名或新增必填项导致凭证上报/恢复失败 |
| `lib/models/illust_persist.dart:IllustPersistProvider.getAccount` | schema | 返回包含 `ctitle` 和 `cuser_name` 的记录 | 同步上游覆盖掉列清单时导致历史标题/作者信息缺失 |
| `lib/network/refresh_token_interceptor.dart:onRequest` | order | 在 `accountStore.updateSingle` 后执行异步上报 | 合并时丢失 `SyncService.upsertUser` 导致多端凭证漂移 |

## 5. 验证方式

| 用户入口或触发事件 | 调用链与接入点 | 用户能观察到的结果 | 禁用定制后的对照结果 |
|---|---|---|---|
| 启动 App | `main.dart` -> `SyncConfig.ensureInitialized()` -> `SyncService.startPeriodicSyncTimer()` | 启用后按配置周期自动同步 | 不启动定时器，无额外后台请求 |
| 登录页 -> 后端同步登录 | `login_page.dart` -> `SyncLoginPage` -> `SyncService.ping/listUsers/getUser` | 可拉取后端账号并恢复本地登录 | 无该按钮 |
| 设置页 -> 数据同步 | `setting_page.dart` -> `SyncSettingsPage` | 可配置服务器、AccessToken、同步周期、自动镜像开关与手动同步 | 无该设置项 |
| Token 登录 / 续期 | `token_page.dart` / `refresh_token_interceptor.dart` -> `SyncService.upsertUser` | 凭证自动同步至后端 | 仅本地更新 |

- **自动化检查**：`flutter analyze && flutter test`
- **关键手工验证**：开关关闭态对比上游无副作用；启用态验证 `ping`、登录恢复、切号同步、Token 刷新上报及 `Hoster.header` 不向非同步域名泄漏 `Authorization`。

## 6. 降级与退出条件（Retirement Trigger）

- **可降级条件**：评估将 `lib/models/illust_persist.dart:getAccount` 列扩展移至 `lib/custom/utils/sync_data_utils.dart` 自查（如果实际不再依赖上游 `getAccount`）。
- **可完全退出条件**：上游提供官方或可插拔多端同步机制，或不再使用 PixezServer 伴生后端。
