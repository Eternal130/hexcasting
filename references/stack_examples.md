# HexParse 经典法术示例（含栈状态追踪）

> 来源：[hexParse_scripts](https://github.com/YukkuriC/hexParse_scripts) 仓库 + 手动编写的简化教学版本。
> 每个示例包含：法术说明 → HexParse 代码 → 逐步栈状态追踪。
> 图案签名详见 `references/patterns_hexcasting.yaml` 等文件。

---

## 入门级（1-3 步）

### 1. 闪现传送（Blink）

效果：施法者向前闪现 8 格。

```
get_caster num_8 blink
```

```
// 栈追踪：初始 []
get_caster   // [] → [entity(caster)]
num_8        // [entity] → [entity, 8]
blink        // [entity, 8] → []  // 施法者沿视线方向传送 8 格
// 媒质消耗：每 2 格约 1 个紫水晶碎片 ≈ 4 碎片
```

---

### 2. 闪电打击（Throw Lightning）

效果：对准星瞄准的实体发射追踪闪电的飞弹。

```
get_caster entity_pos/eye
get_caster get_entity_look \2 mul_dot
\320
hexal:wisp/summon/projectile
charge_media
```

```
// 栈追踪：初始 []
get_caster              // [] → [entity(caster)]
entity_pos/eye          // [entity] → [vector(eye_pos)]
get_caster              // [vector] → [vector, entity]
get_entity_look         // [vector, entity] → [vector, vector(look)]
\2                      // [vector, vector] → [vector, vector, 2]  // 考察 + 裸数字 = 2 个 iota
mul_dot                 // [vector, vector, 2] → [vector, vector(scaled)]  // 速度向量 = 视线 × 2
\320                    // [vector, vector(scaled)] → [vector, vector(scaled), 320]
hexal:wisp/summon/projectile  // [origin, velocity, 320] → [wisp]  // 召唤飞弹
charge_media            // [wisp] → [wisp]  // 补充飞弹媒质
```

---

### 3. 准星处爆炸（Explode At）

效果：在准星指向的位置产生 1.5 强度爆炸，先放水再爆。

```
\5 duplicate_n
break_block
create_water
\1.5 explode
conjure_block
break_block
```

```
// 栈追踪：初始 []
// 此法术使用 duplicate_n 产生占位元素用于控制执行次数等
\5             // [] → [5]  // 考察 + 裸数字 = 2 个 iota
duplicate_n    // [5] → [5, ...]  // 复制栈顶 N 次（用于后续图案的参数）
break_block    // [...] → [...]  // 破坏准星处方块
create_water   // [...] → [...]  // 在该位置放水
\1.5           // [...] → [..., 1.5]  // 考察 + 裸数字
explode        // [..., 1.5] → [...]  // 1.5 强度爆炸
conjure_block  // [...] → [...]  // 构筑方块填补
break_block    // [...] → [...]  // 再破坏
```

---

### 4. 制造充电瓶（Make Phial）

效果：对准星瞄准的实体制造一个充电瓶（媒体电池）。

```
get_caster entity_pos/eye
get_caster get_entity_look
raycast/entity
craft/battery
```

```
// 栈追踪：初始 []
get_caster       // [] → [entity(caster)]
entity_pos/eye   // [entity] → [vector(eye_pos)]
get_caster       // [vector] → [vector, entity]
get_entity_look  // [vector, entity] → [vector, vector(look)]
raycast/entity   // [origin, direction] → [entity(target)]  // 射线检测命中实体
craft/battery    // [entity] → []  // 将目标实体的意识封入充电瓶
```

---

### 5. 检测是否潜行（IsSneaking）

效果：判断施法者是否正在潜行（蹲下）。常作为条件分支的前置。

```
get_caster get_entity_height num_1.75 less
```

```
// 栈追踪：初始 []
get_caster          // [] → [entity(caster)]
get_entity_height   // [entity] → [num(height)]
num_1.75               // [num] → [num, 1.75]  // Numerical Reflection 图案
less                // [num, 1.75] → [bool]  // 身高 < 1.75 说明正在潜行
```

---

### 6. 打印消息（Print）

效果：打印一个字符串到聊天栏。

```
"Hello, HexCasting!" print
```

```
// 栈追踪：初始 []
"Hello, HexCasting!"  // [] → [string]
print                  // [string] → []  // 输出到聊天栏
// 需要 MoreIotas 支持字符串 iota
```

---

## 中级（条件 / 循环 / 列表操作）

### 7. 条件传送（Entity Mover）

效果：潜行时记录目标位置，站立时将视线对准的实体传送到记录位置。

```
get_caster get_entity_height num_1.75 less  comment_check-sneaking
(  // shift: 记录目标到 mind_stack
    mind_stack/size num_0 greater
    ( (mind_stack/pop) splat; mind_stack/size duplicate_n mind_stack/size last_n_list eval sentinel/destroy )
    ( get_caster entity_pos/foot duplicate sentinel/create mind_stack/push )
    if eval
)
(  // normal: 传送实体到记录位置
    get_caster entity_pos/eye get_caster get_entity_look raycast/entity
    duplicate entity_pos/foot mind_stack/pop duplicate mind_stack/push swap sub teleport
)
if eval
```

```
// 栈追踪（简化）：
// [] → get_caster → [entity]
// → get_entity_height → [1.8]（站立时）
// → num_1.75 → [1.8, 1.75]
// → less → [false]
// → if eval → 执行第二个分支（传送）

// 潜行时 [true] → 执行第一个分支（记录位置）
// 需要 hex_playground（mind_stack）支持
```

---

### 8. 爆破闪现（Explosive Blink）

效果：先闪现 2 次（每次 8 格），然后在旧位置产生多次爆炸。

```
get_caster num_8 blink get_caster num_8 blink
( get_caster num_5 blink get_caster entity_pos/foot (10) splat explode )
null num_10 duplicate_n num_10 last_n_list
for_each
```

```
// 栈追踪：
// 第一阶段：闪现 ×2
get_caster  // [] → [entity]
num_8       // [entity] → [entity, 8]
blink       // [entity, 8] → []  // 闪现 8 格
get_caster  // [] → [entity]
num_8       // [entity] → [entity, 8]
blink       // [entity, 8] → []  // 再闪现 8 格（共 16 格）

// 第二阶段：在旧位置爆炸
( get_caster num_5 blink ... explode )  // [] → [lambda]  // 爆炸 lambda
null            // [lambda] → [lambda, null]
num_10          // [lambda, null] → [lambda, null, 10]
duplicate_n     // 复制 10 份 null
num_10 last_n_list  // 取栈顶 10 个 null 组成列表 → [lambda, [null×10]]
for_each        // 对列表每个元素执行 lambda → []  // 爆炸 10 次
```

---

### 9. 收集附近物品（Collect Near Items）

效果：将附近的掉落物品全部传送到指定位置。需要 MoreIotas/Hexal。

```
(
    duplicate duplicate entity_pos/foot vec_4.5_101_-14.5 swap sub
    teleport
)
type/entity_item
get_caster entity_pos/foot
\20
zone_entity/type
for_each
```

```
// 栈追踪：
// 步骤1：定义传送 lambda
( duplicate duplicate entity_pos/foot vec_4.5_101_-14.5 swap sub teleport )
// [] → [lambda(tp)]

// 步骤2：获取实体类型过滤器
type/entity_item    // [lambda] → [lambda, entity_type(item)]

// 步骤3：获取搜索中心和范围
get_caster          // [lambda, entity_type] → [lambda, entity_type, entity]
entity_pos/foot     // [lambda, entity_type, entity] → [lambda, entity_type, vector(pos)]
\20                 // [lambda, entity_type, vector] → [lambda, entity_type, vector, 20]  // 考察 + 裸数字

// 步骤4：区域查询
zone_entity/type    // [lambda, entity_type, vector, 20] → [lambda, [entity...]]  // 20格内所有掉落物品

// 步骤5：逐个传送
for_each            // [lambda, [entity...]] → []  // 每个物品传送到 (4.5, 101, -14.5)
```

---

### 10. 过滤方块（Filter Block）

效果：对一组位置向量中，只保留指定类型（如紫水晶块）的位置。

```
\_s comment_placeholder
(
    duplicate type/to_item ( type/block_amethyst_block ) splat equals
    ( mind_stack/push )
    ( pop )
    if eval
) swap for_each
```

```
// 栈追踪（假设输入栈有 [list_of_vectors, placeholder]）：
// 外层已在栈上准备了 [list, sentinel]

// 对列表中每个 vector 执行 lambda：
duplicate          // [vec] → [vec, vec]
type/to_item       // [vec, vec] → [vec, item_type]
( type/block_amethyst_block ) splat  // [vec, item_type] → [vec, item_type, target_type]
equals             // [vec, item_type, target_type] → [vec, bool]
( mind_stack/push )  // 如果匹配 → 压入 mind_stack
( pop )              // 如果不匹配 → 丢弃
if eval             // 根据布尔值执行对应分支 → []
```

---

### 11. 延迟循环（Eval Every Second）

效果：每秒执行一次指定代码，实现定时循环。需要 hex_playground。

```
\[ ([])splat splat
    ( comment_code-body ) splat eval;
    stack_len last_n_list ( 114514 ) splat
    duplicate ( 13 ) splat swap replace
    num_1 rotate replace
    num_20 mind_env/schedule
]
readable
( comment_schedule-offhand read print num_6 swap replace remove_comments duplicate ( 13 ) splat swap replace eval )
( comment_else-cancel empty_list num_0 mind_env/schedule )
if eval
```

```
// 核心：mind_env/schedule 实现延迟执行
// num_20 = 20 ticks = 1 秒后再次调度
// 使用 readable 检查副手物品状态决定继续或取消
```

---

### 12. 斐波那契数列（Fibonacci）

效果：计算第 N 个斐波那契数（递归实现，使用 write/local 缓存）。

```
// 输入：数字 N
(  duplicate num_1 less_eq
   ( pop num_1 )
   ( duplicate num_1 sub read/local eval
     swap num_2 sub read/local eval add )
   if eval
) duplicate write/local eval
```

```
// 栈追踪（以 fib(5) 为例）：
// [] → 5 → [5]
// 闭包被写入 local 变量（自身引用用于递归）

// fib(5): 5 > 1 → 计算 fib(4) + fib(3)
// fib(4): 4 > 1 → 计算 fib(3) + fib(2)
// fib(3): 3 > 1 → 计算 fib(2) + fib(1)
// fib(2): 2 > 1 → 计算 fib(1) + fib(0)
// fib(1): 1 ≤ 1 → 返回 1
// fib(0): 0 ≤ 1 → 返回 1
// 最终结果：[8]  // fib(5) = 8
```

---

## 高级（复杂法术）

### 13. 锥形击杀区（Cone Kill Zone）

效果：在视线前方锥形范围内，对所有非玩家生物造成 100 伤害，拾取掉落物。

```
// 获取范围内所有非玩家活体
get_caster entity_pos/eye duplicate
\30 zone_entity/not_player swap
\30 zone_entity/living
and_bit

// 锥形过滤 + 击杀
\[
    duplicate entity_pos/eye
    get_caster entity_pos/eye sub
    duplicate abs_len div_cross
    get_caster get_entity_look mul_dot
    \0.5 less
    \[ pop ]
    \[ \100 punch_entity ]
    if eval
\] swap for_each pop

// 拾取掉落物
get_caster entity_pos/eye
\30 zone_entity/not_living
\[ ... \] swap for_each
```

```
// 核心逻辑：
// 1. zone_entity/not_player + zone_entity/living 取交集 → 所有敌对/中立生物
// 2. 计算每个实体与视线的夹角（cos值），保留 cos > 0.5 的（约60°锥形）
// 3. punch_entity 100 → 一击必杀
// 4. 拾取范围内的非生物实体（掉落物、经验球等）
```

---

### 14. 箭矢电磁炮（Arrow Railgun）

效果：拾取附近的箭矢，将它们传送到眼前，然后以极高速度发射。

```
// 拾取 10 支箭
( type/entity_arrow 10 ) splat get_caster entity_pos/eye swap zone_entity/type num_0 index
duplicate duplicate entity_pos/foot get_caster entity_pos/eye get_caster get_entity_look add swap sub teleport
num_1000 duplicate_n num_1000 last_n_list
\[ str_VEL add_motion \] remove_comments
num_1 get_caster get_entity_look replace
swap for_each pop
```

```
// 栈追踪（核心部分）：
// 1. (entity_type, 10) → 搜索参数
// 2. zone_entity/type → 获取箭矢列表
// 3. num_0 index → 取第一组
// 4. 将所有箭矢传送到眼前
// 5. num_1000 duplicate_n × 1000 → 1000 个速度向量
// 6. 替换为视线方向 → 全部发射
```

---

### 15. 自动拾取（Auto Loot）

效果：自动破坏并拾取附近的箱子和木桶中的物品。

```
[-9,-8,-7,-6,-5,-4,-3,-2,-1,0,1,2,3,4,5,6,7,8,9] write/local
get_caster entity_pos/eye get_caster get_entity_look raycast sentinel/create/great

\[\[\[
    construct_vec sentinel/get_pos add
    duplicate type/to_item duplicate
    type/block_chest equals
    swap type/block_barrel equals or
    \[
        duplicate print
        break_block
        [2 type/entity_item] splat rotate_reverse zone_entity/type print
        \[
            duplicate duplicate entity_pos/foot vec_4.5_101_-14.5 swap sub
            teleport/great
        \] swap for_each
    \] empty_list if eval
\] read/local for_each mask_vvv
\] read/local for_each mask_vv
\] remove_comments read/local for_each mask_v
sentinel/destroy
```

```
// 核心：三重嵌套 for_each 遍历 3D 区域
// 外层：X 轴偏移 [-9..9]
// 中层：Y 轴偏移 [-9..9]
// 内层：Z 轴偏移 [-9..9]
// 对每个位置检查是否为箱子/木桶 → 破坏 → 收集掉落物并传送
```

---

### 16. 素数生成器（Prime Gen）

效果：使用筛法生成素数列表。

```
(2)
\[
    \3 comment_pos1-iterator
    \[
        comment_prime-judger
        num_1 fisherman/copy
        \[ mask_v-- modulo bool_coerce \] swap for_each
        duplicate unappend mask_v
        \[ append mask_v \] splat if eval
    \] eval
    \[] comment_pos6-quine-entry duplicate
    comment_WHILE
    duplicate num_1 index duplicate \200 less
    \[\[ num_1 add num_1 swap replace num_6 swap replace eval \] mask_vvv \] splat if eval
\] remove_comments
duplicate num_6 swap replace eval
```

```
// 核心逻辑：
// 1. 从 2 开始，逐个数字检查
// 2. fisherman/copy 复制已知素数列表
// 3. modulo bool_coerce 判断是否整除（非素数）
// 4. 所有素数都不能整除 → 添加到结果列表
// 5. quine 自修改实现循环
// 输出：200 以内的所有素数列表
```

---

### 17. 潜行检测方块标记（Block Ticker）

效果：对准星指向的位置产生方块更新效果。潜行时在方块上方操作。

```
#my_aim raycast
#is_sneaking ( const/vec/py add ) () if eval
( 1000 ) splat duplicate duplicate_n duplicate last_n_list
( pop tick ) swap for_each mask_vv
```

```
// 栈追踪：
// #my_aim raycast → [vector(target_pos)]
// #is_sneaking → [vector, bool]
// if → 如果潜行，vector 加上 Y+1（方块上方）
// ( 1000 ) splat → 生成 1000 个占位
// for_each → 对每个执行 tick → 批量方块更新
```

---

### 18. 意识剥离（Brain Sweep）

效果：潜行时选择目标方块，站立时对准星指向的实体执行意识剥离。

```
get_caster entity_pos/eye
get_caster get_entity_look
num_2 last_n_list write/local

get_caster get_entity_height num_1.75 less
( read/local splat raycast duplicate mind_stack/push )
( read/local splat raycast/entity
  mind_stack/pop 2dup brainsweep brainsweep )
if eval
```

```
// 栈追踪：
// 存储视线参数到 local
get_caster entity_pos/eye           // [vector(eye)]
get_caster get_entity_look          // [vector(eye), vector(look)]
num_2 last_n_list                   // [[eye, look]]
write/local                         // []  // 保存到 local[2]

// 检测潜行
get_caster get_entity_height num_1.75 less  // [bool]

// 潜行：选择方块位置
read/local splat                    // [vector(eye), vector(look)]
raycast                             // [vector(block_pos)]
duplicate                           // [vec, vec]
mind_stack/push                     // [vec]  // 保存到 mind stack

// 站立：执行意识剥离
read/local splat raycast/entity     // [entity(target)]
mind_stack/pop                      // [entity, vector(block)]
2dup                                // [entity, vector, entity, vector]
brainsweep                          // [entity, vector]  // 第一次剥离
brainsweep                          // []  // 第二次剥离
```

---

### 19. 精确射线检测（Accurate Raycast）

效果：计算射线命中的精确位置（考虑方块碰撞箱）。

```
// 输入：origin, direction（已在栈上）
2dup raycast rotate_reverse 2dup raycast/axis   // target, src, dir, face
( 0 2 ) #batch_fisherman num_5 fisherman sub mul  // src, dir, face, dist_axis
num_0.5 sub                                       // src, dir, face, dist_axis(adjusted)
rotate_reverse over mul div                        // src, dist_axis, -dir(axis=1)
mul sub                                            // return!
```

```
// 核心数学：
// raycast 返回方块碰撞面的交点
// raycast/axis 返回碰撞面的法线方向
// 通过计算轴向距离精确确定碰撞点位置
// 最终输出：精确的碰撞点坐标向量
```

---

### 20. 简易紫水晶收割机（Simple Amethyst Harvester）

效果：自动收割 3×3 区域的紫水晶芽簇，并用 mote 收集掉落物。

```
// 建立搜索范围
get_caster entity_pos/foot const/vec/ny add write/local
read/local
( [-1,0,1] 3 ) splat duplicate_n
( rotate_reverse ( swap ( construct_vec add ) swap for_each mask_vvv- splat ) swap for_each mask_vvv- splat ) swap for_each mask_vvv-

// 收割紫水晶
( duplicate type/to_item ( type/block_amethyst_cluster ) splat equals
  ( duplicate break_block read/local num_2 last_n_list particles null ) ( pop ) if eval
) swap for_each

// 收集掉落物
abs num_0 greater
( ( vec_13.5_63.5_-26.5 ) splat duplicate #sentinel_near mote/storage/bind/temp
  ( mote/make ) read/local num_3 zone_entity/item for_each pop
) () if eval
```

```
// 栈追踪（简化）：
// 1. 获取施法者脚底位置，向上偏移 → 起点
// 2. [-1,0,1] × 3 轴 → 27 个偏移向量（3×3×3 立方体）
// 3. 对每个位置检查是否为紫水晶芽簇 → 破坏
// 4. 检查是否有掉落物 → 用 mote 收集到指定位置
// 需要 hexal（mote）支持
```

---

## 图案使用频率参考

基于以上示例，最常见的核心图案：

| 图案 | 频率 | 用途 |
|---|---|---|
| `get_caster` | ★★★★★ | 获取施法者实体（几乎所有法术的第一步） |
| `entity_pos/eye` | ★★★★ | 获取眼睛位置（射线起点） |
| `entity_pos/foot` | ★★★ | 获取脚底位置（方块操作） |
| `get_entity_look` | ★★★★ | 获取视线方向（射线方向） |
| `raycast` | ★★★★ | 射线检测方块 |
| `raycast/entity` | ★★★ | 射线检测实体 |
| `blink` | ★★★ | 传送 |
| `teleport` | ★★★ | 传送实体到指定位置 |
| `for_each` | ★★★★ | 遍历列表（批量操作） |
| `if` | ★★★★ | 条件分支 |
| `eval` | ★★★★★ | 执行列表/lambda |
| `duplicate` | ★★★ | 复制栈顶 |
| `swap` | ★★★ | 交换栈顶两个元素 |
| `pop` | ★★★ | 丢弃栈顶 |
| `zone_entity/type` | ★★★ | 按类型获取范围内实体 |
| `write/local` / `read/local` | ★★★ | 本地变量存储 |
| `[` `]` | ★★★★★ | 构建列表/lambda |
| `(` `)` | ★★★★ | 定义 lambda |
