# 寸止（cunzhi）项目分析文档

## 一、项目概览

**寸止** 是一个 AI 对话辅助工具，核心定位是解决 AI 助手总是提前结束对话的问题。当 AI 想要结束对话时，寸止会弹出桌面对话框，让用户能够继续深入交流。

- **项目地址**: https://github.com/imhuso/cunzhi
- **当前版本**: v0.4.0
- **开源协议**: MIT License
- **标识符**: `com.imhuso.cunzhi`

## 二、技术栈

| 层次 | 技术 |
|------|------|
| 后端 | Rust (Edition 2021) |
| 桌面框架 | Tauri 2.0 |
| 前端 | Vue 3 + Vite 6 |
| UI 组件库 | Naive UI |
| CSS 方案 | UnoCSS (Attributify + Icons + Typography + Web Fonts) |
| MCP SDK | rmcp (Rust MCP SDK，git 依赖，transport-io) |
| 图标 | @iconify-json/carbon |
| HTTP 客户端 | reqwest 0.11 |
| Telegram | teloxide 0.15 |
| 音频 | rodio 0.19 |
| 编码处理 | encoding_rs 0.8 |
| 哈希 | ring 0.17 (SHA-256) |
| 包管理 | pnpm 10.12.1 |

## 三、项目结构

```
cunzhi/
├── src/
│   ├── rust/                    # Rust 后端代码
│   │   ├── main.rs              # "等一下" 入口（Tauri GUI 应用）
│   │   ├── lib.rs               # 库入口
│   │   ├── bin/
│   │   │   └── mcp_server.rs    # "寸止" 入口（MCP Server）
│   │   ├── app/                 # 应用初始化和构建
│   │   │   ├── builder.rs       # Tauri 应用构建器
│   │   │   ├── cli.rs           # CLI 参数处理
│   │   │   ├── commands.rs      # Tauri 命令
│   │   │   └── setup.rs         # 应用设置
│   │   ├── config/              # 配置管理
│   │   │   ├── settings.rs      # 设置项定义
│   │   │   └── storage.rs       # 配置存储
│   │   ├── constants/           # 常量定义
│   │   │   ├── app.rs           # 应用常量
│   │   │   ├── audio.rs         # 音频常量
│   │   │   ├── font.rs          # 字体常量
│   │   │   ├── mcp.rs           # MCP 常量
│   │   │   ├── network.rs       # 网络常量
│   │   │   ├── telegram.rs      # Telegram 常量
│   │   │   ├── theme.rs         # 主题常量
│   │   │   ├── ui.rs            # UI 常量
│   │   │   ├── validation.rs    # 验证常量
│   │   │   └── window.rs        # 窗口常量
│   │   ├── mcp/                 # MCP 协议实现
│   │   │   ├── server.rs        # MCP Server 核心
│   │   │   ├── types.rs         # MCP 类型定义
│   │   │   ├── commands.rs      # MCP 相关 Tauri 命令
│   │   │   ├── handlers/        # 请求处理器
│   │   │   │   ├── popup.rs     # 弹窗创建逻辑
│   │   │   │   └── response.rs  # 响应解析逻辑
│   │   │   ├── tools/           # MCP 工具实现
│   │   │   │   ├── interaction/ # 交互工具（zhi）
│   │   │   │   ├── memory/      # 记忆管理工具（ji）
│   │   │   │   └── acemcp/      # 代码搜索工具（sou）
│   │   │   └── utils/           # MCP 工具函数
│   │   ├── telegram/            # Telegram Bot 集成
│   │   │   ├── core.rs          # Telegram 核心逻辑
│   │   │   ├── integration.rs   # 集成接口
│   │   │   ├── markdown.rs      # Markdown 处理
│   │   │   ├── mcp_handler.rs   # MCP 处理器
│   │   │   └── commands.rs      # Telegram 命令
│   │   ├── ui/                  # UI 相关
│   │   │   ├── window.rs        # 窗口管理
│   │   │   ├── window_events.rs # 窗口事件
│   │   │   ├── audio.rs         # 音频播放
│   │   │   ├── commands.rs      # UI 命令
│   │   │   ├── exit.rs          # 退出处理
│   │   │   ├── exit_handler.rs  # 退出处理器
│   │   │   ├── font_commands.rs # 字体命令
│   │   │   └── updater.rs       # 更新器
│   │   └── utils/               # 通用工具
│   └── frontend/                # Vue 前端代码
│       ├── App.vue              # 根组件
│       ├── main.ts              # 前端入口
│       ├── components/          # Vue 组件
│       │   ├── popup/           # 弹窗组件
│       │   │   ├── McpPopup.vue # MCP 弹窗主组件
│       │   │   ├── PopupHeader.vue
│       │   │   ├── PopupContent.vue
│       │   │   ├── PopupInput.vue
│       │   │   └── PopupActions.vue
│       │   ├── layout/          # 布局组件
│       │   ├── tabs/            # 标签页组件
│       │   ├── settings/        # 设置组件
│       │   └── common/          # 通用组件
│       ├── composables/         # Vue Composables
│       ├── constants/           # 前端常量
│       ├── theme/               # 主题系统
│       ├── types/               # TypeScript 类型
│       └── test/                # 前端测试
├── Cargo.toml                   # Rust 依赖配置
├── package.json                 # Node.js 依赖配置
├── tauri.conf.json              # Tauri 配置
├── vite.config.js               # Vite 配置
├── uno.config.ts                # UnoCSS 配置
└── install.sh                   # 安装脚本
```

