# DocCraft 现在可以作为无需启动 GUI 的桌面文档知识与写入引擎

# DocCraft 现在可以作为无需启动 GUI 的桌面文档知识与写入引擎

DocCraft 通过 **Model Context Protocol（MCP）over stdio**，向 Agent、Copilot 和其他 MCP 客户端提供本地文档解析、动态上下文检索、定位写入、全文重写及变更日志能力。

两个作用
1，给其他的 AI agent 提供动态上下文的本机文档作为 ai 上下文的能力，DocCraft支持的格式的文件可以直通过DocCraft mcp 配置来调用文档内容，而不必像传统的本地文件索引那样配置本地索引服务。

调用方不需要激活 DocCraft 窗口，也不需要自行解析 Office、PDF 或 OFD 文件。所有工具均通过文件绝对路径定位文档；文件不需要预先在 GUI 中打开。

2，通过 mcp作为 agent 操作、改写、修改文件，通过DocCraft编辑引擎来执行内容的增删改的写入操作。

> 本文描述当前已经实现并通过测试的 `doccraft-mcp` 接口。`agent-protocol.md` 是早期 DCAP 设计草案，不是本文接口的使用说明。

## 1. 能力概览

- 无界面运行：默认使用 Qt `offscreen` 平台，不创建窗口、Dock 图标或应用激活。
- 本地处理：解析和 BM25 检索均在本机执行，不依赖模型服务或网络。
- 动态上下文：按相关度降序返回，默认 3 条；每条摘要最多 200 字符、300 tokens。
- 智能拼接：根据意图和可选文本片段生成可直接注入提示词的上下文。
- 定位写入：支持 segment、单元格、PDF/OFD 页码及坐标。
- 全文重写：支持 TXT、MD、HTML、DOCX、XLSX、CSV、PDF、OFD。
- 写入保护：支持 SHA-256 乐观并发检查、写前备份和变更日志。
- 写后刷新：强制重建对应文件的检索索引，避免继续返回旧内容。
- 批量集合：对显式文件列表建立不可变快照，使用全集合 BM25 统计进行全局排序。
- 快照引用：完整 segment 持久化，源文件后续修改或删除不影响旧快照回读。
- 异步索引：支持任务进度、逐文件检查点、取消及进程重启后的恢复；任务运行时不阻塞 `ping` 或其他工具。

## 2. 启动与客户端配置

### 2.1 可执行文件

安装用户无需编译：MCP 服务已随安装包内置在应用包中，安装后路径为：

```bash
/Applications/DocCraft.app/Contents/MacOS/doccraft-mcp
```

如果安装到了其他目录，把路径中的 `/Applications/DocCraft.app` 换成实际位置即可。检查版本和工具定义：

```bash
/Applications/DocCraft.app/Contents/MacOS/doccraft-mcp --version
/Applications/DocCraft.app/Contents/MacOS/doccraft-mcp --list-tools
```

不带参数运行时进入持续 stdio 服务；stdin 关闭后进程退出。

> 公开仓库不提供源码构建。请使用安装包内置的 `/Applications/DocCraft.app/Contents/MacOS/doccraft-mcp`。

### 2.2 MCP 客户端配置示例

不同客户端的配置字段可能略有差异，核心是启动 `doccraft-mcp`，并通过 stdio 通信：

```json
{
  "mcpServers": {
    "doccraft": {
      "command": "/Applications/DocCraft.app/Contents/MacOS/doccraft-mcp",
      "args": [],
      "env": {
        "QT_QPA_PLATFORM": "offscreen"
      }
    }
  }
}
```

`QT_QPA_PLATFORM=offscreen` 可显式指定无界面模式；未设置时，程序也会自行采用该默认值。

集合快照默认保存在 `QStandardPaths::AppDataLocation/collections`。需要隔离存储时，可在客户端 `env` 中设置 `DOCCRAFT_COLLECTION_ROOT` 为绝对目录；自动化测试应使用独立临时目录。

### 2.3 传输约定

- 协议：JSON-RPC 2.0。
- 帧格式：一行一个完整 JSON 对象，即 NDJSON；不要使用 `Content-Length` 帧头。
- 编码：UTF-8。
- stdout：只输出协议响应。
- stderr：诊断日志，客户端不应将其解析为 MCP 响应。
- 支持的 MCP 协议版本：`2024-11-05`、`2025-03-26`、`2025-06-18`。
- 所有文档工具均要求绝对文件路径。

## 3. 初始化与发现工具

