# 定制功能行为契约：removed-bookmarks

- **标题**：已失效收藏插画列表标签页
- **侵入等级**：`L3`
- **关键等级**：`load_bearing: false`
- **负责人**：ryan
- **关联 Manifest**：`.fork/manifest.yaml` -> `removed-bookmarks`
- **迁移来源**：commits `54d814bd`、`eb68d78a`

---

## 1. 业务目标与非目标

- **目标**：在 Material 与 Fluent 两套收藏页增加“失效”标签，配合后端收藏导出失效追踪展示已从 Pixiv 收藏夹消失的插画列表并支持翻页。
- **非目标**：不复制整套 `LightingPage` 或 `LightingStore`，通过最小接口 `PagedLightSource` 复用既有分页渲染。

## 2. 必须保留的不变量（Invariants）

- **MUST**：`_LightingStoreBase.fetchNext` 仅在 `source is PagedLightSource` 时走自定义 `fetchNext(nextUrl!)`，其余数据源必须继续走 `apiClient.getNext(nextUrl!)`。
- **MUST**：后端 `GET /api/pixez/users/:pixiv_user_id/bookmarks/illust/removed` 解包后的 `data` 必须保持 `{ illusts, next_url }` 形态，供上游 `Recommend.fromJson` 解析。

## 3. 输入 / 输出与边界条件

| 场景 | 输入/前置条件 | 期望行为 | 失败/降级行为 |
|---|---|---|---|
| 切换到“失效”标签 | 点击 `SortGroup` 第 3 项（索引 2） | 切换数据源为 `RemovedBookmarkSource(userId: widget.id)` | 同步未启用或请求失败时沿用 `LightingStore` 错误展示 |
| “失效”分页加载 | 存在 `nextUrl` | 调用 `RemovedBookmarkSource.fetchNext(nextUrl!)` | 同上 |
| 公开/私密标签 | 点击索引 0/1 | 行为与纯上游一致 | 无 |

## 4. 依赖的上游契约（Upstream Dependencies）

| 上游目标（文件/符号/配置） | 依赖类型 | 期望契约 | 上游变动时的潜在静默冲突 |
|---|---|---|---|
| `lib/lighting/lighting_store.dart:ApiForceSource` | signature | `RemovedBookmarkSource` 继续继承 `ApiForceSource` | 构造签名或抽象方法变更 |
| `lib/lighting/lighting_store.dart:_LightingStoreBase.fetchNext` | signature | 通过 `Recommend.fromJson(result.data)` 解析响应 | 合并时丢失 `PagedLightSource` 分支会导致翻页错打到 Pixiv 官方 `getNext` |

## 5. 验证方式

| 用户入口或触发事件 | 调用链与接入点 | 用户能观察到的结果 | 禁用定制后的对照结果 |
|---|---|---|---|
| Material 收藏页 | `lib/page/user/bookmark/bookmark_page.dart:buildTopChip` -> `RemovedBookmarkSource` | 显示公开/私密/失效三项标签并可翻页 | 仅公开/私密两项 |
| Fluent 收藏页 | `lib/fluent/page/user/bookmark/bookmark_page.dart:buildTopChip` -> `RemovedBookmarkSource` | 同上 | 仅公开/私密两项 |

- **自动化检查**：`flutter analyze && flutter test`

## 6. 降级与退出条件（Retirement Trigger）

- **可降级条件**：上游为 `LightSource` 原生增加 `fetchNext` 方法或插件扩展点。
- **可完全退出条件**：不再使用后端收藏失效追踪能力。
