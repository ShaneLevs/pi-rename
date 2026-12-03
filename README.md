# pi-rename

[![npm version](https://img.shields.io/npm/v/pi-rename.svg)](https://www.npmjs.com/package/pi-rename)
[![pi package](https://img.shields.io/badge/pi-package-8A2BE2.svg)](https://pi.dev/packages/pi-rename)
[![license: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)

pi coding agent 扩展：**根据对话内容给会话重命名，并把名字同步成终端标题**。

- 新会话第一轮结束后自动起名（已有名字的会话不覆盖）。
- `/rename` 按最近 5 轮对话重命名，有名字就覆盖。
- 支持指定起名用的模型、思考等级，可开关自动重命名。

## 安装

```bash
pi install npm:pi-rename
```

或写进 `~/.pi/agent/settings.json`：`{ "packages": ["npm:pi-rename"] }`。装完 `/reload` 生效；单次试用 `pi -e npm:pi-rename`；本地开发 `pi -e ./extensions/index.ts`。

## 命令

| 命令 | 作用 |
|---|---|
| `/rename` | 取最近 5 轮对话让模型起名，覆盖当前名字 |
| `/rename <文本>` | 直接用这段文本当名字（不截断、不清洗） |
| `/rename on` / `/rename off` | 开/关「第一轮结束后自动重命名」 |
| `/rename model` | 打开选择器选模型；`session model` = 回到会话模型 |
| `/rename model <provider/id>` | 指定起名模型（支持 id 子串模糊匹配） |
| `/rename model default` | 取消设置，回到会话模型 |
| `/rename model show` / `list` | 打印当前生效的模型 / 可用模型列表 |
| `/rename reasoning <minimal\|low\|medium\|high>` | 起名的思考等级，默认 `low`；不带参数打印当前值 |
| `/rename vscode` | 手动重跑 VS Code 标签标题检查 |

配置在 `~/.pi/agent/pi-rename/config.json`（`PI_RENAME_CONFIG_DIR` 可换目录）：

```json
{ "auto": true, "model": "", "reasoning": "low" }
```

## 命名规则

- **窗口**：最近 5 轮（`RECENT_TURNS = 5`）。自动重命名发生在第一轮结束后，此时只有 1 轮可用。
- **上下文**：用户消息全文发送；每轮只带最后一个 assistant 正文块，工具调用/thinking/图片全部丢弃。超 12000 字符时先裁 assistant 答案，实在装不下才丢最旧的整轮。
- **长度**：上限 15 单位（1 个汉字/假名/谚文 = 1 单位，1 个英文单词 = 1 单位，空格标点不计），按单位边界截断。
- **语言**：只看用户消息判定，判出的语言写进提示词。
- **清洗**：剥代码围栏 → 取第一行 → 去列表/标题装饰与 `Title:` 前缀 → 去尾标点 → 截断。清洗后为空或调用失败则退化为窗口里第一条用户消息的第一行，并提示 warning。
- **请求**：一次隔离的单轮调用，不带 pi 的 system prompt、不带工具，只传 `reasoning` 一个参数。
- `reasoning` 不能省略（省略等于显式关闭思考，始终思考的中转会 400），旧配置里的 `off` 会自动矫正为 `low`。

## 终端标题

命名后调 `ctx.ui.setTitle(name)`，覆盖 pi 默认的 `π - <name> - <cwd>`；用 pi 自己的 `/name` 或 `--name` 改名时标题也会同步。

### VS Code（pwsh / Git Bash）

窗口标题变了但标签栏没变，说明标签模板没读 shell 上报的标题，改：

```json
{ "terminal.integrated.tabs.title": "${sequence}" }
```

从 v1.2.0 起，Windows 上启动会话时会自动检查用户级 `settings.json`（Code → Insiders → VSCodium 顺序找）并写入这一项，其它设置原样保留；非 Windows 平台默认不动，可用 `/rename vscode` 手动触发。JSONC 注释/尾逗号能正常解析，文件解析失败则不动并给 warning。

排查顺序：

1. **标签没变、窗口标题变了** → 上面的 `${sequence}`。
2. **窗口标题也没变** → 被别的东西盖了：VS Code 手动 **Terminal: Rename** 会永久压住 shell 标题，需 **Terminal: Clear Rename**；或 pi 启动时的扩展检查在恢复标题，重跑一次 `/rename`。
3. **退出 pi 后标题恢复** → pwsh / Git Bash 画提示符时写回，shell 行为，非扩展问题。

## 行为细节

- 自动重命名**每个会话只尝试一次**：`pi.appendEntry` 记一条不进模型上下文的 entry，`/reload`、`--continue`、`--resume` 都能恢复状态。
- Esc 打断不重命名；只在 `tui` / `rpc` 模式触发，`pi -p` / `--mode json` 不做额外模型调用。
- 手动 `/rename` 之间有并发锁。

## 开发

```
extensions/index.ts   事件与命令接线
extensions/naming.ts  纯函数：轮次提取、单位计数、语言判定、prompt 组装、清洗
extensions/vscode.ts  VS Code tabs.title 检查与写入
test/                 bun test 用例
```

```bash
npm run check    # tsc + tsc(test) + bun test
```

---

## English

pi coding agent extension: **names your sessions from the conversation and mirrors that name into the terminal tab title**.

- A new session is named automatically after its first turn (existing names are never overwritten).
- `/rename` re-names from the last 5 turns, overwriting the current name.
- Configurable naming model and thinking level; auto-renaming can be toggled.

### Install

```bash
pi install npm:pi-rename
```

Or add `{ "packages": ["npm:pi-rename"] }` to `~/.pi/agent/settings.json`, then `/reload`. Try once with `pi -e npm:pi-rename`.

### Commands

| Command | Effect |
|---|---|
| `/rename` | Name from the last 5 turns, overwriting the current name |
| `/rename <text>` | Use this text verbatim (no truncation, no sanitizing) |
| `/rename on` / `/rename off` | Toggle auto-renaming after the first turn |
| `/rename model` | Open a model picker; `session model` falls back to the session model |
| `/rename model <provider/id>` | Set the naming model (substring / fuzzy id match) |
| `/rename model default` | Clear the override |
| `/rename model show` / `list` | Print the effective model / the available models |
| `/rename reasoning <minimal\|low\|medium\|high>` | Thinking level, default `low`; no argument prints it |
| `/rename vscode` | Re-run the VS Code tab-title check manually |

Config lives in `~/.pi/agent/pi-rename/config.json` (`PI_RENAME_CONFIG_DIR` overrides the directory):

```json
{ "auto": true, "model": "", "reasoning": "low" }
```

### How the name is produced

- **Window**: the last 5 turns. Auto-rename fires right after turn 1, so it only has that one turn.
- **Context**: user messages in full; per turn only the final assistant text block (tool calls, thinking and images dropped). Over the 12000-char budget, assistant answers are clipped first; only then is the oldest whole turn dropped.
- **Length**: 15 units max (1 CJK glyph = 1 unit, 1 English word = 1 unit; spaces and punctuation don't count), cut on unit boundaries.
- **Language** is detected from user messages only and written into the prompt.
- **Sanitizing**: strip code fences → first line → drop list/heading decoration and `Title:` prefixes → strip trailing punctuation → truncate. Empty result or a failed call falls back to the first line of the first user message, with a warning.
- **Request**: one isolated single-turn call with no pi system prompt, no tools, and `reasoning` as the only model parameter.
- `reasoning` can never be omitted (omitting it is the explicit thinking-disable signal, which always-thinking relays reject with a 400); a stored `off` is coerced to `low`.

### Terminal title

After naming, `ctx.ui.setTitle(name)` overwrites pi's default `π - <name> - <cwd>`. Renaming through pi's own `/name` or `--name` syncs the title too.

#### VS Code (pwsh / Git Bash)

Window title changes but the tab label doesn't → the tab template isn't reading the shell-reported title:

```json
{ "terminal.integrated.tabs.title": "${sequence}" }
```

Since v1.2.0 the extension patches this for you on Windows at session start (user `settings.json`, probed as Code → Insiders → VSCodium), preserving every other setting; other platforms are left alone unless you run `/rename vscode`. JSONC comments and trailing commas parse fine; an unparseable file is left untouched with a warning.

Triage:

1. **Tab unchanged, window title changed** → the `${sequence}` setting above.
2. **Window title unchanged too** → something overrode it: a manual VS Code **Terminal: Rename** permanently beats the shell title (use **Terminal: Clear Rename**), or pi's startup extension check restores the title afterwards (run `/rename` again).
3. **Title reverts after pi exits** → pwsh / Git Bash write their own title on the next prompt; shell behaviour, not the extension.

### Behaviour details

- Auto-rename is **attempted once per session**: a `pi.appendEntry` custom entry (kept out of model context) records it, and `/reload`, `--continue`, `--resume` restore that state.
- An Esc abort does not rename; auto-rename runs only in `tui` / `rpc` modes, so `pi -p` and `--mode json` make no extra model call.
- Manual `/rename` calls are serialized by a lock.

### Development

```bash
npm run check    # tsc + tsc(test) + bun test
```

### License

MIT
