# HexParse 常见需求写法模板

> 本文档提供常见法术需求的标准化写法模板。每个模板是可直接复用的代码片段，AI 生成法术时应优先参考这些模式进行组合。
> 图案签名的输入/输出类型详见 `references/patterns_hexcasting.yaml`。

---

## 一、基础操作片段

### 1.1 获取施法者信息

```
// 施法者实体
get_caster                              // → entity(caster)

// 施法者眼睛位置（射线起点）
get_caster entity_pos/eye               // → vector(eye_pos)

// 施法者脚底位置（方块操作起点）
get_caster entity_pos/foot              // → vector(foot_pos)

// 施法者视线方向（单位向量）
get_caster get_entity_look              // → vector(look_dir)

// 施法者手持物品（主手）
get_caster held_item                    // → item

// 施法者副手物品
get_caster held_item/offhand            // → item
```

### 1.2 射线检测

```
// 检测方块（返回命中位置向量）
get_caster entity_pos/eye               // origin
get_caster get_entity_look              // direction
raycast                                 // → vector(block_pos)

// 检测实体（返回命中实体）
get_caster entity_pos/eye
get_caster get_entity_look
raycast/entity                          // → entity

// 检测方块 + 碰撞面方向
get_caster entity_pos/eye
get_caster get_entity_look
2dup raycast rotate_reverse 2dup raycast/axis
// → vector(target), vector(src), vector(dir), vector(face)
```

### 1.3 判断潜行

```
// 输出 bool：是否正在潜行（蹲下）
get_caster get_entity_height num_1.75 less
```

常用作条件分支前置：

```
get_caster get_entity_height num_1.75 less
( ... // 潜行时执行的代码 )
( ... // 站立时执行的代码 )
if eval
```

---

## 二、传送类

### 2.1 闪现（沿视线方向）

```
// 闪现 N 格
get_caster num_<N> blink
// 例：闪现 8 格
get_caster num_8 blink
```

签名：`blink` in: `entity, number` → 消耗约每 2 格 1 紫水晶碎片

### 2.2 传送到指定坐标

```
// 传送施法者到坐标 (X, Y, Z)
get_caster vec_<X>_<Y>_<Z> swap sub teleport
// 或直接用绝对坐标
get_caster vec_<X>_<Y>_<Z> swap entity_pos/foot sub teleport
```

签名：`teleport` in: `entity, vector` → 无消耗

### 2.3 传送到准星指向的方块

```
// blink 版：沿视线闪现
get_caster entity_pos/eye
get_caster get_entity_look
raycast
get_caster swap entity_pos/eye sub abs
get_caster swap blink
```

### 2.4 传送实体到指定位置

```
// 将栈上的实体传送到栈上的位置
// 栈：[entity, vector(target_pos)]
swap entity_pos/foot sub teleport
```

### 2.5 区域传送（传送附近所有实体）

```
// 传送 20 格内所有掉落物品到指定位置
( duplicate duplicate entity_pos/foot <TARGET_POS> swap sub teleport )
type/entity_item
get_caster entity_pos/foot
num_20
zone_entity/type
for_each
```

---

## 三、攻击类

### 3.1 闪电

```
// 对准星命中的实体发射闪电飞弹（需要 hexal）
get_caster entity_pos/eye
get_caster get_entity_look \2 mul_dot
\320
hexal:wisp/summon/projectile
charge_media
```

### 3.2 爆炸

```
// 在指定位置产生强度 N 的爆炸
<POS_VECTOR> num_<N> explode
// 例：准星处爆炸
get_caster entity_pos/eye get_caster get_entity_look raycast
num_4 explode
```

签名：`explode` in: `vector, number`

### 3.3 带火爆炸

```
// 同爆炸但带火焰
<POS_VECTOR> num_<N> explode/fire
```

### 3.4 给实体伤害

```
// 造成 N 点伤害
<ENTITY> num_<N> punch_entity
```

签名：`punch_entity` in: `entity, number`

### 3.5 锥形范围攻击

```
// 对视线前方锥形范围内的实体造成伤害
get_caster entity_pos/eye duplicate
num_<RANGE> zone_entity/not_player swap
num_<RANGE> zone_entity/living
and_bit
\[
    duplicate entity_pos/eye
    get_caster entity_pos/eye sub
    duplicate abs_len div_cross
    get_caster get_entity_look mul_dot
    num_<COS_THRESHOLD> less
    \[ pop \]
    \[ num_<DAMAGE> punch_entity \]
    if eval
\] swap for_each pop
```