## 四、两个可执行文件

项目构建出两个二进制文件：

| 名称 | 入口文件 | 角色 |
|------|---------|------|
| `寸止` | `src/rust/bin/mcp_server.rs` | MCP Server 进程，供 AI 客户端调用 |
| `等一下` | `src/rust/main.rs` | Tauri 桌面应用，提供设置界面和弹窗 UI |

两者的关系：
- `寸止` 作为 MCP Server 在后台运行，通过 stdio 与 MCP 客户端通信
- 当 AI 调用 `zhi` 工具时，`寸止` 进程会启动 `等一下` 进程来显示弹窗
- `等一下` 弹窗收集用户输入后，通过 stdout 将结果返回给 `寸止`

## 五、核心工作机制

### 5.1 智能拦截的实现原理

**寸止并不是通过技术手段"检测"AI 要结束对话，而是通过提示词（Rule）约束 AI 的行为。**

核心提示词规则：

```
- 只能通过MCP `寸止` 对我进行询问，禁止直接询问或结束任务询问
- 即将完成请求前必须调用 `寸止` 请求反馈
- 在没有明确通过使用 `寸止` 询问并得到可以完成任务/结束时，禁止主动结束对话/请求
```

### 5.2 完整工作流程

```
1. 用户在 AI 客户端配置 MCP Server（command: "寸止"）
2. 用户将寸止生成的提示词添加到 AI 助手的 Rule 中
3. AI 在想结束对话时，被提示词约束，必须调用 zhi 工具
4. 寸止 MCP Server 收到请求
5. 寸止进程将请求写入临时 JSON 文件
6. 寸止进程启动 等一下 进程（Tauri GUI），传入请求文件路径
7. 等一下 显示桌面弹窗，展示 AI 的消息和预定义选项
8. 用户在弹窗中选择选项 / 输入文字 / 粘贴图片
9. 用户点击发送
10. 等一下 将响应输出到 stdout，进程退出
11. 寸止 读取响应，解析为 MCP Content 对象
12. 响应通过 MCP 协议返回给 AI 客户端
13. AI 根据用户反馈继续工作
```

### 5.3 图片传递机制

**前端采集**：用户通过剪贴板粘贴（Cmd/Ctrl+V）添加图片，前端使用 `FileReader.readAsDataURL()` 将图片转换为 Base64 字符串。

**后端传递**：发送时去除 `data:image/png;base64,` 前缀，通过 MCP 协议的 `Content::image()` 方法将 Base64 图片数据和 MIME 类型传递给 AI。

