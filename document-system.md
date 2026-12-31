---
name: core-document-system
description: '在新会话开始、文档冲突、修改规则或调整文档体系时使用。'
---

# 文档体系

## 适用

新增/修改规则、拆分专题、调整校验脚本时先读。

## 关键结论

规则源唯一在规则仓的主题子仓；使用侧只挂载规则并生成规则文档，不复制正文；发现靠索引；规则校验必须通过。

## 每次需求

1. 先读生成的规则文档与按需索引，按规则 `description` 判断本需求涉及的专题。
2. 读命中专题正文；冲突先改规则再执行，未覆盖先补规则（最迟与实现同轮）。
3. 规则/文档改动后运行规则校验。

## 新会话与安装初始化

- 新会话、上下文压缩、会话恢复或发现遗漏时，先校验规则与规则文档索引；缺失或过期时运行规则构建器重建。
- 生成的入口规则文档常驻系统提示；按需索引不计入正文预算（默认 16 KB）。
- 规则文档由规则构建器按配置的 `sources` 生成；入口文件不再加入忽略列表。受版本控制的最小引导 `AGENTS.md` 由 `rules.minimalBootstrap`（默认 `true`）管理：构建前对 Git 跟踪且 index 内容为最小引导的输出设置 `skip-worktree`，以 Git index 的 `S` 状态记录配置，后续不再重复设置；设为 `false` 时关闭自动设置、清除已有标记并同步关闭最小引导提交保护。
- 根仓与子仓统一使用同一份规则配置格式，不读取旧配置路径。

## 文档源模型

- 文档体系内所有文档（`README.md` 与 `AGENTS.md` 例外）都必须有合法 frontmatter，且仅允许 Agent Skills 字段：`name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools`；规则文档至少提供 `name` 与 `description`，`name` 推荐英文 kebab-case、可按语言本地化且不能包含空白/路径分隔符/控制字符，`metadata` 仅接受字符串键值。
- 非规则文档由外置索引源产生，同样遵循上述 frontmatter 字段；通过 `metadata.relatedRules`（逗号或空白分隔的规则 ID/name）或 source 级 `relatedRules` 关联规则，必须无孤儿、无未知规则 ID；`metadata.updated`、`metadata.source`、`metadata.verify` 供记录使用，当前构建器不强制 `record` 必填。迁移期旧中文规则 ID 通过内置别名解析到新英文 ID。
- `description` 是判断是否读取专题的唯一触发依据；禁止用手写改动面矩阵、额外可见性提示等形成第二触发源；首屏结论建议前置，不作格式强制。
- `sources` 每项为 `{ name, desc?, glob, exclude?, inline?, custom?, optional?, index?, relatedRules? }`；`name` 全局唯一；`kind` 已移除，文档是否外置索引由 source 是否配置 `index` 决定。
- 跨语言适配：默认配置使用英文规范 ID/路径/glob 且不依赖 `name` 跨语言匹配；规则配置可选 `locale`、`selectorAliases`（规范 ID/路径/glob → 当前语言实际选择器，支持一对多）与 `pathAliases`（规范路径 → 实际路径，作用于 `always`/`inline`、source `glob`/`exclude`/`index` 与 `relatedRules`）；先匹配英文规范选择器，未命中再展开别名与内置旧中文 ID 兼容映射，禁止隐式扫描其他语言目录。
- 外置索引非规则源必须提供 `desc` 与 `index` 生成索引路径，不支持 `inline` / `custom`；非规则文档不进入规则索引、不参与 `always`，也不得作为 `custom` target。
- 非规则文档不抢占规则索引层级：构造器在对应规则索引条目下生成关联指针；生成索引文件保持独立、按需读取，包含触发说明、基准目录与关联信息。
- 非规则文档区分共享与本机：跨设备通用的当前实现、接口、流程与状态放 `docs/reference|runbooks|records|archive` 并提交；设备路径、账号、环境差异、本机状态等本机专属内容放 `docs/reference.local|runbooks.local|records.local`，不提交且加入本机 ignore；共享文档不得写本机专属内容。
- 默认非规则源为共享 `项目参考`（`docs/reference/**/*.md` → `docs/reference/index.md`）、`操作手册`（`docs/runbooks/**/*.md` → `docs/runbooks/index.md`）、`项目记录`（`docs/records/**/*.md` → `docs/records/index.md`）、`归档`（`docs/archive/**/*.md` → `docs/archive/index.md`），以及本机 `本地参考`、`本地手册`、`本地记录`（路径同名前缀加 `.local`，索引为对应目录下 `index.md`）；均 `optional: true`。
- 非规则生成索引是构建产物，不是源文档：所有配置的 `index` 路径自动排除出扫描（落在 `glob` 内也不会被当作文档读入），共享索引应加入忽略列表，不得手写；需要更换路径时显式配置 `index`。
- `glob` 命中的 Markdown 统一处理；`inline` 支持整组或按文档 ID／路径／glob 选择器内联；命中 `inline` 的文档默认从常规扫描与按需索引排除，不依赖手写 exclude；规则源其余条目进入按需索引。
- 文档 ID 由 glob 通配符匹配的路径段组成，去掉 `.md`；固定字面目录不进 ID；每组装一个绝对基准目录。
- `glob` / `exclude` 只允许仓库内路径，禁止 `..` 与越界。
- 默认源包含项目说明、公共规则（默认 `inline` 选择器包含 `core/task-execution`、`core/knowledge-capture`）、项目定制、私有规则、项目规则、项目规则定制、本地说明、本地规则，以及共享/本机非规则源；缺失不报错。规则源仓库使用 `**/*.md` 并排除 README/AGENTS。
- `always` 支持文档 ID 与仓库内路径，只作用于规则文档，按 ID 命中所有同 ID 文档；未命中跳过；命中 `always` 的规则自动从按需索引排除；与 `inline` 冲突或指向非规则文档时报错。
- 生成顺序固定：生成说明 → 必读门禁 → inline 正文 → 规则按需索引；非规则文档的关联指针附在对应规则条目下，不生成独立的文档总入口。
- 正文预算默认 16 KB，超限时构建与校验直接失败，不截断；索引不计入正文预算。`rules.totalLimit` 默认 32 KB 限制生成文档总大小（含索引与关联指针），`rules.indexLimit` 默认 120 限制规则索引条目数；`rules.purity: true` 时规则文档出现状态/记录性标记（如当前实现、待实现、待办、未接入、日期、最后更新）失败。
- 非规则源 `index` 必须是仓库内 `.md` 相对路径；`build` 同时原子写入规则文档与非规则生成索引，`check --only agents` 校验索引缺失/过期，`--workspace` 同步嵌套仓库；生成索引路径自动排除出扫描。

