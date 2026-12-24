# 定制功能行为契约：novel-mirroring

- **标题**：小说镜像加速、自动入队与失败回退
- **侵入等级**：`L3`
- **关键等级**：`load_bearing: true`
- **负责人**：ryan
- **关联 Manifest**：`.fork/manifest.yaml` -> `novel-mirroring`
- **迁移来源**：commits `6e065f17`、`55f9650d`、`f2660df3`、`25964eba`、`697bdabc`

---

## 1. 业务目标与非目标

- **目标**：支持小说列表展示已镜像标识、阅读页自动入队镜像任务、上游加载失败时自动回退镜像详情与正文，以及通过 `MirrorListPage` 管理与强制以镜像源打开小说。
- **非目标**：不修改 `NovelStore` 的正文解析实现，不改变关闭同步时的小说默认加载流程。

## 2. 必须保留的不变量（Invariants）

- **MUST**：`NovelViewerPage.forceMirrorSource` 默认值必须为 `false`，保证上游所有既有跳转入口行为不变。
- **MUST**：`NovelAutoMirrorService.enqueueIfEnabled` 仅在 `SyncConfig.enabled && SyncConfig.autoMirrorNovels && SyncConfig.serverUrl.isNotEmpty` 时调用后端入队，并在内存做去重，失败时移除去重记录以便下次重试。
- **MUST**：同步未启用时，`NovelMirrorBadge` / `NovelMirrorListTile` 渲染为空、`NovelMirrorStatusCache` 不发请求。
- **MUST_NOT**：禁止在小说未打开或开关关闭时主动发起自动镜像请求。

## 3. 输入 / 输出与边界条件

| 场景 | 输入/前置条件 | 期望行为 | 失败/降级行为 |
|---|---|---|---|
| 正常打开小说 | `forceMirrorSource == false` | 走上游 `_novelStore.fetch()`，并按开关异步调用 `NovelAutoMirrorService.enqueueIfEnabled` | 异常时由 `novel_store.dart` 回退镜像并提示“已切换到镜像加速” |
| 从镜像列表打开 | `forceMirrorSource == true` | 跳过官方请求直接调用 `NovelMirrorService.fetchFromMirror` | 失败写入 `store.errorMessage` |
| 列表标识刷新 | `NovelLightingList` 构建条目 | 300ms 防抖、每批 200 个调用 `/api/pixez/novels/mirror/batch` | 静默忽略 |

## 4. 依赖的上游契约（Upstream Dependencies）

| 上游目标（文件/符号/配置） | 依赖类型 | 期望契约 | 上游变动时的潜在静默冲突 |
|---|---|---|---|
| `lib/page/novel/viewer/novel_store.dart:NovelStore` | schema | 允许外部通过 `runInAction` 写入 `errorMessage`/`bookedOffset`/`novelTextResponse`/`spans`/`novel` 并调用 `fetchOffset()` | 上游私有化字段或改用 Riverpod/Notifier 时需同步适配 `NovelMirrorService` |
| `lib/page/novel/viewer/novel_store.dart:buildSpans` | signature | 维持可传入 `compute` 的顶层函数签名 | 签名变化会导致 `NovelMirrorService` 编译或运行时失败 |
| `lib/models/novel_web_response.dart:NovelWebResponse` | schema | 兼容 Pixiv `webview/v2/novel` JSON | 上游新增必填字段时镜像反序列化失败 |

## 5. 验证方式

| 用户入口或触发事件 | 调用链与接入点 | 用户能观察到的结果 | 禁用定制后的对照结果 |
|---|---|---|---|
| 小说列表 | `novel_lighting_list.dart` -> `NovelMirrorStatusCache` | 已镜像小说显示绿色云朵标识 | 无标识 |
| 小说阅读页 | `novel_viewer.dart` -> `NovelAutoMirrorService` / `NovelMirrorBadge` / `NovelMirrorListTile` | 自动入队（受开关控制）、显示状态与菜单、支持强制镜像源 | 无自动入队、徽章与菜单 |
| 小说加载异常 | `novel_store.dart:fetch` -> `NovelMirrorService.fetchFromMirror` | 若有镜像则回退加载成功 | 显示上游错误信息 |

- **自动化检查**：`flutter analyze && flutter test`

## 6. 降级与退出条件（Retirement Trigger）

- **可降级条件**：上游提供小说阅读页扩展菜单或自定义数据源抽象。
- **可完全退出条件**：不再使用 PixezServer 小说镜像能力。