参数说明：
- `<RANGE>`: 搜索半径（如 30）
- `<COS_THRESHOLD>`: 锥形半角的 cos 值（0.5 ≈ 60°，0.7 ≈ 45°）
- `<DAMAGE>`: 伤害值（100 ≈ 一击必杀）

---

## 四、方块操作类

### 4.1 破坏方块

```
// 破坏指定位置的方块
<POS_VECTOR> break_block
```

签名：`break_block` in: `vector` → 消耗约 1/8 紫水晶粉

### 4.2 放置方块

```
// 在指定位置放置方块（从背包取方块）
<POS_VECTOR> place_block
```

### 4.3 构筑方块（消耗媒质创建）

```
<POS_VECTOR> conjure_block     // 构筑方块，约 1 紫水晶粉
<POS_VECTOR> conjure_light     // 构筑光源，约 1 紫水晶粉
```

### 4.4 制造/清除水

```
<POS_VECTOR> create_water      // 生成水源，约 1 紫水晶粉
<POS_VECTOR> destroy_water     // 清除流体，约 2 充能紫水晶
```

### 4.5 批量破坏区域方块

```
// 破坏准星前方 3D 区域内的所有方块
// 使用 for_each + mask 遍历偏移列表
( break_block pop ) swap for_each
```

### 4.6 过滤特定类型方块

```
// 只对特定类型方块执行操作（如紫水晶块）
(
    duplicate type/to_item ( type/block_<BLOCK_ID> ) splat equals
    ( <ACTION> )       // 匹配时执行
    ( pop )            // 不匹配时跳过
    if eval
) swap for_each
```

### 4.7 骨粉催生

```
<POS_VECTOR> bonemeal    // 约 1 紫水晶粉
```

---

## 五、物品与实体操作

### 5.1 获取区域内实体

```
// 按类型获取范围内实体
<ENTITY_TYPE>           // 如 type/entity_item
<POS_VECTOR>            // 搜索中心
num_<RANGE>             // 搜索半径（如 num_20）
zone_entity/type        // → [entity_list]

// 获取非玩家活体
<POS_VECTOR> num_<RANGE> zone_entity/not_player
<POS_VECTOR> num_<RANGE> zone_entity/living
and_bit                 // 取交集
```

zone_entity 变体：`zone_entity/type`, `zone_entity/not_player`, `zone_entity/living`, `zone_entity/not_living`, `zone_entity/item`

### 5.2 推动实体

```
// 沿指定方向推动实体
<ENTITY> <DIRECTION_VECTOR> add_motion
// 力度 = 向量模长的平方
```

### 5.3 收集附近掉落物

```
// 收集 20 格内所有掉落物品并传送到指定位置
( duplicate duplicate entity_pos/foot <TARGET_POS> swap sub teleport )
type/entity_item
get_caster entity_pos/foot
num_20
zone_entity/type
for_each
```

### 5.4 获取实体属性

```
entity_pos/eye        // entity → vector(eye_pos)
entity_pos/foot       // entity → vector(foot_pos)
get_entity_look       // entity → vector(look_dir)
get_entity_height     // entity → num(height)
get_entity_velocity   // entity → vector(velocity)
entity_health/heart   // entity → num(health)
entity_health/max     // entity → num(max_health)
```

---

## 六、列表与循环

### 6.1 遍历列表执行操作

```
// 对列表中每个元素执行 lambda
( <操作> ) swap for_each
// for_each 签名：in: lambda, list → list
// lambda 执行时栈顶为当前元素
```

### 6.2 生成数字范围列表

```
// 生成 [0, 1, 2, ..., N-1]
num_0 empty_list swap
( mask_vvv ( duplicate num_1 add rotate_reverse append swap ) splat )
num_<N> duplicate_n num_<N> last_n_list for_each eval mask_v
```

### 6.3 生成 3D 偏移列表

```
// 生成 [-1,0,1] × [-1,0,1] × [-1,0,1] 共 27 个偏移向量
( [-1,0,1] 3 ) splat duplicate_n
( rotate_reverse ( swap ( construct_vec add ) swap for_each mask_vvv- splat ) swap for_each mask_vvv- splat ) swap for_each mask_vvv-
```

