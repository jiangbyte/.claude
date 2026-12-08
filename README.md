# .claude

项目级 Claude Code 规则配置仓库。仓库根目录对应业务项目的 `.claude/`，推荐以 Git 子模块安装。

## 安装

```bash
git submodule add git@github.com:jiangbyte/.claude.git .claude
git submodule update --init --recursive
```

安装后无需在业务项目根目录另建 `CLAUDE.md`。Claude Code 会自动加载 `.claude/rules/` 下的 Markdown 规则。

## 更新

```bash
git submodule update --remote --merge .claude
git add .claude
git commit -m "Bump .claude submodule"
```

## 维护

- `settings.json`：Claude Code 项目级设置。
- `rules/instructions.md`：跨项目通用工程规则。
- 规则中不得写死机器路径、仓库名或特定业务项目。