## 文档分层

- 公共规则：规则仓主题子仓，跨项目共享。
- 项目定制与私有规则：项目定制层只写与公共规则同名同 ID 的差异；私有规则存放不能公开的完整规则。
- 项目独立规则：项目说明与项目专题目录，可选且缺失不报错；只写本仓真实差异，禁止为过门禁批量生成模板规则或复制通用规则。
- 本机规则：本机说明与本机专题目录，不提交。

## 读取顺序

公共规则 → 项目定制 → 私有规则 → 项目独立规则 → 项目规则定制 → 本机规则。越具体越优先，项目红线不被本机覆盖。

## 规则定制

- 定制源通过 `custom` 显式标记；`custom: true` 默认对应 `公共规则`，`custom: { target: '<source name>' }` 指向非定制、非外置索引且有条目的规则源。
- 定制文件与 target 规则同 ID，`description` 严格为 `项目差异：` + target `description`；正文只写差异。
- target 源可含 `inline` 选择器；custom 源自身不得配置 `inline`。target 规则被 inline 时，同 ID 定制差异自动随 target 内联生效，从常规扫描与按需索引排除；整组 `inline: true` 源仍不作为 custom target。
- 定制源有命中条目时，在按需索引下集中生成一行「source ↔ target」强制绑定文本；同名 ID 在 `always` 时两份文档同时写入门禁；非 inline 定制保持原索引与绑定行为。
- `custom` 与 `inline` 互斥；目标不存在、是定制源、是整组 inline 源或外置索引源时报错。

## 归属判定

- 先判影响范围：跨项目通用 → 公共规则；跨仓项目共性与不能公开的规则 → 项目定制／私有规则；仅本仓 → 项目独立规则；仅本机 → 本机规则。非规则文档同样先判共享与本机：跨设备通用放共享目录，设备或环境强相关放 `*.local` 本机目录。知识分类、分层与落库步骤统一按 `core/document-maintenance` 执行。
- 文档发现由生成索引负责，不依赖 README 登记；README 只写定位、使用与引入说明。
- 文档冲突：具体层优先于通用层，项目红线不被本机覆盖；规则、参考、手册、记录、归档按生命周期流转，经验默认落一个主文档并随复用升级。

## 校验

规则校验覆盖配置解析、文档存在与链接、frontmatter、源匹配、ID 与 name 唯一、inline/always 选择器与 locale 别名解析、冲突与索引自动排除、外置索引源 `index` 与 `relatedRules`（无孤儿/无未知规则 ID）、生成索引自排除与非扫描、定制配对与绑定信息、正文/总大小/索引条目预算与可选纯度检查；`optional` 源的内联选择器未命中不报错，非 `optional` 源未命中报错；任何错误直接失败。