### 6.4 条件过滤列表

```
// 过滤列表，只保留满足条件的元素
// 利用 mind_stack 作为临时存储
( duplicate <条件判断>
  ( mind_stack/push )
  ( pop )
  if eval
) swap for_each
// 最后从 mind_stack 取出所有匹配元素
```

### 6.5 嵌套循环

```
// 三层嵌套 for_each
\[\[\[
    <内层操作>
\] read/local for_each mask_vvv
\] read/local for_each mask_vv
\] read/local for_each mask_v
```

mask 说明：
- `mask_v` = 保留 1 个元素（去掉循环计数器）
- `mask_vv` = 保留 2 个元素
- `mask_vvv` = 保留 3 个元素

---

## 七、控制流

### 7.1 条件分支（if-else）

```
// 栈顶必须为 bool
<条件> → bool
( <true分支> )       // true 时执行
( <false分支> )      // false 时执行
if eval
```

签名：`if` in: `bool, pattern, pattern` → 消耗第一个 pattern，执行第二个

### 7.2 执行代码（eval）

```
// 执行栈顶的 Lambda（推荐）
( <图案序列> ) eval

// 执行单个图案（用考察引用）
\ <图案> eval
```

⚠️ **注意**：`eval` 需要接收 **PatternIota（Lambda）** 作为执行目标。必须用 `()` 包裹要执行的代码，**不要用 `[]`**。`[]` 产生的是 ListIota（纯数据），eval 无法正确执行。

### 7.2.1 写入物品（craft 系列）

所有 craft 系列图案（craft/artifact、craft/cypher、craft/trinket、craft/scroll）的第二个参数类型为 `[pattern]`，必须使用 Lambda：

```
// 正确：用 Lambda 写入造物
get_caster entity_pos/eye                              // 获取掉落物实体
( <要写入物品的法术代码> )                               // Lambda 法术体
craft/artifact

// 错误：用列表写入 — 造物无法执行列表内容
get_caster entity_pos/eye
[ <要写入物品的法术代码> ]                               // ❌ 这是 ListIota
craft/artifact
```

### 7.3 循环（for_each）

```
// 对列表每个元素执行 lambda
( <lambda体> ) swap for_each
```

### 7.4 递归（使用 local 变量自引用）

```
// 模式：将 lambda 自身写入 local 变量，递归调用 read/local
( <递归体，内含 read/local eval 进行递归调用> ) duplicate write/local eval
```

### 7.5 延迟执行（需要 hex_playground）

```
// 20 ticks（1 秒）后执行 lambda
( <lambda> ) num_20 mind_env/schedule
```

---

## 八、变量存储

### 8.1 local 变量（Raven 的计谋）

```
// 写入 local（索引 N）
<VALUE> num_<N> write/local

// 读取 local（索引 N）
num_<N> read/local

// 常用模式：存储多个值
get_caster entity_pos/eye get_caster get_entity_look
num_2 last_n_list write/local    // 存储 [eye_pos, look_dir] 到 local[2]

// 取出使用
read/local splat                 // 展开 [eye_pos, look_dir]
```

签名：`write/local` in: `any, number`；`read/local` in: `number` → `any`

### 8.2 mind_stack（需要 hex_playground）

```
// 压入 mind_stack
<Value> mind_stack/push

// 弹出 mind_stack
mind_stack/pop

// 检查 mind_stack 大小
mind_stack/size
```

---

## 九、向量运算

### 9.1 基本运算

```
// 向量加法
<vector1> <vector2> add         // → vector

// 向量减法
<vector1> <vector2> sub         // → vector

// 向量 × 标量
<vector> <num> mul              // → vector

// 向量 / 标量
<vector> <num> div              // → vector

// 向量点乘
<vector1> <vector2> mul_dot     // → num

// 向量叉乘
<vector1> <vector2> cross       // → vector

// 向量长度
<vector> abs_len                // → num

// 向量归一化
<vector> duplicate abs_len div_cross    // → vector(unit)
```

### 9.2 向量构造/拆解

```
// 三个数 → 向量（栈底为 X，中间为 Y，栈顶为 Z）
<X> <Y> <Z> construct_vec      // → vector(X, Y, Z)

// 向量 → 三个数（栈底为 X，中间为 Y，栈顶为 Z）
<vector> deconstruct_vec        // → X, Y, Z
```

### 9.3 常用常量向量