### 3.1 初始化

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"my-agent","version":"1.0"}}}
```

响应包含 `serverInfo`、`capabilities` 和服务说明。客户端随后可发送不期待响应的通知：

```json
{"jsonrpc":"2.0","method":"notifications/initialized"}
```

### 3.2 查询工具列表

```json
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
```

### 3.3 调用工具的统一形式

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "工具名",
    "arguments": {
      "path": "/absolute/path/document.md"
    }
  }
}
```

工具结果位于 `result.structuredContent`；`result.content` 同时提供文本形式。工具执行失败时通常返回 `result.isError=true`，协议本身的错误则使用 JSON-RPC `error` 字段。

## 4. 文件已打开与未打开时如何调用

两种状态的调用方式完全相同，都是传入绝对路径，不需要先调用“打开文档”。

| 文件状态 | Agent 调用方式 | 当前行为 |
|---|---|---|
| 已在 DocCraft GUI 打开 | 仍调用相同 MCP 工具并传该文件路径 | 读取磁盘上最后保存的版本 |
| 未在 DocCraft GUI 打开 | 直接传文件路径 | 服务自动解析、分段和建立索引，不启动 GUI |

### 4.1 已打开文件的读取

可以直接读取、检索和拼接上下文，但 GUI 中尚未保存的内存修改不会出现在 MCP 结果中。

### 4.2 已打开文件的写入

当前 MCP 是**以磁盘文件为中心**的服务，不是 GUI 实时会话服务。MCP 写入磁盘后，GUI 中旧的编辑缓冲如果随后保存，可能覆盖 Agent 的修改。

因此当前安全流程是：

1. 在 GUI 中保存并关闭该文档。
2. Agent 获取或确认磁盘文件版本。
3. 执行 MCP 写入。
4. 重新打开文件，或再次调用检索工具确认结果。

`expected_sha256` 可以防止 MCP 调用之间的磁盘版本冲突，但不能阻止 GUI 保存旧缓冲。

当前尚未提供已打开文档枚举、未保存快照读取、GUI 写入锁和自动重载接口。

## 5. 工具目录

| 工具 | 必需参数 | 可选参数 | 用途 |
|---|---|---|---|
| `doccraft_get_metadata` | `path` | — | 获取标题、作者、格式、大小、页数、segment 数、字符/token 统计等 |
| `doccraft_list_outline` | `path` | — | 获取 Markdown/HTML 标题或 PDF/OFD 页面目录 |
| `doccraft_search_context` | `path`、`query` | `limit` | BM25 动态检索，返回相关度排序的 segment 和摘要 |
| `doccraft_get_segment` | `path`，并提供 `segment_id` 或 `page` 之一 | — | 获取完整 segment，不受 200 字符摘要限制 |
| `doccraft_build_context` | `path`、`intent` | `snippet`、`limit` | 根据意图和片段拼接提示词上下文 |
| `doccraft_get_changelog` | `path` | — | 获取文件修订、文本快照和 MCP 写入日志 |
| `doccraft_rewrite_document` | `path`、`content` | `expected_sha256` | 全文重写支持的八种格式；父目录存在时可新建文件 |
| `doccraft_write_at` | `path`、`content`，以及对应格式的位置参数 | `expected_sha256`、`bounds` | segment、单元格或固定版式页面定位写入 |

原有 8 个单文件工具保持不变。批量文件提供以下 9 个集合/任务工具：

| 工具 | 必需参数 | 可选参数 | 用途 |
|---|---|---|---|
| `doccraft_create_collection` | `paths` | `name` | 同步解析文件列表并创建首个不可变快照 |
| `doccraft_list_collection` | `collectionId` | — | 获取集合信息、已发布快照及当前文档清单 |
| `doccraft_search_collection` | `collectionId`、`query` | `snapshotId`、`limit`、`cursor` | 在一个快照内进行全集合 BM25 检索 |
| `doccraft_build_collection_context` | `collectionId`、`intent`、`tokenBudget` | `snapshotId`、`snippet`、`limit`、`cursor` | 拼接跨文档、带引用且受 token 预算约束的上下文 |
| `doccraft_get_collection_segment` | `collectionId`、`snapshotId`、`documentId`、`segmentId` | — | 从指定快照读取完整 segment，不访问源文件 |
| `doccraft_get_collection_changelog` | `collectionId`、`fromSnapshotId`、`toSnapshotId` | — | 比较两个快照的新增、删除、修改、未变和失败文档 |
| `doccraft_start_index_job` | `collectionId`、`paths` | — | 异步建立并发布新快照，立即返回任务信息 |
| `doccraft_get_index_job` | `jobId` | — | 查询状态、进度、快照 ID 和逐文件错误 |
| `doccraft_cancel_index_job` | `jobId` | — | 请求在下一个文件边界取消，不发布未完成快照 |

