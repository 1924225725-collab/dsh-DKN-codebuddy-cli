# 更新记录 / Changelog

## 1.0.9 — DSH 0.3.0-rc.4 兼容补丁

- 仅调整兼容声明：`engines.dsh` 与 7 个 DSH peer 依赖在原有白名单末尾追加精确 `0.3.0-rc.4`（保留全部旧版本）；运行时代码未改动，仅诊断里的 `pluginVersion` 跟着升到 1.0.9。
- 依据官方升级指南核对：`README.md` 索引中最新的迁移节仍是 `v0.3.0-rc.2`（描述 rc.2 → rc.3），**不存在 `v0.3.0-rc.3` 一节**，即官方未列出 rc.3 → rc.4 的任何破坏性变更，故本补丁为纯声明更新。
- 症状回顾：DSH 升到 0.3.0-rc.4 后插件 1.0.8 的 `engines.dsh` 白名单止于 `0.3.0-rc.3`，插件被判定 incompatible 而拒载。
- Metadata-only compatibility patch: append exact `0.3.0-rc.4` to `engines.dsh` and all seven DSH peer dependencies, keeping every previously listed version; runtime code unchanged apart from the diagnostics `pluginVersion` bump. The official upgrade-guide index lists no `v0.3.0-rc.3` section, meaning no migration item is documented for rc.3 → rc.4, and no surface this plugin uses changed.

## 1.0.8 — DSH 0.3.0-rc.3 兼容补丁

- 仅调整兼容声明：`engines.dsh` 与 7 个 DSH peer 依赖在原有白名单末尾追加精确 `0.3.0-rc.3`；运行时代码未改动，仅诊断里的 `pluginVersion` 跟着升到 1.0.8。
- 依据官方升级指南核对：`v0.3.0-rc.2/` 目录（rc.2 → rc.3）只有 4 条变更——Chat 预设省略工作目录行并收窄工具、Computer Use 默认提供内置 computer-use 技能、CUA 默认开启、CUA 原生构建产物清理，均不触及本插件使用的表面（LlmAdapter 导出、attachments 服务、客户端注入槽位均未变），故本补丁仍为纯声明更新。
- 症状回顾：DSH 升到 0.3.0-rc.3 后 `dsh plugin list` 报 `Plugin dsh-dkn-codebuddy-cli@1.0.7 is incompatible with dsh 0.3.0-rc.3`，profile 启动直接拒载该插件行。
- Metadata-only compatibility patch: append exact `0.3.0-rc.3` to `engines.dsh` and all seven DSH peer dependencies; runtime code unchanged apart from the diagnostics `pluginVersion` bump. Audited the official `v0.3.0-rc.2` upgrade guides (rc.2 → rc.3): all four items concern the Chat preset and Computer Use, none touches this plugin's surfaces.

## 1.0.7 — DSH 0.3.0-rc.1 / rc.2 兼容补丁

- 仅调整兼容声明：`engines.dsh` 与 7 个 DSH peer 依赖新增精确 `0.3.0-rc.1` 与 `0.3.0-rc.2`，保留全部原有版本；cordis 放宽为 `^4.0.5 || ^4.2.0`，react 放宽为 `^18.2.0 || ^19.0.0`（0.3.0 客户端运行 React 19）。运行时代码未改动。
- 依据官方升级指南核对：0.2.2-rc.5 → 0.3.0-rc.2 各版破坏性变更不触及本插件使用的表面（dsh-llm 仍导出 LlmAdapter、ctx.attachments 图片服务仍在、schemastery 3.20.0 满足 ^3.18.5；rc.1→rc.2 唯一变更为 CUA 原生构建产物清理），故本补丁为纯声明更新。
- 已在桌面端 DSH 0.3.0-rc.1 + CLI 2.190.0 实测加载通过（重启后插件条目 active）；0.3.0-rc.2 的放宽为同链路本地补丁，重启验证后生效。
- Metadata-only compatibility patch: add exact `0.3.0-rc.1` and `0.3.0-rc.2` support to `engines.dsh` and all seven DSH peer dependencies; widen cordis to `^4.0.5 || ^4.2.0` and react to `^18.2.0 || ^19.0.0` (0.3.0 clients run React 19). Runtime code unchanged. Audited the official upgrade guides: no breaking change between 0.2.2-rc.5 and 0.3.0-rc.2 touches the surfaces this plugin uses (the only rc.1→rc.2 item is CUA native build-output cleanup); schemastery 3.20.0 still satisfies ^3.18.5. Verified loading on desktop DSH 0.3.0-rc.1 + CLI 2.190.0; the rc.2 widening is a same-path local patch pending restart verification.

