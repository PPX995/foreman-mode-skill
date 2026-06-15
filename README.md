# 包工头模式 · foreman-mode

![封面](cards/card-1.png)

> 一个 Claude Code / Claude Agent skill：让又贵又娇气的 Claude **别去搬砖**，改当**包工头**——出工单、验收、写返工单；脏活累活外包给便宜皮实的 Kimi、Codex。

Claude 是真好用，但两件事让人肉疼：**贵**，还**老封号**。
长任务跑一趟 token 哗哗的，封一次号还得缓一天。

所以这个 skill 的思路很简单：

- **Claude 只动嘴**：理需求、写工单、验货、挑刺
- **工人干活**：Kimi 找资料 / 扒图 / 攒文案，Codex 写工具 / 页面 / 算法
- **你**：负责复制粘贴（消息总线）

核心就三招：

1. **派单** —— 工单写到「对方复制就能开干」
2. **验收** —— 收活先别夸，五步质检逐条打勾
3. **返工单** —— 不行就发返工单，只改不重做

## 安装

把 skill 放进你的 skills 目录即可。

**Claude Code（CLI / 桌面端）：**
```bash
git clone https://github.com/PPX995/foreman-mode-skill.git
cp -r foreman-mode-skill/.claude/skills/foreman-mode ~/.claude/skills/
```

**Codex / 其他读 `~/.codex/skills/` 的工具：** 复制到对应目录即可。
想两边同步可以用软链：
```bash
ln -s ~/.claude/skills/foreman-mode ~/.codex/skills/foreman-mode
```

装完重启 Claude Code（或开新会话），说一句「**包工头模式**」就会触发。

## 怎么用

跟 Claude 说：

> 包工头模式，我们做一个 XXX

Claude 会：

1. 把活拆成可直接复粘的**任务简报**（一个代码块，复制就能丢给 Kimi / Codex）
2. 工人交活后，帮你**验收**（静态检查 + 视觉验证 + 功能 round-trip + 对照硬约束）
3. 不合格就出**返工单**（精准圈定改动范围，已 pass 的部分写「保留」防误伤）

触发词：`包工头模式` / `foreman mode` / `派给 Codex` / `派给 Kimi` / `外包` / `/foreman`。

## 工人怎么配

| 工人 | 擅长 | 怎么接 |
|---|---|---|
| **Codex** | 单文件 HTML/JS 工具、前端 demo、算法 | 任何能写代码的 AI 都行 |
| **Kimi** | 资料 / 图片收集、研究、文案池 | 任何能联网搜的 AI 都行 |

不限于 Kimi / Codex，能力对得上的外部 AI 都能套用，按「擅长什么派什么」分工即可。

## 配图

`cards/` 里是这套思路的小红书图文（8 张，1242×1656），`cards/cards.html` 是源文件，想改文案/配色直接编辑后用浏览器重新截图即可。

## License

MIT
