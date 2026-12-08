# .claude

项目级 Claude Code 规则配置仓库。仓库根目录对应业务项目的 `.claude/`，推荐以 Git 子模块安装。

## 安装

```bash
git submodule add git@github.com:jiangbyte/.claude.git .claude
git submodule update --init --recursive
```

安装后无需在业务项目根目录另建 `CLAUDE.md`。Claude Code 会自动加载 `.claude/rules/` 下的 Markdown 规则。

## 规则结构

```text
.claude/
├── settings.json
└── rules/
    ├── instructions.md
    ├── core/
    ├── backend/
    ├── frontend/
    └── security/
```

## 更新

```bash
git submodule update --remote --merge .claude
git add .claude
git commit -m "Bump .claude submodule"
```

## 维护

- `settings.json`：Claude Code 项目级设置。
- `rules/instructions.md`：规则总览与选用原则。
- `rules/core/`：注释与改动纪律。
- `rules/backend/`：API、数据库、异常与写安全。
- `rules/frontend/`：TypeScript、Vue、React。
- `rules/security/`：并发、竞态、鉴权与 Web 安全。
- 规则中不得写死机器路径、仓库名或特定业务项目。