`limit` 默认是 3，可设置为 1–20。单文件和集合检索结果均按 score 从高到低排列，集合分页使用确定性的 `nextCursor`。

参数命名保持兼容：单文件写入仍使用 `segment_id`、`expected_sha256`；集合工具使用 `collectionId`、`snapshotId`、`documentId`、`segmentId`、`tokenBudget`、`fromSnapshotId`、`toSnapshotId` 和 `jobId`。

## 6. 读取与动态上下文调用

### 6.1 获取元数据

```json
{"jsonrpc":"2.0","id":10,"method":"tools/call","params":{"name":"doccraft_get_metadata","arguments":{"path":"/Users/demo/report.docx"}}}
```

### 6.2 获取目录

```json
{"jsonrpc":"2.0","id":11,"method":"tools/call","params":{"name":"doccraft_list_outline","arguments":{"path":"/Users/demo/report.docx"}}}
```

### 6.3 动态检索

```json
{"jsonrpc":"2.0","id":12,"method":"tools/call","params":{"name":"doccraft_search_context","arguments":{"path":"/Users/demo/report.docx","query":"研发投入为什么增长","limit":3}}}
```

每个命中项包含：

- `segmentId`：后续获取原文或定位写入的标识。
- `page`：固定版式文档的页码；文本格式可为 0。
- `heading`：所属标题。
- `score`：BM25 相关度分数。
- `excerpt`：最多 200 字符、300 tokens 的摘要。

### 6.4 获取完整 segment

```json
{"jsonrpc":"2.0","id":13,"method":"tools/call","params":{"name":"doccraft_get_segment","arguments":{"path":"/Users/demo/report.docx","segment_id":"s2"}}}
```

PDF/OFD 也可按 1-based 页码获取：

```json
{"jsonrpc":"2.0","id":14,"method":"tools/call","params":{"name":"doccraft_get_segment","arguments":{"path":"/Users/demo/report.pdf","page":2}}}
```

### 6.5 智能上下文拼接

```json
{"jsonrpc":"2.0","id":15,"method":"tools/call","params":{"name":"doccraft_build_context","arguments":{"path":"/Users/demo/report.docx","intent":"分析研发支出增长原因","snippet":"研发投入和人员成本","limit":3}}}
```

返回的 `structuredContent.context` 可直接作为 Agent 或模型的文档上下文。没有相关命中时会回退到文档开头内容。

写入会改变 segment 内容和编号；下一次定位写入前应重新检索，不应长期使用写入前保存的 `segmentId`。

## 7. 定位写入

通用参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `path` | string | 绝对文件路径 |
| `content` | string | 写入内容 |
| `expected_sha256` | string，可选 | 期望的当前磁盘文件 SHA-256；不匹配时拒绝写入 |
| `segment_id` | string | TXT/MD/HTML/DOCX 必需；PDF/OFD 也可使用 |
| `cell` | string | XLSX/CSV 必需，例如 `B2` |
| `page` | integer | PDF/OFD 的 1-based 页码；未提供 `segment_id` 时必需 |
| `bounds` | number[4]，可选 | PDF/OFD 覆盖矩形 `[x,y,width,height]`，单位 pt，左上角原点 |

### 7.1 TXT、MD、HTML、DOCX：按 segment 写入

先通过检索获得 `segmentId`，再调用：

```json
{"jsonrpc":"2.0","id":20,"method":"tools/call","params":{"name":"doccraft_write_at","arguments":{"path":"/Users/demo/notes.md","segment_id":"s2","content":"由 Agent 替换后的段落。"}}}
```

DOCX 示例：

```json
{"jsonrpc":"2.0","id":21,"method":"tools/call","params":{"name":"doccraft_write_at","arguments":{"path":"/Users/demo/report.docx","segment_id":"s1","content":"第一段新内容\n第二行内容"}}}
```

### 7.2 XLSX、CSV：按单元格写入

```json
{"jsonrpc":"2.0","id":22,"method":"tools/call","params":{"name":"doccraft_write_at","arguments":{"path":"/Users/demo/report.xlsx","cell":"B2","content":"Agent 更新值"}}}
```

CSV 使用相同参数：