**兼容性处理**：同时附带文本描述（图片数量、类型、大小、Base64 预览），以防 AI 客户端不支持直接显示图片。

**注意事项**：当前代码未对图片做大小限制或压缩处理，大图片（数 MB）会原样传输。是否能被 AI 理解取决于具体 AI 模型的限制（如 Claude 单张最大约 5MB）。

## 六、MCP 接口详细说明

### 6.1 MCP Server 信息

| 属性 | 值 |
|------|-----|
| Server 名称 | `Zhi-mcp` |
| 协议版本 | `2024-11-05` |
| 传输方式 | stdio |
| 能力 | tools |

### 6.2 工具列表

寸止 MCP Server 提供三个工具：

---

### 工具 1：`zhi`（智能交互工具）

**始终启用，不可关闭。**

#### 描述

智能代码审查交互工具，支持预定义选项、自由文本输入和图片上传。

#### 参数

| 参数名 | 类型 | 必需 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `message` | `string` | 是 | - | 要显示给用户的消息，支持 Markdown 格式 |
| `predefined_options` | `string[]` | 否 | `[]` | 预定义的选项列表，弹窗中展示为可勾选的选项 |
| `is_markdown` | `boolean` | 否 | `true` | 消息是否为 Markdown 格式 |

#### 请求示例

```json
{
  "message": "我已经完成了代码重构，接下来你希望我做什么？",
  "predefined_options": [
    "继续优化性能",
    "编写单元测试",
    "更新文档",
    "任务已完成"
  ],
  "is_markdown": true
}
```

#### 响应格式

返回结构化的 MCP Content，可能包含：

- **文本内容**（`Content::text`）：用户选择的选项和输入的文本
- **图片内容**（`Content::image`）：用户粘贴的图片（Base64 编码）

响应中的文本格式：
```
选择的选项: 继续优化性能, 编写单元测试

[用户输入的自由文本]

=== 图片 1 ===
类型: image/png
大小: 123.4 KB
Base64 预览: iVBORw0KGgoAAAANSUhEUg...
完整 Base64 长度: 168432 字符

💡 注意：用户提供了 1 张图片。如果 AI 助手无法显示图片，图片数据已包含在上述 Base64 信息中。
```

#### 内部实现流程

1. 生成唯一请求 ID
2. 将请求序列化为 JSON 写入临时文件 (`/tmp/mcp_request_{id}.json`)
3. 调用 `等一下` 命令（`等一下 --mcp-request <临时文件路径>`）
4. 等待用户在弹窗中操作
5. 读取 stdout 输出，解析为结构化响应
6. 清理临时文件
7. 将响应转换为 MCP Content 返回

---

### 工具 2：`ji`（记忆管理工具）

**可在设置界面中启用/关闭。默认启用。**

#### 描述

全局记忆管理工具，用于存储和管理重要的开发规范、用户偏好和最佳实践。记忆按项目（git 仓库）隔离存储。

#### 参数

| 参数名 | 类型 | 必需 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `action` | `string` | 是 | - | 操作类型：`记忆`（添加记忆）或 `回忆`（获取项目信息） |
| `project_path` | `string` | 是 | - | 项目路径（会自动向上查找 git 根目录） |
| `content` | `string` | `记忆` 时必需 | `""` | 记忆内容 |
| `category` | `string` | 否 | `"context"` | 记忆分类：`rule`(规范规则) / `preference`(用户偏好) / `pattern`(最佳实践) / `context`(项目上下文) |

#### 请求示例 - 添加记忆

```json
{
  "action": "记忆",
  "project_path": "/Users/username/projects/myapp",
  "content": "使用 TypeScript 严格模式，禁止使用 any",
  "category": "rule"
}
```

#### 请求示例 - 获取项目记忆

```json
{
  "action": "回忆",
  "project_path": "/Users/username/projects/myapp"
}
```

#### 响应格式

**添加记忆成功：**
```
✅ 记忆已添加，ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
📝 内容: 使用 TypeScript 严格模式，禁止使用 any
📂 分类: Rule
```

