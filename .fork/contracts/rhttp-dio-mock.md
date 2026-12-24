# 定制功能行为契约：rhttp-dio-mock

- **标题**：rhttp 与 dio_compatibility_layer 本地 Mock 依赖覆盖（已退出）
- **侵入等级**：`L4`（因底层网络传输语义从 Rustls `rhttp` 变为标准 Dio `IOHttpClientAdapter`）
- **状态**：`retired`（同步 `0.9.114` 时按“问题优先”原则切回上游 `rhttp 0.18.0`，移除 `lib/custom/mocks/` 与对应 `dependency_overrides`；待 Android 虚拟机/真机验收通过后闭环）
- **关键等级**：`load_bearing: false`
- **负责人**：ryan
- **关联 Manifest**：`.fork/manifest.yaml` -> `rhttp-dio-mock`
- **迁移来源**：`docs/merge/rhttp-mock-merge-guide.md`、commits `984bbab1` / `d4330563` / `1786363d`

---

## 1. 业务目标与非目标

- **目标**：完全跳过 Rust `rhttp` 客户端的本地/CI 构建负担，并规避 Android 上底层 Rustls 引发的证书吊销校验失败（`InvalidCertificate(Revoked)`），将底层 HTTP 调用统一桥接为 Dio 原生 `IOHttpClientAdapter`。
- **非目标**：不修改上游业务文件中的 `import 'package:rhttp/rhttp.dart';` 调用点，不在 Mock 中重新实现 Rustls 或 ECH 协议。

## 2. 必须保留的不变量（Invariants）

- **MUST**：`pubspec.yaml` 的 `dependency_overrides` 必须保留 `rhttp: { path: ./lib/custom/mocks/rhttp }` 与 `dio_compatibility_layer: { path: ./lib/custom/mocks/dio_compatibility_layer }`。
- **MUST**：保留上游 `pubspec.yaml` 中原有其他 `dependency_overrides`（如 `permission_handler_apple: 9.4.10`）与 `dependencies` 升级。
- **MUST**：当上游调用 `package:rhttp/rhttp.dart` 新增类、构造函数或成员导致 `flutter analyze` 报错时，优先在 `lib/custom/mocks/rhttp/lib/rhttp.dart` 中补齐空壳签名。
- **MUST_NOT**：同步上游时不得静默移除上述 `dependency_overrides` 或把上游业务文件批量改成直接引用 Dio。

## 3. 输入 / 输出与边界条件

| 场景 | 输入/前置条件 | 期望行为 | 失败/降级行为 |
|---|---|---|---|
| 正常解析与运行 | `flutter pub get` 应用覆盖 | `Rhttp.init()`、`RhttpCompatibleClient.create/createSync` 返回 Mock 实例，`ConversionLayerAdapter` 继承 `IOHttpClientAdapter` | 若缺少新签名，`flutter analyze` 报错并按第 2 节补齐 Mock |
| ECH / TLS / DNS 选项 | 上游传入 `enableEch`、`requireEch`、`tlsSettings`、`dnsSettings` | Mock 仅接收并忽略参数，继续使用标准 Dart `HttpClient` | **已知语义差异**：不具备 Rustls ECH 或自定义 DNS/TLS 行为，同步涉及 ECH/SNI 改动时须重点人工复核 |
| 开关关闭 | 撤销 `dependency_overrides` 并恢复 CI Rust 步骤 | 退回真实 `plugins/rhttp` 构建链路 | Android 可能重现 `InvalidCertificate(Revoked)`，需另行验证 |

## 4. 依赖的上游契约（Upstream Dependencies）

| 上游目标（文件/符号/配置） | 依赖类型 | 期望契约 | 上游变动时的潜在静默冲突 |
|---|---|---|---|
| `pubspec.yaml:dependency_overrides` | config | 可继续通过本地 path override 劫持 `rhttp` 和 `dio_compatibility_layer` | 合并冲突时误删 override，导致重新触发 Rust 编译或构建失败 |
| `lib/network/pixez_network_settings.dart` | signature | 仅依赖 Mock 已声明的 `ClientSettings`/`TlsSettings`/`DnsSettings` 字段 | 上游新增 ECH/DoH/代理字段时，Mock 会缺成员或静默忽略新安全行为 |
| `lib/er/hoster.dart:Hoster.createDioClient` | signature | 通过 `ConversionLayerAdapter(compatibleClient)` 绑定 Dio adapter | 上游改用非 Dio 客户端或直接读取 `rhttp` 内部响应类型 |
| `lib/network/api_client.dart` | signature | 保留兼容客户端接口使用方式 | 上游若直接调用 Rust API，需要评估补齐或升级本补丁 |

## 5. 验证方式

| 用户入口或触发事件 | 调用链与接入点 | 用户能观察到的结果 | 禁用定制后的对照结果 |
|---|---|---|---|
| 应用启动与网络请求 | `pubspec.yaml` -> `lib/custom/mocks/rhttp` / `dio_compatibility_layer` -> `IOHttpClientAdapter` | 无需 Rust 工具链即可解析依赖、静态分析通过并完成网络请求 | 需 Rust 工具链编译 `plugins/rhttp`，Android 端可能出现证书吊销错误 |

- **自动化检查**：`flutter pub get && flutter analyze`
- **合并冲突处理**：
  1. `pubspec.yaml` 保留上游 `dependencies` 更新及原有其他 override，并保留 `rhttp` 与 `dio_compatibility_layer` 路径映射。
  2. 若 `flutter analyze` 报 `rhttp` 缺少成员，在 `lib/custom/mocks/rhttp/lib/rhttp.dart` 补齐签名。
  3. 同步时重点审查上游 `ech` / `doh` / `rhttp` 相关提交，明确告知用户 Mock 会忽略相应能力。
- **手工验证步骤**：在 Android 真机/模拟器验证 API 请求、图片加载与 SSL 证书校验是否正常。

## 6. 降级与退出条件（Retirement Trigger）

- **可降级条件**：上游提供官方纯 Dart/Dio 网络后端切换开关，使本补丁从 L4 依赖劫持降级为 L0 配置。
- **可完全退出条件**：上游修复或移除 Rustls `InvalidCertificate(Revoked)` 问题，且团队愿意恢复 Rust 工具链构建。
