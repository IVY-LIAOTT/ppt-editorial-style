# PPT去AI风格

用于制作和修改 PowerPoint 的 Codex 技能。按给定的主题、页数和每页要点设计，每页先确定视觉焦点和阅读顺序。交付前逐页检查，违反五条排版要求的页面会重做，交付时按页码说明排版理由。完整要求见 [SKILL.md](SKILL.md)。

## 安装

将仓库克隆到 Codex 的个人技能目录，保留目录名 `ppt-editorial-style`。

```shell
git clone https://github.com/IVY-LIAOTT/ppt-editorial-style.git "$HOME/.codex/skills/ppt-editorial-style"
```

如果自定义了 `CODEX_HOME`，请将目标目录改为该路径下的 `skills/ppt-editorial-style`。

## 每次制作或修改前先询问

将下面这段追加到 Codex 个人目录里的 `AGENTS.md`（默认是 `~/.codex/AGENTS.md`），再打开新对话。

```markdown
## PPT 制作与修改

每项新建或修改 PPT 的任务开始前，先问“这次要使用「PPT去AI风格」吗？”，等待用户答复。用户在本次请求中已明确启用或跳过时，直接执行其选择。启用时读取并遵循个人技能 `ppt-editorial-style`，跳过时按本次原要求继续。
同一任务只问一次。后续另提制作或修改，即使针对同一份文件，也重新询问。仅查看、总结或讨论现有演示文稿时无需询问。
```

也可以直接指定本次启用。

> 请用 $ppt-editorial-style 制作一份主题为[主题]的 PPT，共[页数]页，按[每页要点]组织内容，并逐页说明排版理由。