## 1.0.6 — DSH CLI 2.188.1+ structured_output 兼容修复

- 修复 DSH CLI 2.188.1 起（含 2.190.0）structured_output 全部失效的问题：新版 CLI 在 execute 时把模型的原始提交直接对 `--json-schema` 校验、不再拆包装层，而 `--tools structured_output` 生成的工具 schema 要求 `{"data":{...}}` 包装形提交；旧提示词又让模型提交根级裸形，两者组合必然校验失败，最终报「官方 CLI 未返回原生 structured_output 结果」。2.187.0 及更早版本未实际启用该校验，故此前不受影响。
- 兼容补丁（国内/国际两通道同步）：`--json-schema` 换成 `{properties:{data:…},required:['data'],additionalProperties:false}` 包装形；系统提示词改为要求模型提交 `{"data":{"text":"…","toolCalls":[]}}`；`parseStructuredResponse` 头部新增单键 `data` 自动拆包，同时兼容新旧 CLI 的裸形与包装形提交；诊断信息新增 `unwrapped-data-envelope` 标记便于排查。
- 已在桌面端 DSH 0.2.2-rc.5 + CLI 2.190.0 + hy4-flash (free) 实测验收，调用恢复正常。
- Fix structured_output breakage with DSH CLI 2.188.1+: the new CLI validates the model's raw submission against `--json-schema` without unwrapping, while the structured_output tool schema requires a `{"data":{...}}` envelope, making every call fail with "no native structured_output". This patch (applied to both CN and INTL channels) wraps the JSON schema, updates the system prompt, and auto-unwraps a single-key `data` envelope in `parseStructuredResponse`, remaining compatible with both old and new CLI shapes. Verified on desktop DSH 0.2.2-rc.5 + CLI 2.190.0 with hy4-flash (free).

## 1.0.5 — DSH 0.2.2-rc.5 兼容补丁

- 仅调整兼容声明：`engines.dsh` 与 7 个 DSH peer 依赖新增精确 `0.2.2-rc.5`，保留全部原有版本；运行时代码未改动。
- 版本号提升至 1.0.5；CHANGELOG 与多账号指南同步标注 rc.5。安装包归档已清除所有者名称，文件结构与 1.0.4 一致。
- 本补丁未在桌面端人工验收。升级前请备份现有配置，安装后重启并核对运行版本为 1.0.5。
- Metadata-only compatibility patch: add exact `0.2.2-rc.5` support to `engines.dsh` and all seven DSH peer dependencies. Runtime code unchanged. Desktop acceptance was not performed.

## 1.0.4 — DSH 0.2.2-rc.1 兼容

- engines.dsh与7个DSH peer依赖增加精确0.2.2-rc.1支持，保留已有rc.2–rc.5支持。
- 依据官方npm实际发布包核对模型、工具、附件、配置表单与侧栏协议；保持原区域/账号/图片请求逻辑。GitHub对应版本标签尚未出现，不将alpha源码作为rc.1依据。
- Add explicit DSH 0.2.2-rc.1 support while retaining the previously supported 0.2.1 release candidates. Audit the actual official npm artifacts rather than treating GitHub alpha sources as rc.1. Actual desktop acceptance remains pending.


## 1.0.3 — DSH rc.5 兼容

- 兼容声明补齐DSH 0.2.1-rc.4与rc.5，保留rc.2/rc.3。全部DSH peer依赖同步声明。
- 对照官方rc.3/rc.5完整源码核对模型、附件、配置、侧栏和布局接口；本插件使用的接口无实现变化，区域调用、图片和账号策略沿用1.0.2。
- Add explicit DSH 0.2.1-rc.4/rc.5 compatibility while retaining rc.2/rc.3. Audited official source contracts; installed desktop rc.5 acceptance remains pending.


## 1.0.2 — 多账号 CLI 兼容

- 国内与国际多账号管理增加官方 npm/Node CLI 2.177.0，保留2.174.0兼容；其他版本仍需核查。
- 登录脚本绑定生成时检测到的CLI版本，运行时版本变化需重新生成命令。
- 移除多账号标题中的预览标记，保留真实双账号登录、刷新与扣费归属未验收说明。
- Support official npm/Node CLI 2.177.0 alongside 2.174.0 for both regions. Pin generated sign-in scripts to the inspected version; keep real dual-account sign-in, refresh and billing validation limits explicit.


