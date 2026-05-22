# HexCasting Spell Generator Skill

为 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) / [OpenCode](https://github.com/opencode-ai/opencode) / [Cursor](https://cursor.sh) 等 AI 编码工具提供咒法学（Hex Casting）法术生成能力的 Skill。

用自然语言描述想要的法术效果，AI 自动生成符合 [HexParse](https://github.com/YukkuriC/HexParseMod) 语法的法术代码，复制到剪贴板后在游戏内通过 `/hexParse clipboard` 命令导入。

## 功能

- 根据自然语言描述生成 HexParse 格式法术代码
- 逐步栈状态追踪，确保类型安全
- 覆盖咒法学本体 + 46 个附属共 1066 个图案签名
- 媒质消耗估算 + 前置条件提示
- 20 个经典法术示例 + 常见需求模板

## 目录结构

```
hexparse-spell-skill/
├── README.md                            ← 本文件
├── SKILL.md                             ← Skill 主文件（角色 + 规则 + 输出格式）
└── references/
    ├── hexparse_syntax.md               ← HexParse 完整语法参考
    ├── stack_examples.md                ← 20 个经典法术 + 栈状态追踪
    ├── common_recipes.md                ← 常见需求写法模板
    ├── patterns_hexcasting.yaml         ← 本体图案签名（172 个）
    ├── patterns_hexal.yaml              ← Hexal 附属（80 个）
    ├── patterns_moreiotas.yaml          ← MoreIotas 附属（45 个）
    └── patterns_<addon>.yaml × 43       ← 其他附属图案签名
```

## 安装

### Claude Code

```bash
# 全局安装（所有项目可用）
cp -r hexparse-spell-skill/ ~/.claude/skills/hexparse-spell-skill/

# 或者用符号链接
ln -s "$(pwd)/hexparse-spell-skill" ~/.claude/skills/hexparse-spell-skill
```

安装后，在 Claude Code 中对话时会自动加载。也可以用 `/skill` 命令手动激活。

### OpenCode

```bash
# 全局安装
cp -r hexparse-spell-skill/ ~/.agents/skills/hexparse-spell-skill/

# 或者用符号链接
ln -s "$(pwd)/hexparse-spell-skill" ~/.agents/skills/hexparse-spell-skill
```

### Cursor

```bash
# 项目级安装（在项目根目录下执行）
cp -r hexparse-spell-skill/ .cursor/skills/hexparse-spell-skill/
```

### 手动安装（通用）

将整个 `hexparse-spell-skill/` 目录复制到对应工具的 skills 目录下，确保 `SKILL.md` 位于 `skills/hexparse-spell-skill/SKILL.md`。

| 工具 | 路径 | 作用域 |
|---|---|---|
| Claude Code | `~/.claude/skills/hexparse-spell-skill/` | 全局 |
| OpenCode | `~/.agents/skills/hexparse-spell-skill/` | 全局 |
| Cursor | `<project>/.cursor/skills/hexparse-spell-skill/` | 项目级 |

## 使用方式

安装后直接用自然语言描述法术需求即可。例如：

```
生成一个法术：传送到我准星指向的位置
```

```
帮我写一个自动收割农田的法术，需要兼容 Hexal
```

```
生成闪电攻击法术的 HexParse 代码
```

## 生成法术的导入方式

1. 将生成的 HexParse 代码复制到剪贴板
2. 在 Minecraft 中手持法术媒体（Focus / Artifact / Spellbook）
3. 执行 `/hexParse clipboard` 命令
4. 法术写入物品

## 数据来源

- 图案签名：使用 [ExportPatterns](https://github.com/Eternal130/ExportPatterns)从游戏中导出
- 法术示例：来自 [hexParse_scripts](https://github.com/YukkuriC/hexParse_scripts) 仓库（MIT 协议）
- 语法参考：[HexParseMod SYNTAX.md](https://github.com/YukkuriC/HexParseMod/blob/main/SYNTAX.md) / [CONFIGS.md](https://github.com/YukkuriC/HexParseMod/blob/main/CONFIGS.md)

## 注意事项
由于很多法术并没有在手册描述中具体的说明法术效果以及输入输出参数的含义，导致生成的法术会不准确甚至无法使用。尽管已经尽力去优化法术描述，仍然有很多漏网之鱼。

欢迎提交issue/pr 来优化本项目

## 相关链接

- [Hex Casting 官方文档](https://hexcasting.hexxy.media/)
- [HexParse 模组](https://github.com/YukkuriC/HexParseMod) / [Modrinth](https://modrinth.com/mod/hexparse) / [CurseForge](https://www.curseforge.com/minecraft/mc-mods/hexparse)
- [Hex 附属总索引](https://addons.hexxy.media/)
- [MC 百科](https://www.mcmod.cn/class/7853.html)

## 协议

MIT