```json
{"jsonrpc":"2.0","id":23,"method":"tools/call","params":{"name":"doccraft_write_at","arguments":{"path":"/Users/demo/data.csv","cell":"C3","content":"包含,逗号的更新值"}}}
```

当前 XLSX 单元格写入目标是 `xl/worksheets/sheet1.xml`，即第一个工作表。

### 7.3 PDF、OFD：按页和坐标写入

```json
{"jsonrpc":"2.0","id":24,"method":"tools/call","params":{"name":"doccraft_write_at","arguments":{"path":"/Users/demo/report.pdf","page":2,"bounds":[72,96,360,48],"content":"Agent 页面覆盖文字"}}}
```

OFD 使用相同参数。也可省略 `page` 和 `bounds`，改为传检索返回的 `segment_id`；服务会定位到该 segment 所在页面。

### 7.4 带版本保护的写入

```json
{"jsonrpc":"2.0","id":25,"method":"tools/call","params":{"name":"doccraft_write_at","arguments":{"path":"/Users/demo/notes.md","segment_id":"s2","content":"仅在版本未变化时写入","expected_sha256":"前一次写入结果中的 revision"}}}
```

首次写入前如需版本保护，可由调用方计算当前磁盘文件 SHA-256，例如 macOS：

```bash
shasum -a 256 /Users/demo/notes.md
```

不执行版本检查时可省略 `expected_sha256`。

## 8. 全文重写

统一调用：

```json
{"jsonrpc":"2.0","id":30,"method":"tools/call","params":{"name":"doccraft_rewrite_document","arguments":{"path":"/Users/demo/notes.md","content":"# 新标题\n\n由 Agent 全文重写。"}}}
```

不同格式对 `content` 的约定：

| 格式 | 全文重写输入 |
|---|---|
| TXT、MD | 直接写源文本 |
| HTML | 完整 HTML 源文本 |
| DOCX | Markdown，包括标题、段落和表格 |
| XLSX | Markdown，推荐使用 GitHub 表格表达工作表 |
| CSV | CSV 源文本，支持引号、逗号和换行 |
| PDF、OFD | 纯文本；重新生成固定版式文档，不保留原页面布局 |

目标文件不存在时，只要父目录存在，`doccraft_rewrite_document` 会按扩展名新建文件，并在返回的 `structuredContent` 中带上 `created=true`。新建场景没有旧字节可备份，`previousRevision` 为空；`expected_sha256` 只能用于覆盖已有文件，新建时传入会被拒绝。`doccraft_write_at` 仍需已有文件，因为它要定位到已有 segment、单元格或页面。

XLSX 示例：

```json
{"jsonrpc":"2.0","id":31,"method":"tools/call","params":{"name":"doccraft_rewrite_document","arguments":{"path":"/Users/demo/report.xlsx","content":"| Name | Value |\n| --- | --- |\n| Revenue | 120 |"}}}
```

## 9. 写入结果与变更日志

成功写入的 `structuredContent` 包含：

- `operation`：`write_at` 或 `rewrite`。
- `changeId`：本次变更标识。
- `previousRevision`：写前 SHA-256。
- `revision`：写后 SHA-256，可作为下一次写入的 `expected_sha256`。
- `bytes`：写后文件大小。
- `format`：文档格式。
- `indexRefreshed`：已缓存索引是否成功重新打开。
- `created`：仅在 `doccraft_rewrite_document` 新建文件时返回 `true`。
- `segmentId` 或 `cell`：对应的定位信息。
- PDF/OFD 覆盖写入还会返回 `writeSemantics=non_destructive_overlay`。

查询变更日志：

```json
{"jsonrpc":"2.0","id":40,"method":"tools/call","params":{"name":"doccraft_get_changelog","arguments":{"path":"/Users/demo/notes.md"}}}
```

`mcpChangeCount` 表示 MCP 写入记录数，`entries` 同时包含文件修订、DocCraft 文本快照和 MCP 变更记录。每次成功写入前都会保存原文件字节备份，并记录操作、时间、位置、前后哈希和备份文件名。

## 10. 批量文件集合与不可变快照

集合用于“一组文件作为同一个知识库”的读取场景。`paths` 必须是显式绝对文件路径数组；服务不会展开目录或 glob，也不会因为文件已在 GUI 打开而读取其未保存缓冲。

### 10.1 创建集合

```json
{"jsonrpc":"2.0","id":50,"method":"tools/call","params":{"name":"doccraft_create_collection","arguments":{"name":"项目资料","paths":["/Users/demo/a.docx","/Users/demo/b.pdf","/Users/demo/c.md"]}}}
```