```
const/vec/px    // (1, 0, 0)
const/vec/py    // (0, 1, 0)
const/vec/pz    // (0, 0, 1)
const/vec/ny    // (0, -1, 0)  — 向下
vec             // (0, 0, 0)   — 零向量
```

---

## 十、常用组合模式

### 10.1 "在准星指向处做某事"

```
get_caster entity_pos/eye get_caster get_entity_look raycast
// 栈顶：命中位置的 vector
// 然后接任何需要 vector 的操作：
// break_block / place_block / conjure_block / explode / ...
```

### 10.2 "对准星指向的实体做某事"

```
get_caster entity_pos/eye get_caster get_entity_look raycast/entity
// 栈顶：命中实体
// 然后接任何需要 entity 的操作：
// punch_entity / teleport / add_motion / ...
```

### 10.3 "获取某位置方块类型"

```
<POS_VECTOR> type/to_item    // vector → item_type
```

### 10.4 "判断两个类型是否相同"

```
<item1> ( <item2> ) splat equals   // → bool
```

### 10.5 "重复执行 N 次"

```
null num_<N> duplicate_n num_<N> last_n_list
( <操作> ) swap for_each mask_v
```

### 10.6 "延时后执行"（需要 hex_playground）

```
( <lambda体> ) num_<TICKS> mind_env/schedule
// 20 ticks = 1 秒
```

### 10.7 "从背包取物品放方块"

```
// place_block 从背包自动取匹配方块放置
<POS_VECTOR> place_block    // 消耗约 1/8 紫水晶粉
```

### 10.8 "广播消息到聊天栏"

```
"消息内容" print
```

---

## 十一、法术环（Spell Circle）专用

### 11.1 获取法术环信息

```
circle/impetus_pos     // → vector（促动石位置）
circle/impetus_dir     // → vector（促动石朝向）
circle/bounds/min      // → vector（范围西北下角）
circle/bounds/max      // → vector（范围东南上角）
```

---

## 十二、媒质消耗速查

| 操作 | 大约消耗 |
|---|---|
| `blink` | 每 2 格 ≈ 1 紫水晶碎片 |
| `teleport` | 无消耗 |
| `break_block` | ≈ 1/8 紫水晶粉 |
| `place_block` | ≈ 1/8 紫水晶粉 |
| `conjure_block` | ≈ 1 紫水晶粉 |
| `conjure_light` | ≈ 1 紫水晶粉 |
| `create_water` | ≈ 1 紫水晶粉 |
| `destroy_water` | ≈ 2 充能紫水晶 |
| `explode` | 与强度成正比 |
| `lightning` | 高级法术，需要解锁 |
| `add_motion`（首次） | 向量模长² 个紫水晶粉 |
| `add_motion`（非首次） | 额外 +1 紫水晶粉 |
| `bonemeal` | ≈ 1 紫水晶粉 |
| `flight` | 持续消耗 |
| `charge_media` | 补充媒质（用于飞弹等） |

---

## 十三、完整法术模板

以下模板可直接填参数生成完整法术。

### 模板 A：简单即时法术

```
// 适用：单次操作（闪现、爆炸、打印等）
get_caster entity_pos/eye get_caster get_entity_look
raycast              // 或 raycast/entity
<操作图案>
```

### 模板 B：潜行切换法术

```
// 适用：两种模式（潜行/站立各一种效果）
get_caster get_entity_height num_1.75 less
( ... // 潜行时操作 )
( ... // 站立时操作 )
if eval
```

### 模板 C：区域批量操作

```
// 适用：对某范围内所有实体/方块执行统一操作
( duplicate <操作> pop )              // lambda
<ENTITY_TYPE>                          // 实体过滤器（或偏移列表）
get_caster entity_pos/foot             // 搜索中心
num_<RANGE>                            // 搜索半径
zone_entity/type                       // 区域查询
for_each                               // 批量执行
```

### 模板 D：条件执行法术

```
// 适用：根据某种条件决定是否执行
<条件判断> → bool
( <满足条件时的操作> )
( <不满足时的操作> )   // 可为空列表 []
if eval
```

### 模板 E：Lambda + eval 复用

```
// 适用：定义可复用的代码片段
( <代码体> )                          // 定义 lambda
duplicate write/local                  // 保存到 local 变量
eval                                   // 首次执行
// 后续可通过 read/local eval 再次调用
```