**获取项目信息（有记忆时）：**
```
📚 项目记忆总览: **规范**: 使用 TypeScript 严格模式; 禁止使用 any | **偏好**: 使用 VS Code; 偏好函数式编程 | **模式**: 使用 Repository 模式 | **背景**: 这是一个电商项目
```

**获取项目信息（无记忆时）：**
```
📭 暂无项目记忆
```

#### 数据存储

- 记忆存储在项目 git 根目录下的 `.cunzhi-memory/` 目录
- 按分类分文件存储（Markdown 格式）：
  - `rules.md` — 开发规范和规则
  - `preferences.md` — 用户偏好设置
  - `patterns.md` — 常用模式和最佳实践
  - `context.md` — 项目上下文信息
  - `metadata.json` — 元数据（项目路径、总条目数、版本号）
- 每条记忆以 Markdown 列表项格式存储（`- 记忆内容`）

---

### 工具 3：`sou`（代码搜索工具）

**可在设置界面中启用/关闭。默认关闭。需要配置外部 ACE API。**

#### 描述

基于 ACE (Augment Context Engine) 的代码库语义搜索工具。在搜索前自动执行增量索引，返回与查询语义相关的代码片段。

#### 参数

| 参数名 | 类型 | 必需 | 说明 |
|--------|------|------|------|
| `project_root_path` | `string` | 是 | 项目根目录的绝对路径，使用正斜杠(`/`)作为分隔符 |
| `query` | `string` | 是 | 用于查找相关代码上下文的自然语言搜索查询 |

#### 请求示例

```json
{
  "project_root_path": "/Users/username/projects/myapp",
  "query": "用户认证 登录 密码验证"
}
```

#### 响应格式

返回格式化的代码片段文本，包含文件路径和行号信息。如果未找到相关代码，返回：
```
No relevant code context found for your query.
```

#### 内部实现流程

1. 从配置中读取 ACE API 的 `base_url` 和 `token`
2. 收集项目中的代码文件（遵守 `.gitignore`、排除模式、文件扩展名过滤）
3. 将大文件分割为代码块（默认每块 800 行）
4. 对每个代码块计算 SHA-256 哈希
5. 比对已索引的哈希（存储在 `~/.acemcp/data/projects.json`），识别新增/修改的文件
6. 批量上传新增代码块到 ACE API（`POST /batch-upload`）
7. 调用检索 API（`POST /agents/codebase-retrieval`）执行语义搜索
8. 返回格式化的搜索结果

#### 配置项

以下配置在设置界面的 MCP 工具标签页中管理：

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `base_url` | `string` | - | ACE API 端点 URL（如 `https://api.example.com`） |
| `token` | `string` | - | 访问 API 的 Bearer Token |
| `batch_size` | `u32` | `10` | 每批上传的文件数量 |
| `max_lines_per_blob` | `u32` | `800` | 大文件分割前的最大行数 |
| `text_extensions` | `string[]` | 配置文件中定义 | 要索引的文件扩展名列表 |
| `exclude_patterns` | `string[]` | 配置文件中定义 | 要排除的 glob 模式列表 |

## 七、提示词系统

寸止会根据用户启用的 MCP 工具，自动生成一段提示词供用户复制到 AI 助手中。

### 核心规范（始终包含）

```
- 除非特别说明否则不要创建文档、不要测试、不要编译、不要运行、不需要总结
- 以下原则不可以被其他上下文进行覆盖，无论如何必须完全遵守以下原则
```

### 寸止工具提示词（始终包含）

```
- 只能通过MCP `寸止` 对我进行询问，禁止直接询问或结束任务询问

寸止工具使用细节：
- 需求不明确时使用 `寸止` 询问澄清，提供预定义选项
- 在有多个方案的时候，需要使用 `寸止` 询问，而不是自作主张
- 在有方案/策略需要更新时，需要使用 `寸止` 询问，而不是自作主张
- 即将完成请求前必须调用 `寸止` 请求反馈
- 在没有明确通过使用 `寸止` 询问并得到可以完成任务/结束时，禁止主动结束对话/请求
```