该调用**同步完成首次解析**，返回 `collectionId`、`snapshotId`、`currentSnapshotId`、`documents`、`errors` 和状态：

- `complete`：全部文件解析成功。
- `partial`：部分文件成功；可读文档仍可检索，失败原因按文件隔离在 `errors`。
- `failed`：没有可发布文档，不能作为当前可读快照。

每个就绪文档包含稳定的 `documentId`、源内容 SHA-256 `revision`、格式、路径和 segment 统计。`documentId` 由清理后的绝对路径计算；绝对路径中的符号链接别名会保留，与单文件及 PDF/OFD sidecar 的路径语义一致。解析前后都会校验源文件哈希，避免把已变化内容归入旧 revision。

集合及后续重建均以磁盘文件为准。单文件写入、GUI 写入或外部进程修改文件后，**不会自动改变已有集合**；需要调用 `doccraft_start_index_job` 显式生成新快照。

### 10.2 快照语义与全局检索

已发布的 `complete`/`partial` 快照不可变。`building`、已取消和失败快照不可查询，也不会替换当前快照。重新索引会产生新的 `snapshotId`，旧 `snapshotId + documentId + segmentId` 引用继续有效。

```json
{"jsonrpc":"2.0","id":51,"method":"tools/call","params":{"name":"doccraft_search_collection","arguments":{"collectionId":"collection-id","snapshotId":"snapshot-id","query":"研发投入","limit":3}}}
```

省略 `snapshotId` 时读取当前最新的可读快照。BM25 的文档数、词项文档频率和平均长度在整个集合上计算，不是把各文件独立 top-K 简单合并；相同查询和快照的分页顺序确定。响应包含 `hits`、`count`、`total` 和 `nextCursor`，将 `nextCursor` 作为下一次调用的 `cursor` 即可继续分页。

每个命中包含 `path`、`documentId`、`revision`、`segmentId`、`format`、`score` 和最多 200 字符/300 tokens 的 `excerpt`。

### 10.3 跨文件上下文与快照原文

```json
{"jsonrpc":"2.0","id":52,"method":"tools/call","params":{"name":"doccraft_build_collection_context","arguments":{"collectionId":"collection-id","intent":"比较各文件的研发成本","tokenBudget":1200,"limit":5}}}
```

`tokenBudget` 必须为大于 0 的整数，预算覆盖集合头、来源路径/引用和摘要。服务在全集合排序后进行摘要去重和来源多样性控制，返回：

- `context`：可直接注入提示词的文本。
- `sources`：实际采用的来源及定位信息。
- `usedTokens`：本次上下文估算 token 数，不超过预算。
- `truncated`：是否因预算或结果数量截断。
- `nextCursor`：继续获取更多来源时使用的游标。

需要完整原文时，使用检索命中的复合定位：

```json
{"jsonrpc":"2.0","id":53,"method":"tools/call","params":{"name":"doccraft_get_collection_segment","arguments":{"collectionId":"collection-id","snapshotId":"snapshot-id","documentId":"document-id","segmentId":"s2"}}}
```

完整 segment 已保存在快照中；此调用不会重新打开源文件，因此源文件修改、移动或删除后，旧快照内容仍可按原引用回读。

### 10.4 异步重建、取消与重启恢复

```json
{"jsonrpc":"2.0","id":54,"method":"tools/call","params":{"name":"doccraft_start_index_job","arguments":{"collectionId":"collection-id","paths":["/Users/demo/a.docx","/Users/demo/b.pdf","/Users/demo/c.md"]}}}
```

该调用立即返回 `jobId` 和目标 `snapshotId`，实际解析在后台顺序执行。查询进度：

```json
{"jsonrpc":"2.0","id":55,"method":"tools/call","params":{"name":"doccraft_get_index_job","arguments":{"jobId":"job-id"}}}
```

任务状态为 `queued`、`running`、`complete`、`partial`、`failed` 或 `cancelled`，并包含 `total`、`processed`、`completed`、`failed`、`nextIndex`、`errors` 和 `published`。每处理完一个文件就写入检查点；只有成功的 `complete`/`partial` 快照才原子发布并更新集合当前快照。

取消任务：

```json
{"jsonrpc":"2.0","id":56,"method":"tools/call","params":{"name":"doccraft_cancel_index_job","arguments":{"jobId":"job-id"}}}
```

