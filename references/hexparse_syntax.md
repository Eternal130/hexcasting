# HexParse 完整语法参考

基于 HexParseMod 官方 [SYNTAX.md](https://github.com/YukkuriC/HexParseMod/blob/main/SYNTAX.md) 与 [CONFIGS.md](https://github.com/YukkuriC/HexParseMod/blob/main/CONFIGS.md) 整理。AI 生成的法术代码**必须严格遵循此格式**。

---

## 一、核心语法

### 1.1 普通图案（Normal Pattern）

用注册 ID 匹配静态图案。支持短名（省略命名空间）和全限定名。

```
get_caster
entity_pos/eye
raycast
```

- 命名空间 `hexcasting:` 通常可省略
- 附属图案同样用注册 ID，短名由 `AlwaysShortName` 配置控制

### 1.2 高级法术（Great Spell）

受 `ParseGreatSpells` 配置控制。默认模式下（`BY_SCROLL`），需要通过 `Learn Great Patterns` 图案解锁后才能从文本解析。

```
lightning
brainsweep
```

### 1.3 Mask 图案（Bookkeeper's Gambit）

```
mask_--vv--
mask_nneqqa
mask_dd
```

- `-` 表示保留该位置的 iota
- `v` / `e` / `w` / `d` / `a` / `q` / `s` 等表示方向，用于排除对应位置的 iota

### 1.4 数字图案（Numerical Reflection）

```
num_1.375
num_-5
num_0
```

- 支持整数和小数（含负数）
- 输出 PatternIota（Numerical Reflection 图案）

### 1.5 原始角度图案（Raw Pattern）

直接用角度签名描述图案：

```
_wedsaq
aqawed
```

- 以 `_` 开头表示从中心开始
- 后续字符为角度方向：`w`/`a`/`q`/`e`/`d`/`s`

### 1.6 非功能性图案

| HexParse 语法 | 对应图案 | 说明 |
|---|---|---|
| `(` | Introspection | 内省 — 开始定义 lambda |
| `)` | Retrospection | 反思 — 结束 lambda |
| `\` 或 `escape` | Consideration | 考察 — 将图案本身作为 iota 压入 |

### 1.7 嵌套列表与 Lambda

列表用 `[` `]`，lambda 用 `(` `)`，**两对分隔符必须各自配对**，不可混用。

```
[ get_caster entity_pos/eye ]
```

- `[` 开始列表，`]` 结束列表 — 产生 **ListIota**（纯数据集合）
- `(` 开始 lambda，`)` 结束 lambda — 产生 **PatternIota**（可执行闭包）
- 可任意深度嵌套
- 通常与 `eval`、`for_each`、`craft/*`、`if` 等图案配合使用

#### `[` vs `(` 选择指南

| 场景 | 使用 | 原因 |
|---|---|---|
| craft 系列图案写入的法术代码 | `()` | 需要可执行的 PatternIota |
| if 的 true/false 分支 | `()` | if 参数类型为 pattern |
| for_each 的循环体 | `()` | 需要可执行的 Lambda |
| eval 的执行目标 | `()` | 需要执行一段代码 |
| for_each 的遍历目标（被遍历的数据） | `[]` | 纯数据集合 |
| 一组坐标、实体、物品等数据 | `[]` | 纯数据集合 |

**核心判断**：如果这段代码需要被 **执行**（eval / if / for_each 循环体 / craft 写入），用 `()`。如果是**数据**（遍历目标 / 坐标集），用 `[]`。

示例 — 列表内嵌套 lambda 并立即执行：

```
[ ( get_caster entity_pos/eye ) eval ]
```

示例 — 用 lambda 定义循环体：

```
( get_caster entity_pos/eye raycast break_block ) swap for_each
```

示例 — 用 lambda 写入造物：

```
get_caster entity_pos/eye
( read eval )
craft/artifact
```

---

## 二、常量语法

### 2.1 数字常量

直接写数字，输出 DoubleIota：

⚠️ **注意**：DoubleIota 不能被 eval（赫尔墨斯之策略）执行。如果法术需要写入物品后 eval 运行，必须使用 `num_` 前缀（见 §1.4 数字图案）。

```
114514
3.14
-42
0.5
```

### 2.2 向量常量

```
vec              // (0, 0, 0)
vec_5_1_4        // (5, 1, 4)
vec_19_19        // (19, 19, 0) — 未指定的轴自动为 0
vec_0_-3_7       // (0, -3, 7)
```

### 2.3 布尔常量

不区分大小写：

```
true
True
TRUE
false
False
FALSE
```

### 2.4 空值

不区分大小写：

```
null
NULL
```

### 2.5 垃圾值

不区分大小写：

```
garbage
GARBAGE
```

### 2.6 实体引用

```
entity_<UUID>    // 如 entity_deadbeef-c0de-cafe-babe-114514191981
```

### 2.7 施法者引用

```
self
myself
```

---

## 三、注释与格式

### 3.1 Iota 注释

```
comment_这是一段注释
```

- 显示为文本但不执行
- 与字符串有相同的字符限制（不支持特殊字符、空格等）
- 解析行为受 `CommentParsingMode` 配置控制

### 3.2 C 风格注释

需要 `CommentParsingMode=ALL`：

```
// 这是行注释
/* 这是块注释 */
```

### 3.3 缩进

```
tab_4        // 换行 + 4 个空格缩进
indent_8     // 换行 + 8 个空格缩进
tab          // 换行 + 默认缩进
```

- 解析行为受 `IndentParsingMode` 配置控制
- 多行输入时缩进会自动转换为 `tab_N`

### 3.4 空行控制

`MaxBlankLineCount` 配置控制连续空行数量，超出的空行会被忽略。

---

## 四、宏与方言

### 4.1 方言映射（Dialect）

```
thoth
iris
```

- 玩家在游戏内自定义的名称映射
- 不是所有用户都有定义，**生成代码时应优先使用标准图案 ID**

### 4.2 宏展开（Macro）

```
#aimed
#read_circle_corners
```

- `#` 开头的标识符
- 玩家在游戏内预定义的代码片段
- **不是所有用户都有定义，生成代码时应避免使用宏**

---

## 五、附属 Iota 语法（插件解析器）

### 5.1 Iota 类型（MoreIotas / Hexal）

```
type_pattern                        // PatternIota 类型
type/iota_moreiotas:string          // 全限定名
type/entity                         // EntityIota 类型
type/iota_hexcasting:list           // ListIota 类型
```

- 命名空间 `hexcasting:` 可省略

### 5.2 实体类型（MoreIotas / Hexal）

```
type/entity_minecraft:warden
type/entity_creeper
```

- `minecraft:` 命名空间可省略

### 5.3 物品类型（MoreIotas / Hexal）

```
type/item_golden_apple
type/item_diamond_sword
```

### 5.4 方块类型（MoreIotas / Hexal）

```
type/block_amethyst_block
type/block_stone
```

### 5.5 字符串（MoreIotas）

简单形式 — 不支持空格和特殊字符：

```
str_foobar
str_hello_world
```

引号形式 — 支持常见转义：

```
"foo"
"\"bar\""
"hello world"
```

### 5.6 矩阵（MoreIotas）

```
matrix_1_1_0
mat_2_2_114_514_19.19_810
```

格式：`matrix_<行数>_<列数>_<元素1>_<元素2>_...` 或 `mat_<行数>_<列数>_...`
元素按行优先顺序排列。

### 5.7 门 / Gate（Hexal）

```
gate                                          // 未绑定的门
gate_114_514_1919                             // 位置绑定（vec3 各轴）
gate_0_1_0_self                               // 实体绑定（self = 施法者）
gate_0_deadbeef-c0de-cafe-babe-114514191981   // 实体绑定（UUID）
```

⚠️ 解析产生的门具有负数 ID，可能与已有的门冲突。安全敏感场景应自行生成 ID。

### 5.8 微粒 / Mote（Hexal）

```
mote_deadbeef-c0de-cafe-babe-114514191981_0
```

格式：`mote_<UUID>_<索引>`

### 5.9 属性 / Property（Hexcellular）

```
prop_imaprop          // 通用属性
property_ImAPropToo   // 同上，别名
myprop_imaprop        // 玩家专属属性
myprop_ImAPropToo
```

⚠️ 解析产生的属性名以下划线开头，可能冲突。创建属性有额外媒质消耗（约 5 个充能紫水晶）。

### 5.10 复制 Mask（HexFlow）

```
copy_mask_nn----
copy_mask_n-n-n
```

- Electric Fisherman（复制 Mask）特殊图案
- 每个字符表示一个栈位置：`n` = 不复制，其他方向字符 = 复制该位置

### 5.11 空间印记 / Dimension（Oneironaut）

```
dim_oneironaut:noosphere
dim_minecraft:overworld
```

- `minecraft:` 命名空间可省略

### 5.12 状态效果 / Potion（Ephemera）

```
potion_hexcasting:enlarge_grid
potion_speed
```

- `minecraft:` 命名空间可省略

### 5.13 标识符 / Identifier（HexPose）

```
id_bedrock
id_hexcasting:focus
```

- `minecraft:` 命名空间可省略

### 5.14 符文 / Glyph（Hex-Ars-Linker）

```
glyph_touch
glyph_ars_nouveau:glyph_projectile
glyph_hex_ars_link:hex_callback
```

- `ars_nouveau` 命名空间和 `glyph_` 路径前缀可省略

---

## 六、配置与兼容性

生成代码时需注意以下配置会影响解析行为：

### 6.1 高级法术控制 `ParseGreatSpells`

| 模式 | 值 | 说明 |
|---|---|---|
| 默认 | `BY_SCROLL` | 高级法术需通过 `Learn Great Patterns` 图案解锁 |
| 简单 | `ALL` | 不限制，可自由使用 |
| 禁用 | `DISABLED` | 不限制 |

**建议**：生成代码时默认包含高级法术，但在备注中提醒用户需要在游戏内解锁。

### 6.2 注释解析 `CommentParsingMode`

| 模式 | 值 | 说明 |
|---|---|---|
| 全部 | `ALL` | `comment_` + `/* */` + `//` 均支持 |
| 手动（默认） | `MANUAL` | 仅 `comment_` 形式 |
| 禁用 | `DISABLED` | 不解析任何注释 |

**建议**：生成代码时使用 `comment_` 形式（兼容性最好）。

### 6.3 缩进解析 `IndentParsingMode`

| 模式 | 值 | 说明 |
|---|---|---|
| 全部（默认） | `ALL` | 自动将缩进转换为 `tab_N` |
| 手动 | `MANUAL` | 仅接受显式 `tab_N` |
| 禁用 | `DISABLED` | 不解析缩进 |

### 6.4 未知 Iota 处理 `ShowUnknownNBT`

导出文本时遇到不支持的 iota 类型：

| 模式 | 值 | 输出 |
|---|---|---|
| 保持可逆（默认） | `KEEP_NBT` | `nbt_<Base64>` 可重新导入 |
| 显示 NBT | `SHOW_NBT` | `UNKNOWN(NBT 字符串)` |
| 简单 | `SIMPLE` | `UNKNOWN` |

### 6.5 其他配置

| 配置项 | 类型 | 说明 |
|---|---|---|
| `MaxBlankLineCount` | int | 允许的最大连续空行数 |
| `AddIndentInsideMacro` | bool | 宏内部的缩进是否转换为 `tab_N` |
| `AlwaysShortName` | bool | 强制使用短 ID（包括附属图案） |
| `ParserBaseCost` | int | 每个 iota 的基础解析消耗（注释/缩进除外） |
| `FairPlayPropNames` | bool | 基于输入字符串随机化属性名 |
| `ShowColorfulNested` | bool | 是否为嵌套列表着色 |

---

## 七、生成代码规范

### 7.1 必须遵循

1. **图案 ID 精确**：使用 YAML 签名表中的注册 ID，不可猜测或编造
2. **栈必须平衡**：每个图案的输入输出类型必须匹配
3. **使用标准语法**：优先使用图案 ID，避免使用宏和方言
4. **注释用 `comment_`**：兼容性最好
5. **数字用 `num_` 前缀**：所有数字常量必须使用 `num_` 前缀（如 `num_8`），禁止裸数字（如 `8`），以确保 eval 兼容性

### 7.2 输出格式

```
法术名称
媒质消耗：XXX（约 XXX 紫水晶粉）
前置条件：XXX

// HexParse 代码
self
entity_pos/eye
raycast
blink

// 栈追踪
// [] → self → [entity]
// [entity] → entity_pos/eye → [vector]
// [vector] → raycast → [vector(hit)]
// [vector(hit)] → blink → []
```

### 7.3 注意事项

- 命名空间 `hexcasting:` 和 `minecraft:` 通常可省略
- 高级法术受游戏内进度控制
- 宏和方言需要玩家预先定义，不保证所有用户都有
- 向量未指定的轴自动为 0
- 字符串简单形式不支持空格和特殊字符，需要时用引号形式
