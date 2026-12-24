# 定制功能行为契约：illust-mirroring

- **标题**：插画镜像加速、失败回退与镜像管理
- **侵入等级**：`L3`（注意：`lib/component/illust_card.dart` 当前改动较大 `+56/-35`，后续可抽离瘦身为单行组件接入）
- **关键等级**：`load_bearing: true`
- **负责人**：ryan
- **关联 Manifest**：`.fork/manifest.yaml` -> `illust-mirroring`
- **迁移来源**：commits `853c8e0b`、`907d7c0e`、`e7b22127`、`fbb27294`、`d9d85a82`、`d038e2c9`；历史 `PixivCacheManager` 已于 `f2879737`/`baac7c10` 退出

---

## 1. 业务目标与非目标

- **目标**：当 Pixiv 原图加载失败或返回 `limit_unknown_360.png` 失效图时，自动从 PixezServer `/mirror/**` 镜像回退加载；在卡片、详情行与更多菜单展示镜像状态、支持手动触发入队与进入统一镜像管理页。
- **非目标**：不重新维护独立 `PixivCacheManager`，图片缓存统一沿用上游 `DioCacheManager.instance`（`pixivCacheManager`）。

## 2. 必须保留的不变量（Invariants）

- **MUST**：`PixivProvider.url` 调用 `Hoster.header(url: preUrl ?? url)`，确保镜像 URL 能正确识别为同步服务器并附带 Bearer Token。
- **MUST**：所有图片组件继续使用上游 `cacheManager: pixivCacheManager`。
- **MUST**：`SyncConfig.enabled == false` 或 `serverUrl` 为空时，回退逻辑直接返回 `null`、状态缓存不发请求、标识组件渲染 `SizedBox.shrink()`。
- **MUST_NOT**：禁止重新引入已移除的 `PixivCacheManager`。
- **MUST_NOT**：`_buildErrorWidget` 切换镜像 URL 时必须校验 `mirrorUrl != url` 且在 `addPostFrameCallback` 中检查 `mounted`，防止无限重建循环。

## 3. 输入 / 输出与边界条件

| 场景 | 输入/前置条件 | 期望行为 | 失败/降级行为 |
|---|---|---|---|
| 图片加载失败 | `i.pximg.net` / `s.pximg.net` 失败且同步启用 | 映射为 `<serverUrl>/mirror/pximg<path>` 并切换重加载 | 若已为镜像地址或非 pximg 域名，回退上游 `:(` 重试按钮 |
| 详情页返回失效图或 DioException | `limit_unknown_360.png` 或请求异常 | 调用 `MirrorFallbackService.getMirroredIllust(id)` 替换为镜像详情 | 镜像不存在时保持上游原有错误或失效图 |
| 批量标识刷新 | `IllustCard.initState` | 300ms 防抖、每批 200 个调用 `/api/pixez/illusts/mirror/batch` | 失败静默忽略，不影响卡片浏览 |
| 收藏刷新/切换 | `BookmarkPage` 切换标签或下拉刷新 | 调用 `MirrorStatusCache.invalidateForRefresh()` 清理待检队列 | 无 |

## 4. 依赖的上游契约（Upstream Dependencies）

| 上游目标（文件/符号/配置） | 依赖类型 | 期望契约 | 上游变动时的潜在静默冲突 |
|---|---|---|---|
| `lib/component/pixiv_image.dart:PixivProvider.url` | signature | 维持 `cacheManager: pixivCacheManager` 与 `Hoster.header(url: preUrl ?? url)` | 合并时回退为 `preUrl` 会导致镜像图请求缺失 `Authorization` 头 401 |
| `lib/er/hoster.dart:Hoster.header` | default | 与 `pixez-sync-core` 共用鉴权注入 | 绕过 `Hoster.header` 的新图片组件将无法加载需鉴权的镜像图 |
| `lib/models/illust.dart:Illusts` | schema | 兼容 Pixiv `v1/illust/detail` 响应结构 | 上游新增必填 JSON 字段时后端镜像 JSON 反序列化可能失败 |
| `lib/page/picture/illust_store.dart:fetch` | order | 在 `limit_unknown` 或 `DioException` 分支尝试镜像回退 | 上游重构异常捕获类型后可能绕过镜像回退 |

## 5. 验证方式

| 用户入口或触发事件 | 调用链与接入点 | 用户能观察到的结果 | 禁用定制后的对照结果 |
|---|---|---|---|
| 列表/收藏卡片 | `illust_card.dart` -> `MirrorStatusCache` | 已镜像插画显示绿色云朵标识 | 不显示标识 |
| 插画图片加载失败 | `pixiv_image.dart:_buildErrorWidget` -> `MirrorFallbackService.mirrorImageUrl` | 自动切换至镜像地址加载，不死循环 | 显示 `:(` 重试按钮 |
| 插画详情/菜单 | `illust_detail_content.dart` / `illust_lighting_page.dart` / `illust_row_page.dart` | 展示 `MirrorBadge` 与 `MirrorListTile`，可入队/切换镜像源 | 无镜像徽章与菜单项 |

- **自动化检查**：`flutter analyze && flutter test`
- **后续瘦身建议**：将 `illust_card.dart` 星标旁的标识渲染抽离为 `lib/custom/widgets/` 中的薄封装，减少对上游 `Row` 结构的侵入行数。

## 6. 降级与退出条件（Retirement Trigger）

- **可降级条件**：上游为 `IllustCard`、`PixivImage`、详情页菜单提供官方扩展槽位或自定义图片源拦截器。
- **可完全退出条件**：不再使用 PixezServer 镜像服务。