## 1.0.1 — 反馈流程优化 / reporting workflow

- 必填精简为问题简述、实际结果、上下文截图；所有输入分为红色#必填、黄色#最好填、普通色#可选，非必填材料缺失只作证据提示、不阻止生成。
- 日志随反馈页进入自动读取，导出前更新快照；日志查看/导出/失败采集集中到反馈页，不必先导出再选择本地文件。
- 保留可选本地诊断JSON替换，核验格式/大小/区域及重复ID；旧文件无区域时需确认，替换与自动源互斥，可一键恢复。新诊断导出标记区域。
- 原生长下拉改为页面内可搜索记录列表，优先显示故障、可展开其他记录；跟随深浅主题，避免浅色文字叠在白色弹层上。
- 国内国际分别保留表单、日志来源和材料。原模型、工具、账号、图片处理策略及旧1.0.0固定包保留；本地验证不代表实际DSH宿主验收或GitHub发布。
- Require only a summary, actual result and context screenshot. Mark required/recommended/optional with red/yellow/normal #. Collect logs automatically and integrate existing log tools. Support validated, region-safe local JSON replacement without merging sources.
- Replace the native popup with a searchable, theme-aware in-page list. Preserve independent regional drafts and inference/tool behavior.

## 1.0.0 — 本地整合版 / local unified build

- 整合版新名称 dsh-DKN-codebuddy cli，包名 dsh-dkn-codebuddy-cli，版本从1.0.0重新开始；旧独立插件、固定安装包及提供方/账号/日志兼容标识不改名。
- 配置页新增“问题反馈”板块，两区域分别填写描述、选择诊断事件、附上下文截图和脱敏对话/工具日志；强制补齐必要文字和截图，无法取得ID时可说明原因。
- 预览并确认后本地生成ZIP，包含问题说明、版本/安全配置摘要、匹配调用、近期诊断、用户材料及SHA-256清单；明示缺失、旧版本和仍在运行的调用，不把其他日志当作本次故障。
- 原始失败样本需主动选择且只附精确ID匹配的已有样本，含图请求原始回复仍排除；不自动采集、重试、读凭据或上传，模型与工具执行逻辑不变。
- 截图本地解码后重新编码PNG移除元数据，提供文本常见密钥遮盖、附件大小限制和逐项确认；图片像素及其他隐私仍需用户自行检查打码。
- 页面和反馈包提示加入QQ群1095591284，联系群主私发。本轮仅本地打包，未安装到用户DSH或发布GitHub，本条不代表已上线。
- Add regional issue-report forms with required context screenshots, reproduction details, exact diagnostic-ID matching and explicit evidence gaps. Locally prepare a reviewable ZIP with hashes, safe runtime facts, recent diagnostics and user-selected supplements.
- Raw samples require explicit opt-in and the exact event, excluding image replies. Preserve inference/tool execution. Strip screenshot metadata, mask common text secrets on a best-effort basis, and require review before download. Join QQ group 1095591284 to contact the owner; no automatic upload.

## 0.4.4 — 本地合并预览 / local unified preview

- 国内0.4.3与国际0.2.2合并为一个安装包，保留两个提供方及原配置入口ID。
- 一个侧栏配置入口，国内/国际页内切换；六个功能板块统一布局，区域草稿、账号动作、目录、用量、诊断与导出各自独立。
- 共用相同的CLI启动定位、文字恢复及用量归一化模块。保留两区域图片流/解析策略、账号目录/模型前缀及20/24MiB输入限制。
- 国内默认调用和生成的登录命令不继承外部国际配置目录；使用过该环境变量的用户可显式恢复原配置目录。不修改系统环境或用户登录文件。
- 补齐国际诊断字段的专用展示、控制事件统计、24MiB说明及带区域的日志导出文件名。
- Combine the China 0.4.3 settings UI and existing regional adapters in one package, preserving separate providers/configuration identities, caches, statistics, diagnostics, image protocols and account namespaces.
- Reuse three identical pure helpers; retain region-specific transport logic. Prevent inherited foreign config directories in default China calls/login commands, with explicit migration guidance.
- Add same-process isolation tests and unified browser fixtures. Actual installed DSH/profile/session migration and official model calls remain unverified; this is not a GitHub publication or a fix for unresolved upstream incidents.