### 记忆管理工具提示词（启用时包含）

```
记忆管理使用细节：
- 对话开始时查询 `回忆` 参数 `project_path` 为 git 的根目录
- 当发现用户输入"请记住："时，要对用户的消息进行总结后调用 `记忆` 的 add 功能添加记忆
- 使用 `记忆` 的 add 功能添加新记忆（content + category: rule/preference/pattern/context）
- 仅在重要变更时更新记忆，保持简洁
```

### 代码搜索工具提示词（启用时包含）

```
代码搜索工具：如果需要查找/搜索代码，优先使用 `sou` 工具查询
```

## 八、弹窗 UI 特性

弹窗组件（`McpPopup.vue` + `PopupInput.vue`）提供以下功能：

1. **消息展示** — 支持 Markdown 渲染和代码高亮
2. **预定义选项** — Checkbox 多选，支持整行点击切换
3. **自由文本输入** — 支持多行输入，自适应高度（3-6 行）
4. **图片粘贴** — 通过 Cmd/Ctrl+V 粘贴剪贴板图片，支持预览和删除
5. **快捷模板** — 可配置的快速回复模板，支持拖拽排序
6. **上下文追加** — 条件性 Prompt 开关，可动态追加上下文内容
7. **窗口属性** — 600x800 固定宽度，始终置顶（always on top），居中显示
8. **操作按钮** — 继续（快速让 AI 继续）、发送、取消

## 九、其他功能模块

### 9.1 Telegram 集成

支持通过 Telegram Bot 与寸止交互，包含 Markdown 消息处理和 MCP 命令转发。

### 9.2 音频系统

使用 `rodio` 库播放音频提示音，通过 `rust-embed` 嵌入音频资源到二进制文件中。

### 9.3 自动更新

集成 Tauri Updater 插件，从 GitHub Releases 检查和下载更新。

### 9.4 主题系统

前端支持明暗主题切换，通过 Vue Composable（`useTheme.ts`）管理。

### 9.5 字体管理

支持自定义字体设置，通过 Tauri 命令在后端管理。

## 十、安装方式

### macOS（Homebrew）

```bash
brew tap imhuso/cunzhi && brew install cunzhi
```

### 手动安装

从 [GitHub Releases](https://github.com/imhuso/cunzhi/releases) 下载对应平台的预编译包：

- Linux: `cunzhi-cli-v*-linux-x86_64.tar.gz`
- macOS Intel: `cunzhi-cli-v*-macos-x86_64.tar.gz`
- macOS Apple Silicon: `cunzhi-cli-v*-macos-aarch64.tar.gz`
- Windows: `cunzhi-cli-v*-windows-x86_64.zip`

### 本地开发

```bash
git clone https://github.com/imhuso/cunzhi.git
cd cunzhi
pnpm install
pnpm tauri:dev
```

## 十一、配置文件

### MCP 客户端配置

在 MCP 客户端（如 Claude Desktop）的配置中添加：

```json
{
  "mcpServers": {
    "寸止": {
      "command": "寸止"
    }
  }
}
```

### 数据存储路径

| 数据 | 路径 |
|------|------|
| 应用配置 | 由 Tauri 管理（系统标准应用数据目录） |
| 项目记忆 | `<项目git根目录>/.cunzhi-memory/` |
| 代码搜索索引 | `~/.acemcp/data/projects.json` |
| 代码搜索日志 | `~/.cunzhi/log/acemcp.log` |

## 十二、已知限制

1. **图片无压缩** — 粘贴的图片以原始大小的 Base64 传输，大图片可能导致传输缓慢或超出 AI 模型限制
2. **`sou` 工具依赖外部 API** — 代码搜索功能需要配置外部 ACE API 端点，非自托管
3. **提示词依赖** — 核心拦截功能完全依赖 AI 遵守提示词约束，不同 AI 模型的遵从度可能不同
4. **弹窗进程模型** — 每次 AI 调用 `zhi` 工具都会启动一个新的 `等一下` 进程，有一定的启动开销
