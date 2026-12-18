# crew：权限与隐私

（由 SKILL.md 引用。`$CREW` 指 `<本 skill 所在目录>/scripts/crew.py`，运行方式见 SKILL.md。）

## 权限与隐私

- **Codex 组员默认 full access**（`-s danger-full-access -a never`）：不受沙箱限制、不请求审批，范围是整台机器。这是组员能通过 tmux 主动发消息的前提；不需要时用 `--sandbox`。第一次给用户开 Codex 组员时说明这一点。
- **额度只在本机读取**，不联网、不上传：
  - Codex：读 `~/.codex/sessions/` 下最近的会话记录里的 `rate_limits` 事件；
  - Claude Code：读 `~/.claude.json` 里 `/usage` 的缓存（只用 `cachedUsageUtilization` 和账户 ID 做匹配）；缓存超过 10 分钟时，在隐藏终端里启动一次 `claude -- /usage`（关闭 hooks、MCP 和工具，不发送对话）刷新；
  - agy：在隐藏终端里启动一次 `agy`，用 `--settings` 临时注入状态栏命令（指向本 skill 的 `advise.py`），读取它交给状态栏的额度数据，不发送对话；
  - 两个探测都在 crew 自己的空目录 `~/.cache/crew/probe` 里运行，首次会自动确认"信任此文件夹"。
  - `CREW_NO_QUOTA=1` 关闭以上全部读取。
- **排行数据**只由 main 用自己的网页工具读取，脚本不联网。
- **review** 会读取被审对话在本机的记录（`~/.claude/projects/`、`~/.codex/sessions/`、`~/.gemini/antigravity-cli/brain/`），导出到项目内的 `.crew/review/`，不上传。
- 写入的文件：项目内 `.crew.json`、`.crew/`（含消息记录 `messages.jsonl`，只记每条消息的第一行；main 的收件箱 `inbox/main.jsonl`，存消息全文）、`<组名>-crew.command`；项目是 git 仓库时在 `.git/info/exclude` 末尾加三行忽略规则；用户目录 `~/.config/crew/`（偏好、排行）和 `~/.cache/crew/`（额度缓存）。
- **cmux**：只和本机的 cmux 应用通讯（分屏、侧栏、通知、agent 消息），并读取 cmux 记录的 agent 状态（`cmux sessions`）。成员启动时，窗格的 cmux 变量经一个仅本人可读的临时文件传入，读完即删。成员不带 cmux Computer Use，审阅者不接入 cmux，见 `references/cmux.md`。
- Claude Code 里，frontmatter 的 `allowed-tools` 让本 skill 的脚本命令和读取 arena.ai 不必逐次确认；Codex、agy 按各自的权限设置处理。