取消在下一个文件边界生效，保留检查点但不发布未完成快照。进程异常退出后，新进程会恢复持久化的 `queued`/`running` 任务并从检查点继续；已请求取消的任务保持取消。后台任务运行期间，stdin 读取和 Qt 事件循环不会被解析循环占住，`ping`、单文件工具及其他集合查询仍可响应。

### 10.5 比较快照

```json
{"jsonrpc":"2.0","id":57,"method":"tools/call","params":{"name":"doccraft_get_collection_changelog","arguments":{"collectionId":"collection-id","fromSnapshotId":"old-snapshot-id","toSnapshotId":"new-snapshot-id"}}}
```

结果包含 `added`、`removed`、`changed`、`unchanged`、`failed` 及计数；修改项提供 `fromRevision` 和 `toRevision`。比较只读取两个快照，不扫描当前源文件。

### 10.6 集合存储

默认存储根为 `QStandardPaths::AppDataLocation/collections`，可用 `DOCCRAFT_COLLECTION_ROOT` 覆盖。每个集合包含：

- `collection.json`：集合元数据和 `currentSnapshotId`。
- `<snapshotId>/manifest.json`：不可变快照清单及逐文件状态。
- `<snapshotId>/segments/<documentId>.json`：该文档的完整 segment。
- `jobs/<jobId>.json`：任务状态、检查点、取消标记和错误。

当前提供的是**批量读取与索引**，没有批量写入工具；写入仍通过 8 个单文件工具逐文件执行。

## 11. 推荐 Agent 工作流

### 11.1 检索后定位修改

1. `doccraft_search_context`：根据用户意图查找相关 segment。
2. `doccraft_get_segment`：需要完整原文时获取 segment。
3. `doccraft_build_context`：将相关片段拼接为模型上下文。
4. 由 Agent 生成修改内容。
5. `doccraft_write_at`：使用最新 `segmentId`、`cell` 或页面坐标写入。
6. 再次检索新内容，并检查 `indexRefreshed=true`。
7. `doccraft_get_changelog`：确认变更记录。

### 11.2 全文重建

1. 确认文件未被 GUI 或其他进程继续编辑。
2. 可选：计算当前 SHA-256。
3. `doccraft_rewrite_document` 写入完整内容。
4. 保存返回的 `revision`。
5. 重新获取元数据、检索内容并检查变更日志。

## 12. 格式语义与限制

- PDF/OFD 定位写入是非破坏式页面覆盖层，不是删除底层原始文字，也不会触发正文重排。指定 `bounds` 时可增加背景遮罩并写入新文字。
- PDF 同路径保存优先复用 PDFium 增量写回；原始修订保留，新增对象作为新修订追加。
- PDF/OFD 全文重写会从纯文本生成新文档，不保留原始版式。
- DOCX 定位写入更新 `word/document.xml` 并保留其他包内文件；被替换段落的行内样式可能简化。
- 跨正文和表格的 DOCX segment 会保留 XML 表格骨架：首个命中段落接收新内容，其余命中段落清空文字。
- HTML 定位写入通过 Qt 文本模型完成，序列化后 HTML 标签和属性格式可能被规范化。
- XLSX 定位写入当前针对第一个工作表；其他包内文件保持不变。
- MCP 当前没有 GUI 实时会话、未保存缓冲访问或人机共同编辑锁。
- 集合不提供批量写入；文件变化后必须异步重建并发布新快照，旧快照不会自动更新。
- 当前服务没有路径白名单和调用方权限授权模型。MCP 客户端应自行限制 Agent 可访问的目录，并只对明确授权的文件开放写入工具。

## 13. 当前验证范围

当前实现已通过：

- 全量自动化测试：33/33。
- TXT、MD、HTML、DOCX、XLSX、CSV、PDF、OFD 的定位写入与全文重写测试。
- 写后重新打开、动态检索和索引刷新测试。
- SHA-256 冲突拒绝、写前备份和变更日志测试。
- 集合级 BM25、确定性分页、上下文预算/去重/多样性、不可变快照和快照变更比较测试。
- 索引取消、逐文件检查点、崩溃恢复及 macOS `/tmp` 别名路径下的 OFD 文本回归测试。
- 真实 `offscreen` stdio MCP 八格式端到端测试：8 个可读文件加损坏/缺失文件形成 `partial` 快照，逐格式检索成功。
- 真实 stdio 异步验证：索引期间 `ping` 与单文件元数据调用成功，取消不发布快照；`SIGKILL` 后新进程从检查点恢复并完成 101 个文件。
