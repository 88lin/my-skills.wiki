# Codex 安装 context-mode 操作步骤

这份文档用于你后续想在 `Codex CLI` 里接入 `context-mode` 时直接照做。

当前状态：

- `OpenCode` 已经安装并配置好 `context-mode`
- 这份文档只处理 `Codex CLI`

## 适不适合现在装

如果你在 `Codex` 里只是偶尔跑小任务，可以先不装。

如果你在 `Codex` 里也会经常做这些事，再装更值：

- 长会话
- 跑很多命令
- 看大日志
- 搜大仓库
- 抓网页后总结

## 前提条件

确保这些已经可用：

- `Node.js 18+`
- `npm`
- `Codex CLI`

建议先确认：

```powershell
node --version
npm --version
codex --version
```

## 第 1 步：安装或更新 context-mode

如果之前已经因为 `OpenCode` 装过全局 `context-mode`，这一步也可以直接再执行一次，效果就是更新到最新版。

```powershell
npm install -g context-mode@latest
```

安装后验证：

```powershell
context-mode doctor
```

## 第 2 步：配置 Codex 的 MCP server

文件位置：

```text
%USERPROFILE%\.codex\config.toml
```

也就是：

```text
C:\Users\Computer\.codex\config.toml
```

如果文件不存在，就新建。

写入或补充下面这段：

```toml
[mcp_servers.context-mode]
command = "context-mode"
```

说明：

- 这一步是把 `context-mode` 注册成 `Codex` 可调用的 MCP server

## 第 3 步：配置 Codex hooks

文件位置：

```text
%USERPROFILE%\.codex\hooks.json
```

也就是：

```text
C:\Users\Computer\.codex\hooks.json
```

如果文件不存在，就新建。

写入下面内容：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "context-mode hook codex pretooluse"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "context-mode hook codex posttooluse"
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "context-mode hook codex sessionstart"
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "context-mode hook codex userpromptsubmit"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "context-mode hook codex stop"
          }
        ]
      }
    ]
  }
}
```

说明：

- 这一步让 `Codex` 在工具调用前后、会话开始、用户提交 prompt、会话停止时触发 `context-mode`

## 第 4 步：给 Codex 加 AGENTS.md

这一步不是绝对硬要求，但建议加。

原因：

- 仓库文档对 `Codex` hooks 的描述有一点前后不完全一致
- 加 `AGENTS.md` 可以让模型更清楚 routing 规则
- 即使 hooks 生效，模型层面的自觉性也会更好

你有两个放法。

### 方案 A：全局放一份

文件位置：

```text
%USERPROFILE%\.codex\AGENTS.md
```

也就是：

```text
C:\Users\Computer\.codex\AGENTS.md
```

### 方案 B：只在特定项目放

放到项目根目录：

```text
<your-project>\AGENTS.md
```

推荐策略：

- 偶尔用 `Codex`：先放全局
- 某个项目重度用 `Codex`：项目根目录也放一份

`AGENTS.md` 内容建议直接使用仓库模板：

- 来源：`mksglu/context-mode/configs/codex/AGENTS.md`

如果你已经本机全局安装了 `context-mode`，最简单办法是去它的安装目录里复制模板；或者直接从仓库页面复制内容。

## 第 5 步：重启 Codex CLI

改完配置后，重启 `Codex CLI`。

如果不重启，新的 MCP 和 hooks 可能不会被加载。

## 第 6 步：验证是否生效

进入 `Codex` 会话后，先试：

```text
ctx stats
```

再试：

```text
ctx doctor
```

如果都能跑，说明基础接入已经通了。

也可以在普通终端里试：

```powershell
context-mode doctor
```

## 日常怎么用

装好后，日常主要还是正常对话，不需要每次手动指定：

- 帮我分析这个报错
- 搜这个项目里所有 websocket 用法
- 跑测试并总结失败原因
- 看这份长日志，提取关键错误

平时最常用的检查命令：

```text
ctx stats
ctx doctor
ctx upgrade
ctx purge
```

注意：

- `ctx purge` 会清掉该项目的知识库和会话缓存，慎用

## Windows 注意事项

### 1. PowerShell 命令要注意

`context-mode` 的 sandbox 更偏 `bash` 环境。

如果你需要在 `Codex` 里显式调用 `PowerShell` cmdlet，建议写成：

```powershell
pwsh -NoProfile -Command "..."
```

### 2. 路径尽量用绝对路径

因为 sandbox 工作目录不一定就是项目根目录。

### 3. 路径带空格要双引号

例如：

```powershell
pwsh -NoProfile -Command "Get-ChildItem \"C:\Users\Computer\My Project\src\""
```

### 4. 盘符路径在 sandbox 里可能需要转换

文档提到的形式是：

```text
X:\path -> /x/path
```

不要默认写成 `WSL` 风格的 `/mnt/c/...`。

## 更新方式

后续如果你已经装好了 `Codex` 版，更新时可以这样做：

```powershell
npm install -g context-mode@latest
```

更新后重启 `Codex CLI`，再执行：

```text
ctx doctor
```

如果你同时修改过自己的全局或项目 `AGENTS.md`，而仓库后来更新了规则模板，可以按需重新覆盖。

## 是否值得安装

按当前仓库文档判断：

- `OpenCode` 适配质量更好，更推荐长期使用
- `Codex` 不是不能用，但成熟度比 `OpenCode` 弱一点
- 如果你只是偶尔用 `Codex`，不装也完全合理
- 如果你未来在 `Codex` 里也开始做长会话和大输出任务，再装更值

## 一句话建议

你现在的优先级应该是：

1. 主力继续用 `OpenCode + context-mode`
2. 等 `Codex` 使用频率上来，再按本文档接入
