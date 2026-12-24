# 定制功能行为契约：upstream-merge-cleanup

- **标题**：上游合并残留未使用 import 清理（待退出）
- **侵入等级**：`L4`（直接修改上游网络层文件）
- **关键等级**：`load_bearing: false`
- **负责人**：ryan
- **关联 Manifest**：`.fork/manifest.yaml` -> `upstream-merge-cleanup`
- **迁移来源**：commit `2db6cbac`

---

## 1. 业务目标与非目标

- **目标**：记录 `2db6cbac` 在合并 `origin/master`（`a8c48c9b`）后移除的两处未使用 import（`lib/network/api_client.dart`、`lib/network/pixez_network_settings.dart`），避免 `forker delta` 出现未登记差异。
- **非目标**：不承担任何业务语义修改；后续同步上游时优先采纳上游版本。

## 2. 必须保留的不变量（Invariants）

- **MUST**：下次同步上游时核对这两行 import，若上游已移除或重新使用对应符号则直接采用上游并退出本条目。

## 3. 输入 / 输出与边界条件

| 场景 | 输入/前置条件 | 期望行为 | 失败/降级行为 |
|---|---|---|---|
| 静态分析 | `flutter analyze` | 无未使用 import 告警 | 若上游恢复引用而缺少 import，会导致编译失败，直接恢复上游 import |

## 4. 依赖的上游契约（Upstream Dependencies）

| 上游目标（文件/符号/配置） | 依赖类型 | 期望契约 | 上游变动时的潜在静默冲突 |
|---|---|---|---|
| `lib/network/api_client.dart` | signature | 当前不引用 `network_mode.dart` | 上游新增引用时须恢复 import |
| `lib/network/pixez_network_settings.dart` | signature | 当前不引用 `main.dart` | 上游新增引用时须恢复 import |

## 5. 验证方式

| 用户入口或触发事件 | 调用链与接入点 | 用户能观察到的结果 | 禁用定制后的对照结果 |
|---|---|---|---|
| 静态检查 | `flutter analyze` | 两文件无 unused_import 警告 | 可能出现两条 unused_import info/warning |

- **自动化检查**：`flutter analyze`

## 6. 降级与退出条件（Retirement Trigger）

- **可完全退出条件**：下次同步上游核对后，转为 `upstreamed` 或 `retired`（采纳上游版本，不在 Fork 中长期携带这两行噪声差异）。
