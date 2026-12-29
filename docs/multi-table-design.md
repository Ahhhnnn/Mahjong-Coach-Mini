# 多桌化、独战记分与视角化设计文档

> 状态：**待评审** · 版本：v2 · 日期：2026-11-19
> 关联代码：本仓库当前主干（四人共享牌桌 `fixed-four`）
> 目标读者：产品 + 前端 + 云端

---

## 0. 文档摘要（先读这一页）

本次讨论的三个原始问题：

> **Q1** 现在是固定四个人的牌局，想扩展给很多人用，积分模块是不是应该只看自己的？固定的四人能不能切到牌友视角？
> **Q2** 除了可以记录 4 个人的分数，还可以单独记录自己的分数。
> **Q3** 单人时只记自己的分数和趋势图，只看单人相关的徽章；两套兼容，在牌局页顶部切换「单人视角 / 牌友视角」。

六个结论：

| # | 结论 | 依据 |
|---|---|---|
| 1 | **扩展的单位是「桌」，不是「人」。** 一桌仍然是 4 人（四川麻将血战到底），要扩的是桌数 × 用户数。 | 玩法未变 |
| 2 | **积分模块不是「只看自己」，而是分层口径。** 判据：描述"我"的能力/性格 → 私有；描述"这张桌发生了什么" → 同桌共享。 | 见 §7 |
| 3 | **牌局页顶部的「单人视角 / 牌友视角」是两套数据域（ViewMode），不是两套权限。** 单人视角不需要入座即可用，牌友视角需要入座。 | §6.1 |
| 4 | **「看某位牌友的战绩」是牌友视角内的二级操作（viewAs），与顶部切换器正交。** 两者在代码里必须用不同名字，否则必然混乱。 | §6.2 |
| 5 | **徽章必须分成两组：单人组（不需知道别人成绩就能判定）与牌友组（需要名次/对手）。** 否则纯独战用户会被 5 枚名次类徽章永久锁死，徽章墙永远缺一块。 | §8.7 |
| 6 | **独战记分（只记自己）是「给很多人用」的第一块基石，而且它不依赖多桌化改造，可以独立单做。** 现状下**非四个固定人名之一的用户完全无法记录任何一局**——`normalizeMatchPlayers` 直接返回 `undefined`，记录被静默丢弃。 | §8 |

**但代码核实推翻了两个悲观判断，需要修正认知：**

- ✅ **训练模块本来就是零门槛的。** 只有 `records`/`record-edit`/`mystic`/`venue` 四个牌局域页面挂了 `TableIdentityGate`，训练/报告/错题/收藏/AI 教练都不依赖牌桌身份。所以"新人门槛"只在牌局侧。
- ✅ **`isSelf` 并没有真正落库到云端。** 云端 `publicRecord`（`cloudfunctions/matchTable/index.js:38`）只输出白名单字段，`isSelf` 与 `result` 都被丢弃；客户端每次读取时经 `normalizeMatchPlayers(players, selfName)` **按当前身份重算**。切视角所需的"按视角重算"机制已经存在，只是入口被耦合在"固定四人名单"上。

**三条本次调研最有价值的发现：**

1. **徽章存储键不区分视角**（`match-badge-service.ts:41`）——切视角会直接覆盖用户自己的徽章解锁状态。这是真实的数据污染源。
2. **徽章的名次/连胜逻辑会被独战局打穿**（`match-badge-service.ts:71-77`）——独战局的名次恒为 1，会占用"首战告捷"、并让连胜/连败计数中断。必须分区计算。
3. **徽章没有分组标签**（`match-badge-service.ts:25-40`）——14 枚徽章不区分"是否需要知道别人成绩"。纯独战用户永远拿不到 5 枚名次类徽章，徽章墙看上去像坏了。必须拆成单人组 / 牌友组。

---

## 1. 背景与问题

### 1.1 当前形态

一个四人固定牌桌（`tableId = 'fixed-four'`），四个固定身份（HENING / WUYU / TANGXIANG / DUHAN）：

- 每个微信账号认领一个身份 → `openid ↔ 身份` 一对一绑定，带 `bindingId` 与 `role`（admin/member）
- 共享一份牌局历史（`table_matches`），四人可增删改
- 个人复盘（发挥/失误原因）按 `playerName` 单独存（`match_reviews`），只返回本人
- 棋牌室抽签按桌共享，全桌每天一次机会
- 牌局页展示：累计积分、胜率、多人趋势曲线、牌友榜、14 枚生涯徽章、玄学档案

### 1.2 目标形态

产品做成**双模式**（已确认）：

- **训练模式（个人、零门槛）**：拆搭训练、错题、成长报告、AI 教练、收藏题库。新用户打开即用，不需要邀请、不需要入座、不需要任何人批准。**这是留存与推荐的主引擎。**
- **牌桌模式（社交、可选）**：牌局记录、抽签、牌友榜、战报分享。可自建一桌或扫码入座，**永不成为使用训练功能的前置条件**。

Q2 引入的**独战记分**，让牌局模式内部进一步分叉：

```
个人域（零门槛）                      社交域（可选）
├── 训练模式                          └── 四人牌桌
│   ├── 拆搭训练 / 错题 / 报告          ├── 建桌 / 扫码入座 / 角色
│   └── AI 教练                        ├── 四人局记录（共享）
└── 独战记分                          ├── 抽签 / 牌友榜 / 玄学对手
    └── 只记自己（私有）                └── 牌友视角（只读）
```

### 1.3 非目标（明确不做）

| 非目标 | 理由 |
|---|---|
| 一桌多人（8 人同桌） | 血战到底就是 4 人，改人数等于改玩法与计分 |
| 2～3 人的"部分四人局"共享记录 | 语义模糊（缺的人分未知还是 0），且共享会破坏牌友榜；v3 只做「完整四人局」与「独战」两种形态 |
| 开放个人复盘标签给同桌 | 隐私一旦收回极难 |
| 提前做分库分表 / 多云环境 / 缓存层 | `tableId` 参数化 + 分页足够支撑百万级 |
| 替换训练内容与算法 | 不碰 `src/core/shanten.ts`、`scoring.ts` 等 |

---

## 2. 现状事实盘点

### 2.1 写死"四人"的位置

| 文件位置 | 内容 | 扩多桌后的后果 |
|---|---|---|
| `src/core/match-types.ts:29` | `FIXED_MATCH_PLAYERS` 常量；`PlayerName` 是字面量联合类型 | 新成员无法在类型层表达 |
| `src/core/match-types.ts:33-46` | `normalizeMatchPlayers` 要求恰好这 4 个名字、不重复 | **非四人用户连一局都记不了** |
| `src/core/match-types.ts:72-78` | `fixedMatchRecords` 把名单不齐的记录**静默丢弃** | 换桌后老记录会被清空 |
| `src/core/match-types.ts:8` | `MatchVariant = 'xuezhan'` | 玩法扩展预留位，暂不动 |
| `src/core/table-identity-service.ts:8` | `tableId: 'fixed-four'` 字面量类型 | 类型层锁死单桌 |
| `src/core/table-identity-service.ts:32` | `identityScope()` 含 openid + bindingId | 换桌后缓存需加 tableId 维度 |
| `cloudfunctions/matchTable/index.js:6-7` | `TABLE_ID`、`NAMES` 常量 | 云端单表 |
| `cloudfunctions/matchTable/index.js:20-25` | `memberOf` 用 `NAMES.find` | 成员模型需重写 |
| `cloudfunctions/matchTable/index.js:100-102` | 校验 `players.length !== 4` + 名字白名单 | 同上 |
| `cloudfunctions/matchTable/index.js:57` | 认领时校验 `NAMES.includes(playerName)` | 席位制模型需换成成员制 |
| `cloudfunctions/matchTable/index.js:73` | 管理员是 `table.adminOpenid` 单值 | 多桌必须每桌独立管理员 |
| `cloudfunctions/matchTable/index.js:135` | `match_reviews` 键含 `playerName` | 应改为稳定 memberId |
| `cloudfunctions/loginUser/index.js:18-23` | **登录即绑定固定四人身份** | 多人化后登录必须与身份解耦 |
| `src/pages/identity/index.tsx:56` | 认领四选一 | 新人门槛所在 |
| `src/pages/record-edit/index.tsx:91` | `emptyPlayers()` 直接铺四个固定名 | 录入页无法只填自己 |
| `src/pages/record-edit/index.tsx:230-234` | 强制"四人合计为 0" | 独战局无此项校验 |
| `src/pages/record-edit/index.tsx:293` | 无身份即 `TableIdentityGate` | 独战用户被挡在门外 |
| `src/core/default-matches.ts:19` | 种子数据 `isSelf: p.player === SELF_PLAYER_NAME` | 需迁移为 memberId 映射 |

### 2.2 已经天然支持多人多桌的部分（不要重复造）

| 现状 | 位置 | 价值 |
|---|---|---|
| `table_matches` 文档 ID = `sha256(tableId + ':' + id)` | `matchTable/index.js:10` | **换 tableId 就是新桌，集合结构零改动** |
| `table_venue_configs/{tableId}` | `venue-actions.js:15` | 抽签名单天然按桌隔离 |
| `table_venue_draws/{tableId}_{YYYY-MM-DD}` | `venue-actions.js:58` | 抽签结果天然按桌 + 日期隔离 |
| 训练记录按 `_openid` 查询 | `getRecords/index.js:8` | **海量用户零改造**，且是独战记分的现成范式 |
| `computeMatchStats(records, { playerName })` | `match-stats-service.ts:289` | **已按人参数化 → 视角切换地基** |
| `computeMatchMystic(records, season, selfName)` | `match-mystic-service.ts:43` | 同上 |
| `updateMatchBadges(records, markSeen, selfName)` | `match-badge-service.ts:117` | 同上（但有 §10.1 的坑） |
| `match_reviews` 只返回本人 | `matchTable/index.js:82` | **隐私边界已在服务端强制** |
| `schemaVersion` 版本闸门 | `matchTable/index.js:49` | 灰度与回滚的现成机制 |
| `tests/helpers/table-harness.cjs` | 测试夹具 | 云函数 + 客户端一体化测试基建 |

---

## 3. 领域模型

```
User ──┬── Member ──┐
       │             │
       │        Table(牌桌)
       │             │
       │             ├── Match(牌局, scope=table)  ── 4 名 Member + scoreDelta
       │             │      └── Review(个人复盘) ── 1 名 Member
       │             ├── VenueConfig(棋牌室名单)
       │             └── VenueDraw(抽签结果)
       │
       ├── PersonalMatch(独战记录, scope=solo) ── 1 名 Member(自己) + scoreDelta
       │      └── Review(个人复盘) ── 仅自己
       │
       └── TrainRecord / Mistake / Favorite / CoachChat   ← 个人域，与牌桌无关
```

**术语约定**

| 术语 | 含义 | 说明 |
|---|---|---|
| `memberId` | 牌桌内成员稳定标识 | `u_` + 12 位 hex；**与显示名解耦** |
| `displayName` | 成员显示名快照 | 记录在牌局里，防改名后历史显示错乱 |
| `scope` | 记录形态 | `table`（四人局·共享） / `solo`（独战·私有） |
| `viewAs` | 当前视角的 memberId | 默认 = 自己；只影响**只读计算**，不影响身份与权限 |
| `role` | 牌桌内角色 | `owner` / `admin` / `member` |

---

## 4. 数据模型设计

### 4.1 `match_tables/{tableId}` —— 牌桌元信息

```jsonc
{
  "_id": "t_7K2M9Q",           // 短码：6 位 base32(去掉 0/O/1/I)，可手输
  "name": "老张的局",
  "seatLimit": 4,              // 血战到底固定 4；预留字段
  "ownerOpenid": "o_xxx",
  "memberCount": 3,
  "ready": true,
  "venueLastDraw": { "date": "2026-11-19", "targetDate": "2026-11-20",
                     "drawnBy": "u_xxx", "drawnAt": 1763500000000 },
  "version": 7,
  "createdAt": 1763000000000,
  "updatedAt": 1763500000000
}
```

### 4.2 `table_members/{tableId}:{memberId}` —— 成员（**新建集合**）

```jsonc
{
  "_id": "t_7K2M9Q:u_a1b2c3d4e5f6",
  "tableId": "t_7K2M9Q",
  "memberId": "u_a1b2c3d4e5f6",
  "openid": "o_xxx",
  "displayName": "老张",
  "avatarUrl": "cloud://...",
  "role": "owner",             // owner | admin | member
  "joinedAt": 1763000000000,
  "lastActiveAt": 1763500000000
}
```

**为什么要独立集合而不是塞进 `match_tables.members` map？**
当前 `members` 是 map（`matchTable/index.js:21` 依赖它），沿用会有两个问题：
1. **无法高效查询"我加入了哪些桌"**——map 字段不支持索引。独立集合用 `where({ openid })` 一次搞定，这是"我的牌桌"列表的基础。
2. **成员增删会与牌桌元信息产生写冲突**——两个文档在事务里分别写，天然无冲突。

代价：多一次查询。收益：可索引、可扩展、支持一人多桌。**建议采用独立集合。**

> `match_tables.members` map 在 v3 中保留为**只读兼容字段**（仅服务 `fixed-four`），新代码不再写它。

### 4.3 `table_matches/{hash(tableId:id)}` —— 四人局（结构不变，字段微调）

```jsonc
{
  "id": "m_1763500000_ab12cd",
  "tableId": "t_7K2M9Q",
  "scope": "table",                // 显式化，便于索引与统计分流
  "variant": "xuezhan",
  "settleUnit": "score",
  "playedAt": 1763500000000,
  "players": [
    { "memberId": "u_a1b2c3d4e5f6", "displayName": "老张", "scoreDelta": 40 },
    { "memberId": "u_b2c3d4e5f6a1", "displayName": "小王", "scoreDelta": -20 },
    { "memberId": "u_c3d4e5f6a1b2", "displayName": "阿强", "scoreDelta": 10 },
    { "memberId": "u_d4e5f6a1b2c3", "displayName": "老李", "scoreDelta": -30 }
  ],
  "location": "翠园茶楼",
  "note": "公开备注，四人可见",
  "createdAt": 1763500000000, "createdBy": "u_a1b2c3d4e5f6",
  "updatedAt": 1763500000000, "updatedBy": "u_a1b2c3d4e5f6",
  "revision": 3,
  "lastMutationId": "m_...", "lastBindingId": "b_..."
}
```

**关键变化：**

| 变化 | 原因 |
|---|---|
| `players[].name` → `players[].memberId` + `displayName` | 名字可变，memberId 不可变；避免改名污染历史 |
| 新增 `scope: 'table'` | 与独战记录分流，统计与同步按 scope 分流 |
| 不写入 `isSelf` | 派生字段，云端本就不返回，保持一致 |
| 不写入 `result` | 胜负是"相对谁"的概念，本质是派生的 |

### 4.4 `personal_matches/{matchId}` —— 独战记录（**新建集合**）

```jsonc
{
  "_id": "m_1763500000_xy9z",
  "_openid": "o_xxx",               // 归属者；服务端唯一可信来源，客户端永远不能指定
  "scope": "solo",
  "variant": "xuezhan",
  "settleUnit": "score",
  "playedAt": 1763500000000,
  "players": [
    { "memberId": "u_self", "displayName": "我", "scoreDelta": 35 }
  ],
  "location": "线上房",            // 可空
  "note": "今天手气不错",           // 私有
  "performance": "good",            // 私有复盘（与四人局同语义）
  "reasons": [],                    // 私有
  "createdAt": 1763500000000,
  "updatedAt": 1763500000000,
  "revision": 1
}
```

**设计要点：**

| 要点 | 说明 |
|---|---|
| `_openid` 而非 `tableId` | 私有性由集合查询条件保证（`where({ _openid: OPENID })`），**不依赖客户端传参**，与训练记录 `records` 集合同构（`getRecords/index.js:8`） |
| 不带 `tableId` | 独战记录不属于任何牌桌；它不参与牌友榜、抽签、玄学对手分析 |
| `players` 保留数组形态 | 复用同一套 `MatchRecord` 类型与统计函数；`players.length === 1` |
| `performance`/`reasons` 直接内嵌 | 独战记录只有一个人，无需拆到 `match_reviews` 集合 |
| `revision` + `mutationId` | 沿用四人局的乐观锁与幂等语义，保证离线重试安全 |

### 4.5 `match_reviews/{hash(tableId:matchId:memberId)}` —— 四人局个人复盘

```jsonc
{
  "tableId": "t_7K2M9Q", "matchId": "m_...",
  "memberId": "u_a1b2c3d4e5f6",   // ← 由 playerName 改为 memberId
  "performance": "mistake",
  "reasons": ["discard", "defense"],
  "updatedAt": 1763500000000
}
```

**不变的铁律：`list` 只返回当前成员自己的 review**（现 `matchTable/index.js:82`）。这条是"牌友视角"的安全边界——**不授权就不会被拿到**，客户端切视角时根本拿不到别人的复盘数据。

### 4.6 集合索引清单

| 集合 | 索引 | 用途 |
|---|---|---|
| `table_members` | `openid` 升序 | "我加入的牌桌" |
| `table_members` | `tableId` 升序 | "某桌的成员" |
| `match_tables` | `ownerOpenid` 升序 | "我创建的牌桌" |
| `table_matches` | `tableId` 升序 + `playedAt` 降序 | 牌局列表分页 |
| `table_matches` | `tableId` 升序 + `updatedAt` 降序 | 增量同步 |
| `match_reviews` | `tableId` 升序 + `memberId` 升序 | 本人复盘（按 memberId 精确查询） |
| **`personal_matches`** | **`_openid` 升序 + `playedAt` 降序** | **独战记录列表分页** |
| `table_venue_draws` | `tableId` 升序 + `date` 降序 | 已存在，无需改 |

---

## 5. 权限模型

### 5.1 角色

| 角色 | 获取方式 | 能力 |
|---|---|---|
| `owner` | 建桌者 | 全部 admin 能力 + 解散/转让/改席位上限 |
| `admin` | owner 指定 | 管棋牌室名单、删任意牌局、移除成员 |
| `member` | 入座默认 | 录分、改分、抽签、写自己的复盘 |
| `guest`（可选，v3.1） | 分享链接访问者 | 只读牌局，不入座 |

**独战记录没有角色概念**：归属由 `_openid` 决定，不需要牌桌身份，也不需要入座。

### 5.2 操作矩阵

| 操作 | owner | admin | member | guest | 非成员 | 未登录 |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| 创建牌桌 | ✅ | ✅ | ✅ | — | ✅ | ❌ |
| 加入牌桌 | ✅ | ✅ | ✅ | — | ✅ | ❌ |
| 离开牌桌 | ✅ | ✅ | ✅ | — | — | — |
| 解散 / 转让 | ✅ | — | — | — | — | — |
| 指定管理员 | ✅ | — | — | — | — | — |
| 移除成员 | ✅ | ✅ | — | — | — | — |
| 查看牌局列表 | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| 录入四人局 | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| 修改四人局 | ✅ | ✅ | ✅(本人录入的) | ❌ | ❌ | ❌ |
| 删除四人局 | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| 写自己的复盘 | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| 读别人的复盘 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 抽签 / 管棋牌室名单 | ✅ | ✅ | ✅(抽签) | ❌ | ❌ | ❌ |
| 看同桌战绩（只读） | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **录入独战局** | — | — | — | — | — | **✅** |
| **编辑/删除自己的独战局** | — | — | — | — | — | **✅** |

### 5.3 与现状的差异

现状是"四人全权限 + 一个 admin"（`matchTable/index.js:24`）。多人化后：
- **admin 变成每桌独立**，`table.adminOpenid` 单值字段废弃
- **删牌局收归 admin**（现状四人皆可删，见 `match-service.ts:108`）——多桌后"随便删别人记的牌局"是事故温床
- **改牌局**默认限"自己录入的"，避免 A 改 B 的分引发扯皮；admin 可改任意

---

## 6. 视角模型 —— 两个正交的概念

本设计里有**两个都叫"视角"但完全不同的东西**，必须在代码里用不同的名字，否则实现必然混乱：

| | **概念一：ViewMode（数据域）** | **概念二：viewAs（观察对象）** |
|---|---|---|
| 中文 | 单人视角 / 牌友视角 | 「看 XX 的战绩」 |
| 回答的问题 | **我在看哪一套数据？** | **我在看谁的数据？** |
| 取值 | `'solo'` \| `'table'` | `memberId`（同桌某人），缺省 = 自己 |
| UI 位置 | **牌局页顶部切换器** | 牌友视角内点「牌友榜」某人进入 |
| 需要牌桌身份 | solo：❌ / table：✅ | ✅ |
| 切换后改变什么 | 统计口径、趋势曲线数量、**徽章组**、列表内容 | 只是把"我"换成 TA |
| 影响权限吗 | ❌ | ❌ |

### 6.1 概念一：ViewMode（数据域）—— 牌局页顶部切换器

牌局页顶部固定一条切换器：

```
┌──────────────────────────────────────────┐
│  [ 单人视角 ]      [ 牌友视角 ]           │
└──────────────────────────────────────────┘
```

| ViewMode | 数据源 | 需要入座 | 展示内容 |
|---|---|:--:|---|
| **`solo` 单人视角** | 独战记录 + 我在四人局中的分 | ❌ | 我的累计积分 / 胜率 / 场次；**只有"我"一条曲线**的趋势图；**单人组徽章**；我的牌局足迹（每条标注「独战 / 四人局」） |
| **`table` 牌友视角** | 四人局全体 | ✅ | 同桌累计积分（标注"仅四人局"）；**牌友榜**；**全员曲线**趋势图；**牌友组徽章**；四人局足迹 |

**关键约束：**

1. `solo` 视角**不需要任何牌桌身份**——这是零门槛的前提。未入座的用户只看到 `solo` 一个选项，`table` 置灰并提示"加入牌桌后可查看同桌战绩"。
2. 两个视角的**积分口径不同是设计意图，不是 bug**：
   - `solo` 累计积分 = 独战 + 我在四人局中的分（**我的总账**）
   - `table` 累计积分 = 我在四人局中的分（**同桌口径**，UI 必须标注）
3. 切换器只改变**展示**：不切换数据缓存、不触发额外同步、不改变任何权限。
4. 切换器状态是**本地 UI 状态**（记住上次选择），但**默认落在 `solo`**——新用户和未入座用户的第一眼永远是自己的战绩。
5. `solo` 视角的趋势图只有一条曲线，图例切换交互自动隐藏（`MatchTrendChart` 本身已支持单序列，隐藏的是页面上的图例 UI）。

### 6.2 概念二：viewAs（观察对象）—— 牌友视角内的二级操作

在 `table` 视角里点击「牌友榜」中的某人 → 进入 `/pages/player-view?tableId=xxx&memberId=yyy`，看 TA 在这张桌的表现。

它与 ViewMode **正交**：viewAs 只能在 `table` 视角内使用（它需要同桌成员名单），且不改变数据源，只把"我"换成 TA。

| 概念 | 含义 | 存储位置 | 影响权限吗 |
|---|---|---|---|
| `identity` | 我是谁（openid + bindingId） | 本地 + 云端 | ✅ 决定能不能读写 |
| `role` | 我在这桌能干什么 | 云端 | ✅ |
| `ViewMode` | 我在看哪一套数据 | **仅内存 / 本地 UI 状态** | ❌ |
| `viewAs` | 我在看谁的数据 | **仅内存 / 本地 UI 状态** | ❌ **绝不影响** |

### 6.3 铁律

1. `ViewMode` 与 `viewAs` **都不进入任何云端请求参数**。云端永远按真实 `bindingId` 鉴权。
2. `viewAs` 只能是**当前同桌成员**（同 tableId）中的某一个。
3. `viewAs` 状态下**禁止一切写操作**（录分、改分、删牌局、抽签、写复盘）——UI 层禁用 + service 层断言双重保障。
4. `viewAs` 是**可随时退出**的临时状态，退出后完全恢复本人视角。
5. `ViewMode` 只影响**读**；`table` 视角下的写操作仍按真实 `role` 校验——切到牌友视角不会放大任何权限。
6. `solo` 视角下的任何操作都只能作用在**自己的独战记录**上；它与牌桌身份无关，因此 service 层不得对 `solo` 视图调用需要 `requireIdentity()` 的路径。

### 6.4 代码形态

```ts
// src/core/match-view.ts（新增）
export type ViewMode = 'solo' | 'table'

export interface ViewContext {
  /** 数据域：solo = 我的总账（独战 + 四人局中我的分）；table = 四人局全体 */
  mode: ViewMode
  /** 四人局 id；solo 视角下可缺省 */
  tableId?: string
  /** 观察对象；缺省 = 当前身份本人 */
  viewAsMemberId?: string
  viewAsDisplayName?: string
}

/** 把记录解析为"带视角的记录"：isSelf / result 全部在此派生 */
export function applyView(record: MatchRecord, view: ViewContext): MatchRecordView

/** 按数据域选取记录：solo = 独战 + 我在四人局中的分；table = 四人局全体 */
export function selectRecordsByMode(records: MatchRecord[], mode: ViewMode): MatchRecord[]

/** 徽章分组：单人组只看自己的分数序列；牌友组需要名次与对手 */
export function badgesForMode(mode: ViewMode): MatchBadge[]
```

所有统计函数统一改为接受 `ViewContext`：

```ts
computeMatchStats(records, { view })          // 现状：{ playerName }
computeMatchMystic(records, season, { view })  // 现状：selfName
updateMatchBadges(records, markSeen, { view })
```

**改动量极小**——现状三个函数已经接收 `selfName`，把 `selfName` 换成 `view.viewAsMemberId` 即可，函数体几乎不用动。

### 6.5 服务端在视角上的职责

**服务端不为任何视角切换提供新接口。**

- **ViewMode**：两套数据本来就分别躺在 `personal_matches` 与 `table_matches` 里，客户端各自拉取、各自计算。
- **viewAs**：共享牌局列表里已经包含四人的 `scoreDelta`，"TA 的战绩"完全可以在客户端由同一份数据算出来。

> ✅ **这意味着视角切换的云端成本为零、权限风险为零。** 唯一要做的是：确保客户端统计函数按 ViewMode / viewAs 计算，以及徽章存储不串味（§10.1 第 1 条）。

---

## 7. 信息可见性模型 —— 积分模块到底给谁看

这是本次讨论的核心问题。答案：**不是"只看自己"，是三层口径。**

### 7.1 判据

> **描述"我"的能力、性格、成长 → 私有。**
> **描述"这张桌发生了什么" → 同桌共享。**

### 7.2 可见性矩阵

| 数据对象 | 本人·**单人视角** | 本人·**牌友视角** | **看某位牌友**（只读） | 非成员 |
|---|:--:|:--:|:--:|:--:|
| 四人局：时间/地点/公开备注 | ✅ | ✅ | ✅ | ❌ |
| 四人局：四人积分明细 | ✅(仅我的) | ✅ | ✅ | ❌ |
| 四人局：名次（相对谁） | ✅(仅我的) | ✅ | ✅ | ❌ |
| **独战记录**（地点/备注/复盘/分数） | ✅ | ❌ | ❌ | ❌ |
| **累计积分 / 胜率 / 场次** | ✅(含独战) | ✅(仅四人局) | ✅(仅四人局) | ❌ |
| **趋势曲线** | 只有"我"一条 | 全员 | TA 一条 | ❌ |
| **牌友榜** | ❌ | ✅ | ✅ | ❌ |
| **生涯徽章** | **单人组** | **牌友组** | 牌友组(TA) | ❌ |
| **个人复盘标签**（发挥/失误原因） | ✅ | ✅(仅本人) | ❌ | ❌ |
| **个人玄学画像**（冤家/福地/雷区） | ✅ | ✅(仅本人) | ❌ | ❌ |
| **训练记录 / 错题 / 能力雷达** | ✅ | ✅ | ❌ | ❌ |
| **AI 教练对话** | ✅ | ✅ | ❌ | ❌ |
| 棋牌室名单 / 抽签结果 | — | ✅ | ✅ | ❌ |

### 7.3 为什么必须保留共享层

若全部退回私有，产品就退化成一个单机记分器：
- 用户把牌桌码发到群里，**战报卡片、牌友榜、抽签结果**才是传播物
- "同桌的积分曲线"是复盘与炫耀的共同载体
- 抽签模块（已上线、已验证）本身就是一个共享层功能

### 7.4 为什么必须保留私有层

- **成长感**需要"我的徽章 / 我的玄学 / 我的雷达"这类只属于我的东西
- **复盘标签是隐私核心**：`performance` / `reasons` 记录的是"我当时哪里想错了"，暴露给同桌会造成社交尴尬
- **玄学画像是主观人格化描述**（"头号冤家""福地""雷区"），对别人看没有意义
- **独战记录天然是私人的**：它没有同桌上下文，分享出去对同桌没有价值，对我是隐私

### 7.5 边界落到代码

| 边界 | 落地位置 |
|---|---|
| 复盘只返回本人 | 云端 `match_reviews` 查询加 `memberId` 条件（`matchTable/index.js:82`）——**服务端强制，不可绕过** |
| 独战记录只属于本人 | 云端 `personal_matches` 查询条件恒为 `where({ _openid: OPENID })`，`_openid` 由服务端从上下文写入，**客户端无法指定** |
| 玄学只在本人视角计算 | `computeMatchMystic` 的入口仅在 `viewAs === 本人` 时渲染；玄学是个人画像，只出现在单人视角 |
| 徽章只读展示 | 徽章是纯函数 `evaluate(records, selfName)` 的产物，不涉及额外数据源，天然只读 |
| 徽章按组隔离 | `MatchBadge.group: 'solo' \| 'table'`；`badgesForMode(mode)` 按当前视角过滤，两组各自计算与存储，互不覆盖 |
| 训练数据隔离 | `records` 集合按 `_openid` 查询，与牌桌域完全隔离 |

---

## 8. 独战记分（只记自己的分数）—— Q2 的设计

### 8.1 为什么这个需求比它看起来更重要

现状下，**只要你不是 HENING / WUYU / TANGXIANG / DUHAN 之一，你连一局都记不下来**：

```
upsertMatch → normalizeMatchPlayers(players, selfName)
             → selfName 不在 FIXED_MATCH_PLAYERS 里 → 返回 undefined
             → throw '四人积分必须完整且合计为零'
```

也就是说，今天的牌局模块**只对那四个微信账号存在**。"推荐给很多人"的第一步不是加更多功能，而是**让任何人都能记下自己的一局**。

独战模式带来三个直接的产品收益：

1. **零门槛**：不需要建桌、不需要认领身份、不需要邀请任何人 → 陌生人打开小程序就能用牌局模块。
2. **适配流动牌桌**：今天跟这三个人、明天跟那三个人的人，终于能记自己的分（这是"扩展给很多人"最真实的使用形态）。
3. **不需要任何多桌改造**：独战模式完全独立于 `tableId` 参数化，**可以在当前主干上单做并上线**。

### 8.2 两种记录形态

| | **四人局**（scope=`table`） | **独战**（scope=`solo`） |
|---|---|---|
| 参与人数 | 4 | 1（只有我） |
| 需要牌桌身份 | ✅ | ❌ |
| 可见性 | 同桌共享 | **仅本人** |
| 存放集合 | `table_matches` | `personal_matches` |
| 积分合计校验 | 必须为 0 | 不适用 |
| 名次 | 有 | 无 |
| 计入「我的战绩」 | ✅ | ✅ |
| 计入牌友榜 | ✅ | ❌ |
| 计入玄学·冤家 | ✅ | ❌ |
| 计入玄学·福地/雷区 | ✅ | ✅ |
| 计入单人组徽章（场次/分数/胜率/稳定性） | ✅ | ✅ |
| 计入牌友组徽章（名次类） | ✅ | ❌ |

### 8.3 关键决策：独战记录是私有的，不进同桌共享数据

这是本节最重要的一个决策，理由三条：

1. **共享会破坏同桌语义。** 若把独战记录共享给同桌，四人局会变成"只有一个人"的记录：牌友榜出现一个只有 1 人的"局"，趋势曲线出现莫名其妙的断点，"合计为 0"的约束被打破。
2. **重复计分。** 你和同桌一起打的那局，同桌已经各自记了完整四人局（含你的 +35）。如果你再私记一次独战 +35，你的累计积分会被算成 +70。**双记是必然发生的**，因为独战记录的动机正是"我懒得记别人"。
3. **隐私。** 独战记录的地点、备注、复盘标签都是个人内容，没有分享给同桌的理由。

> 因此：**「我的战绩」= 四人局（我在其中的分）+ 独战局；「同桌榜」= 仅四人局。** 这个分层必须在 UI 上标清楚（见 §8.6）。

### 8.4 重复计分防护（软提醒）

保存独战记录时，检查**同一天**是否已有包含我的四人局记录：

- 有 → 弹窗："今天已有一场四人局记录，确认这是另一场吗？"
- 不阻断保存（用户可能确实打了两场），只是提醒

反向同理：保存四人局时，若当天已有独战记录，也给同样的提醒。

### 8.5 录入页交互

`record-edit` 页增加形态切换：

```
┌────────────────────────────────────────┐
│ 本局形态                                │
│  [ 四人局 ]   [ 独战 ]                  │  ← Taroify Segmented / 自定义 Tab
├────────────────────────────────────────┤
│ 四人局模式（现状不变）                  │
│   老张   [ +40 ]                        │
│   小王   [ -20 ]                        │
│   阿强   [ +10 ]                        │
│   老李   [ 待计算 ]  ← 自动补齐         │
│   ✓ 四人合计必须为 0                    │
├────────────────────────────────────────┤
│ 独战模式                                │
│   我     [ +35 ]                        │
│   地点 [ 线上房 ]   备注 [ …… ]        │
│   ✓ 只记你自己，同桌看不到              │
│   复盘标签（可选）                      │
└────────────────────────────────────────┘
```

- **独战模式不需要身份**：`if (!identity) return <TableIdentityGate />`（`record-edit/index.tsx:293`）改为——无身份时进入独战模式；有身份时两种模式都可选。
- 独战模式下**隐藏**四人局专属 UI（其他三人输入行、"合计为 0"提示、自动补齐逻辑 `withAutoLastDelta`）。
- 独战模式的复盘标签**保留**（个人独战同样值得复盘），且因为没有同桌，"表现好/有失误"依然有意义。

### 8.6 牌局页（records tab）：顶部视角切换器

牌局页顶部固定一条切换器（§6.1），两套视角、两套数据源、两套徽章组：

```
┌────────────────────────────────────────────┐
│  [ 单人视角 ]         [ 牌友视角 ]          │  ← 顶部切换器
├────────────────────────────────────────────┤
│  2026 全年 · 切换年份                       │
│  [ 全年 ][ Q1 ][ Q2 ][ Q3 ][ Q4 ]           │
├────────────────────────────────────────────┤
│  单人视角：                                  │
│    我的累计积分 +380   32场  胜率 54%        │
│    趋势曲线（只有"我"一条）                  │
│    荣誉墙：单人组 10 枚                      │
│    牌局足迹：每条标注「独战 / 四人局」       │
│                                             │
│  牌友视角：                                  │
│    同桌累计积分 +380（仅四人局）             │
│    牌友榜：老张 +380 / 小王 -120 / …         │
│    趋势曲线：全员曲线                        │
│    荣誉墙：牌友组 5 枚                       │
│    牌局足迹：四人局列表                      │
└────────────────────────────────────────────┘
```

**身份状态与切换器的联动：**

| 身份状态 | 切换器表现 |
|---|---|
| 无身份 | 只渲染 `单人视角`（选中态）；`牌友视角` 置灰，点击提示"加入牌桌后可查看同桌战绩" |
| 有身份 | 两个选项都可用；默认 `单人视角`；进页后展示上次选择 |

**页面内的落位：**

| 位置 | 内容 |
|---|---|
| **最顶部（在现有身份行之上）** | **视角切换器**（`[ 单人视角 ][ 牌友视角 ]`）——用户要求的第一屏可见位置 |
| 身份行 | 单人视角显示「我的牌局」；牌友视角显示「{牌桌名} · 同桌战绩」。无身份时单人视角显示「我的牌局」 |
| 赛季选择（年份 / 季度） | **两个视角共用**，它是时间过滤器，与数据域无关 |
| 同步状态提示 / 冲突提示 | 两个视角共用 |
| 主卡 | 单人视角「我的累计积分（含独战）」；牌友视角「同桌累计积分（仅四人局）」 |
| 趋势卡 | 单人视角 = 我的单线曲线；牌友视角 = 全员曲线 + 牌友榜 |

**统计口径必须分清（最容易出错的地方）：**

| 指标 | 单人视角（solo） | 牌友视角（table） |
|---|---|---|
| 累计积分 / 胜率 / 场次 / 胜场 / 负场 | **四人局 + 独战**（合并） | **仅四人局** |
| 趋势曲线 ·「我」 | **四人局 + 独战**（合并） | 仅四人局 |
| 趋势曲线 · 其他牌友 | — | 仅四人局 |
| 牌友榜 | ❌ 不展示 | ✅ 仅四人局 |
| 玄学 · 头号冤家 / 压制率 | ✅ 仅四人局参与（独战无对手） | ❌ 不展示 |
| 玄学 · 福地 / 雷区（按地点） | ✅ 四人局 + 独战 | ❌ 不展示 |
| 徽章 | 单人组 10 枚 | 牌友组 5 枚 |
| 牌局足迹 | 独战 + 四人局（标注来源） | 仅四人局 |

> **设计取舍：玄学属于"我的画像"，只在单人视角出现。** 牌友视角是同桌的公共面板（牌友榜 / 全员曲线 / 牌友徽章），不掺杂个人画像，避免两种语义混在一屏。若产品希望牌友视角也保留玄学卡片，见 §15 Q15。

### 8.7 徽章必须分成两组（单人组 / 牌友组）

现状 14 枚徽章没有分组标签（`match-badge-service.ts:25-40`）。纯独战用户会遇到一个死结：名次类徽章（首战告捷 / 连中三元 / 五连绝世 / 千年老二 / 三连垫底）需要"名次"和"对手"，而独战局没有对手 → **这 5 枚永远锁死**，徽章墙看起来永远缺一块。

按"判定是否需要知道别人成绩"分组：

| 组 | 徽章 | 判定依据 | 数据源 | 出现视角 |
|---|---|---|---|---|
| **单人组**<br>10 枚 | 十场老将 / 廿五常客 / 半百俱乐部 | 累计场次 | 我的全部记录 | 单人视角 |
| | 单场破百 / 一飞冲天 / 送财童子 | 单场最高 / 最低分 | 我的全部记录 | 单人视角 |
| | 常胜将军 | 正分率 ≥ 60%（≥ 10 场） | 我的全部记录 | 单人视角 |
| | 稳如泰山 / 过山车 | 得分标准差 | 我的全部记录 | 单人视角 |
| **牌友组**<br>5 枚 | 首战告捷 | 第一场**四人局**名次第一 | 仅四人局 | 牌友视角 |
| | 连中三元 / 五连绝世 | 连续 N 场**名次第一** | 仅四人局 | 牌友视角 |
| | 千年老二 | 累计 5 次第二名 | 仅四人局 | 牌友视角 |
| | 三连垫底 | 连续 3 场垫底 | 仅四人局 | 牌友视角 |

**分组带来的三条规则：**

1. **每个徽章只有一个口径，不因视角而变。** 单人组永远按"我的全部记录"计算，牌友组永远按"四人局"计算 → 不会出现"同一枚徽章在两个视角两个数值"的困惑。
2. **两个视角互斥展示徽章组。** 单人视角只列单人组，牌友视角只列牌友组；切顶部切换器即可看到另一组。
3. **解锁状态全局唯一、两组分开计数。** 徽章存储键按组区分（§8.8），互不覆盖。

#### 牌友组评估的分区改造（必须做，否则会算错）

现状 `match-badge-service.ts:69-98` 的评估循环对每条记录计算名次。独战局介入后有三个具体的错：

| 问题 | 现状行为 | 独战局下的问题 | 修法 |
|---|---|---|---|
| **名次恒为 1** | `rank = 1 + players.filter(Δ > 我的Δ).length`（:71） | 独战局 rank 恒为 1 | 牌友组指标只在四人局上计算 |
| **占用"首战"** | `if (i === 0) firstRank = ...`（:74） | 若第一条是独战局，它占掉"第一场"，之后四人局的第一名永远拿不到「首战告捷」 | 「首战」定义为**第一场四人局** |
| **连胜被中断** | `winStreak = first ? winStreak + 1 : 0`（:76） | 独战局 `first` 为 false → **把连胜清零** | 独战局**跳过**牌友组判定，不中断、不清零 |

改造后的循环形态：

```ts
for (const record of merged) {
  // 计数/分数/比率类：两种记录都参与
  games++; best = max(best, myDelta); worst = max(worst, -myDelta)
  positiveCount += myDelta > 0 ? 1 : 0
  // 均值/平方差：参与稳定性计算（合并口径）

  if (!isTableRecord(record)) continue        // ← 独战局到此为止，不参与名次/连胜

  // 名次类：仅四人局
  const rank = 1 + record.players.filter(p => Δ(p) > myDelta).length
  const first = rank === 1 && record.players.some(p => Δ(p) < myDelta)
  const bottom = record.players.every(p => Δ(p) >= myDelta) && record.players.some(p => Δ(p) > myDelta)
  if (isFirstTableGame) firstRank = first ? 1 : 0
  if (rank === 2) seconds++
  winStreak = first ? winStreak + 1 : 0     // 独战局不进入这段，连胜不中断
  loseStreak = bottom ? loseStreak + 1 : 0
}
```

**注意**：`firstUnlockedAt`（解锁时间回放）也需要同样分区——名次类徽章在四人局时间线上回放，计数类在合并时间线上回放。

### 8.8 客户端服务层拆分

| 服务 | 职责 |
|---|---|
| `src/core/match-service.ts`（现状） | 四人局：共享读写、同步队列、冲突处理 |
| `src/core/personal-match-service.ts`（新） | 独战局：个人读写、同步队列、冲突处理 |
| `src/core/match-service.ts` → 新增 `listMyMatches()` | 合并两路：`personalMatches + (identity ? tableMatches : [])`，按 `playedAt` 排序，供「我的战绩」使用 |

**缓存 scope 分离：**

| 数据 | 缓存键 |
|---|---|
| 四人局 | `match_table_v3:${openid}:${tableId}:${bindingId}` |
| 独战局 | `personal_match_v1:${openid}` ← **不依赖身份** |
| 徽章 · 单人组 | `${scope}:badges:solo:${memberId}` |
| 徽章 · 牌友组 | `${scope}:badges:table:${memberId}` |

> 独战局缓存不依赖 `identityScope()`，因为 `identityScope()` 要求有牌桌身份——独战用户没有。这条是"零门槛"的技术前提。

### 8.9 云端接口

**新建云函数 `personalMatch`**（与 `getRecords`/`saveRecord` 同构的个人数据范式），或复用 `matchTable` 增加独立 action 命名空间。**推荐独立云函数**——物理隔离，泄露风险更低。

| action | 入参 | 返回 | 鉴权 |
|---|---|---|---|
| `list` | `{ before?: number, limit? }` | `{ ok, matches, deletedIds, nextCursor }` | `_openid` 恒取自云端上下文 |
| `save` | `{ id?, playedAt, scoreDelta, location?, note?, performance?, reasons?, revision?, mutationId }` | `{ ok, revision }` | 同上 + 校验 `scoreDelta` 为有限数 |
| `remove` | `{ id, revision?, mutationId }` | `{ ok, revision, deleted }` | 同上 |

**安全约束：**
- `_openid` **永远由服务端从 `cloud.getWXContext()` 写入**，客户端传入的任何 owner 字段一律忽略。
- 客户端**不能**指定 `players` 数组，服务端固定构造 `[{ memberId: 'u_self', displayName: '我', scoreDelta }]`。
- `scoreDelta` 必须是有限数；不做"合计为 0"校验。
- 保留 `revision` + `mutationId` 乐观锁与幂等语义（与四人局一致），保证离线重试安全。

### 8.10 与多桌化的关系

**独战模式不依赖多桌化，可独立单做。** 但两者有共享的改造点：

| 共享改造点 | 说明 |
|---|---|
| `MatchRecord` 类型 | 去掉 `isSelf`/`result` 落库，改为派生（§10.1 Phase 0） |
| `applyView` 视角抽象 | 独战记录的"自己"就是 `viewAs` 默认值 |
| 统计函数按 scope 分流 | §8.6 的口径表是 Phase 0 与独战模式的公共约定 |
| 徽章分区计算 | §8.7 |

> **建议顺序：先做 Phase 0（去视角化）+ Phase 1（独战），因为这两者合起来就是"产品对外部用户成立"；多桌化（Phase 2）是给"愿意组牌桌的用户"的增强。**

---

## 9. 「看某位牌友」功能设计（viewAs —— 牌友视角内的二级操作）

> ⚠️ **不要和顶部的「单人视角 / 牌友视角」切换器混淆。** 顶部切换器切的是**数据域**（§6.1），本节切的是**观察对象**（§6.2）。本节功能只在牌友视角（`mode = 'table'`）内可用。

### 9.1 定位

> **只读观察视图，不是身份切换。**
> 不是"变成 TA"，而是"看看 TA 在这张桌的表现"。

### 9.2 交互设计

**入口**：牌局页 → 「牌友榜」→ 点击某人 → 进入 `/pages/player-view?tableId=xxx&memberId=yyy`

**为什么不做成整页切换？**
- 整页切换会让用户搞不清"我现在是谁"，容易误操作（最坏情况：以为自己是 TA，录了一局分）
- 局部分析页心智负担小，随时可退
- 与现有"点击牌友榜某人"是自然延伸，不改变牌局页布局

**页面结构**：

```
┌─────────────────────────────────────┐
│ ←  XX 的视角 · 只读          [回到我] │  ← 顶部横幅常驻，明确标注
├─────────────────────────────────────┤
│  累计积分  +380   胜率 54%   32 场   │  ← 与本人页同构
├─────────────────────────────────────┤
│  趋势曲线（TA 的累计积分）            │
├─────────────────────────────────────┤
│  本桌排名                            │
├─────────────────────────────────────┤
│  生涯荣誉（TA 的徽章，只读）          │
├─────────────────────────────────────┤
│  ⚠️ 不含 TA 的复盘标签与玄学画像      │  ← 显式说明，避免"为什么少了"的困惑
└─────────────────────────────────────┘
```

**视角内的禁用项**：录分按钮、抽签按钮、复盘标签、玄学入口——全部隐藏或禁用，页脚说明"这是 XX 的视角，编辑请回到自己的视角"。

### 9.3 服务端视角：零改动

再次强调：**共享牌局列表已含四人的 `scoreDelta`，"TA 的战绩"在客户端算即可。** 云端不需要新接口，也就不存在"越权读别人数据"的风险面。

唯一需要云端配合的：**徽章的只读展示**——徽章是纯函数算出来的，同样无需云端支持。

### 9.4 风险与缓解

| 风险 | 缓解 |
|---|---|
| 社交尴尬（看别人差战绩） | 默认视角=自己；切到他人时顶部常驻横幅；无"点评 TA"入口；随时一键返回 |
| 误操作（以为是 TA 在录分） | 视角态禁用全部写操作；录分页不提供视角参数（服务端也不接受） |
| 徽章进度被污染 | 见 §10.1 第 1 条，Phase 0 必须先修 |
| 数据串味（视角态写入缓存） | Phase 0 断言：视角态禁止调用任何写路径 |

---

## 10. 实施分解

### 10.1 Phase 0：去视角化（**不改用户可见行为**）

| # | 改动 | 文件 | 说明 |
|---|---|---|---|
| 0.1 | **徽章存储键区分视角与分组** | `src/core/match-badge-service.ts:41` | 现在 `badgeKey()` 在有身份时返回 `${identityScope()}:badges`，**与 selfName 无关**。切视角评估 TA 的徽章会覆盖用户自己的徽章解锁状态。改为 `${scope}:badges:${group}:${selfName}`（group = solo / table）。**这是唯一有真实数据污染风险的点，必须最先修。** |
| 0.2 | 引入 `ViewContext`（ViewMode + viewAs 双维度），统计函数统一签名 | `src/core/match-view.ts`（新）、`match-stats-service.ts`、`match-mystic-service.ts`、`match-badge-service.ts` | 把 `selfName` 参数换成 `view`，函数体基本不动 |
| 0.3 | `result` 改派生 | `src/core/match-types.ts` | 移除 `MatchRecord.result` 字段，新增 `getRecordResult(record, view)`；`deriveMatchResult` 保留 |
| 0.4 | `isSelf` 明确为派生 | `src/core/match-types.ts` | 类型上标注派生来源，读取统一走 `applyView` |
| 0.5 | `normalizeMatchPlayers` 拆分校验 | `src/core/match-types.ts:33` | 拆成「人数校验」「成员集合校验（属于本桌）」「数值校验（合计为 0，仅四人局）」三段 |
| 0.6 | 缓存 scope 加 tableId | `src/core/table-identity-service.ts:32` | `match_table_v3:${openid}:${tableId}:${bindingId}`，为一人多桌隔离缓存 |
| 0.7 | 写路径断言 | `src/core/match-service.ts` | 视角态调用 `upsertMatch` / `removeMatch` 直接抛错 |
| 0.8 | **统计按 scope 分流的公共约定** | `match-stats-service.ts`、`match-mystic-service.ts`、`match-badge-service.ts` | 引入 `isTableRecord(record)`，把 §8.6 的口径表固化成共享工具函数，为 Phase 1 铺路 |
| 0.9 | 视角与分组的公共工具函数 | `src/core/match-view.ts` | `selectRecordsByMode(records, mode)`、`badgesForMode(mode)`、`isTableRecord(record)`；ViewMode 状态存本地（默认 `solo`），**不进入云端请求** |

**验收**
- 四个账号各自看到的牌局页、徽章墙、玄学档案、趋势图**与改造前逐像素一致**
- `node --test tests/*.test.cjs` 全绿
- 徽章存储键变更后，老用户的徽章解锁记录需迁移：读旧键、首次进入时合并写新键（一次性兼容逻辑）

### 10.2 Phase 1：独战记分（**零门槛，可独立上线**）

| # | 改动 | 文件 |
|---|---|---|
| 1.1 | 新建 `personal_matches` 集合 + `_openid + playedAt` 索引 | 云端控制台 |
| 1.2 | 新建云函数 `personalMatch`（list/save/remove） | `cloudfunctions/personalMatch/index.js`（新） |
| 1.3 | 新建 `personal-match-service.ts`（含离线队列、乐观锁、冲突） | `src/core/personal-match-service.ts`（新） |
| 1.4 | 录入页形态切换（四人局 / 独战） | `src/pages/record-edit/index.tsx` |
| 1.5 | 录入页无身份可进入独战模式 | `src/pages/record-edit/index.tsx:293` |
| 1.6 | 牌局页无身份降级为"独战记录"视图 + 建桌/入桌入口 | `src/pages/records/index.tsx:72` |
| 1.7 | `listMyMatches()` 合并两路数据 | `src/core/match-service.ts` |
| 1.8 | 统计按 §8.6 口径分流（合并/仅四人局） | `match-stats-service.ts`、`match-mystic-service.ts` |
| 1.9 | 徽章分组（`group: 'solo' \| 'table'`）+ 分区评估（§8.7） | `src/core/match-badge-service.ts` |
| 1.10 | 首页"我的战绩"卡片纳入独战记录 | `src/pages/index/index.tsx:62` |
| 1.11 | 同日重复计分软提醒 | `record-edit`、`personal-match-service` |
| 1.12 | **牌局页顶部「单人视角 / 牌友视角」切换器**（§6.1、§8.6） | `src/pages/records/index.tsx` |
| 1.13 | 徽章墙按视角过滤（单人视角只列单人组，牌友视角只列牌友组） | `src/components/match-badge-wall.tsx`、`src/pages/records/index.tsx` |
| 1.14 | 单人视角趋势图单序列（隐藏图例切换交互与他人曲线） | `src/pages/records/index.tsx` |
| 1.15 | 无身份时切换器只渲染「单人视角」，「牌友视角」置灰并提示 | `src/pages/records/index.tsx` |

**验收**
- 全新微信账号（无任何牌桌身份）可完成：登录 → 记一场独战 → 首页/牌局页看到累计积分与趋势 → 离线保存后恢复网络自动同步
- 顶部切换器在两个视角间切换：统计口径、趋势曲线数量、徽章组、列表内容按 §8.6 口径表变化
- 无身份账号看不到不可用的「牌友视角」死入口
- 四人账号的既有数据与展示**完全不变**
- 独战记录在云端数据库中仅本人 `_openid` 可见（人工抽查）

### 10.3 Phase 2：牌桌参数化与多成员

| # | 改动 | 文件 |
|---|---|---|
| 2.1 | 新建 `table_members` 集合 + 索引 | 云端控制台 |
| 2.2 | `matchTable` 升 v3：`tableId` 从事件传入，成员从 `table_members` 查 | `cloudfunctions/matchTable/index.js` |
| 2.3 | 角色分级（owner/admin/member）+ 操作权限校验 | `matchTable/index.js` |
| 2.4 | 牌局 players 改 `memberId + displayName` | `matchTable/index.js`、`src/core/match-types.ts` |
| 2.5 | `match_reviews` 键改 memberId | `matchTable/index.js:135` |
| 2.6 | `loginUser` 与身份解耦（只返回 user） | `cloudfunctions/loginUser/index.js:18` |
| 2.7 | `list` 改游标分页 | `matchTable/index.js:81` |
| 2.8 | 新增 `table-service.ts` | `src/core/table-service.ts`（新） |
| 2.9 | 新增「我的牌桌」页 + 「加入牌桌」页 | `src/pages/tables/`、`src/pages/table-join/`（新分包） |
| 2.10 | `identity` 页退役，改为牌桌选择 | `src/pages/identity/index.tsx` → 改造成"选择牌桌" |
| 2.11 | 牌局页加牌桌切换器 | `src/pages/records/index.tsx` |
| 2.12 | 录入页支持动态成员 | `src/pages/record-edit/index.tsx:91` |
| 2.13 | 抽签改动态 tableId | `cloudfunctions/matchTable/venue-actions.js`、`src/core/venue-service.ts` |

**兼容策略：`fixed-four` 就是第一张桌，历史零迁移。**
- `match_tables/fixed-four` 保留，`tableId` 仍为 `fixed-four`
- 四个固定名映射为 memberId：`HENING → u_legacy_hening` 等
- 读历史 `table_matches` 时做 `name → memberId` 的**读时映射**（不写库、不改历史数据）
- `match_reviews` 同理做读时映射
- 老客户端带 `schemaVersion: 2` 调用 → 云端返回 `UPGRADE_REQUIRED`（现成机制，`matchTable/index.js:49`）

### 10.4 Phase 3：视角功能与传播

| # | 改动 | 说明 |
|---|---|---|
| 3.1 | 牌友视角正式页 | 牌友榜点人进入；只读；徽章只读 |
| 3.2 | 牌桌分享 | 小程序码（scene=tableId）+ 短码手输 + 微信群转发卡片 |
| 3.3 | 赛季战报海报 | **只含自己的数据**（累计积分/胜率/徽章），作为传播物 |
| 3.4 | 牌桌动态 | "老张的局 · 今天 +40分" 类卡片 |

### 10.5 时间与依赖

| Phase | 依赖 | 预估工作量 | 关键风险 |
|---|---|---|---|
| 0 | 无 | 小（0.5–1 人日） | 徽章存储键迁移遗漏 |
| **1（独战）** | 0 | **中（2–3 人日）** | 统计口径分流写错；重复计分 |
| 2（多桌） | 0 | **大（3–5 人日）** | 云端身份/权限链路是核心，必须事务化 |
| 3（视角+传播） | 2 | 中（2–3 人日） | 分享链路依赖小程序码配置 |

> **Phase 1 是性价比最高的一步**：它不需要任何多桌改造，却让产品对"四人以外的所有人"成立。

---

## 11. 性能与规模

### 11.1 容量估算（1000 桌 × 500 场 × 4 人）

| 集合 | 文档数 | 单文档大小 | 总量 |
|---|---|---|---|
| `table_matches` | 50 万 | ~350 B | ~175 MB |
| `match_reviews` | 最多 200 万 | ~120 B | ~240 MB |
| `table_members` | ~5000 | ~200 B | ~1 MB |
| `personal_matches` | 假设 5 万用户 × 100 局 | ~250 B | ~12 MB |

结论：**单集合、单环境可支撑**。不需要分库分表。

### 11.2 必须改的性能点

| 问题 | 位置 | 现状风险 | 方案 |
|---|---|---|---|
| `list` 一次返回整桌全部牌局 | `matchTable/index.js:81` | 500 场 × 4 人 ≈ 700 KB，逼近云函数返回上限 | 改游标分页，单页 50 条 |
| `pages()` 用 skip 分页 | `matchTable/index.js:30` | skip 深翻页 O(n) | 小规模可接受，超过 1000 条改游标 |
| 客户端一次拉全量后本地算统计 | `match-service.ts:170` | 多桌后本地缓存膨胀 | 牌局列表分页；统计基于已加载窗口或服务端聚合 |
| `updateMatchBadges` 每次刷新重算并写存储 | `match-badge-service.ts:117` | 记录多时 CPU 开销上升 | 保持现状（本地计算，可接受） |

### 11.3 离线策略

现有"本地优先 + 离线队列 + 冲突保留草稿"机制（`match-service.ts`）在多桌 + 独战后需分层隔离：

| 数据 | 缓存键 |
|---|---|
| 四人局 | `match_table_v3:${openid}:${tableId}:${bindingId}` |
| 独战局 | `personal_match_v1:${openid}` |
| 徽章 | `${scope}:badges:${memberId}` |

切换牌桌时清理/换用对应 scope；独战局缓存**不随牌桌切换而清理**（它不属于任何牌桌）。

---

## 12. 迁移与兼容

### 12.1 三层兼容

| 层 | 做法 |
|---|---|
| **数据** | `fixed-four` 保留为第一张桌；历史 `table_matches` / `match_reviews` **不迁移**，读时做 `name → memberId` 映射；独战记录是新集合，无历史包袱 |
| **协议** | `schemaVersion` 2 → 3（`matchTable`）；`personalMatch` 为新函数，独立版本号 |
| **客户端** | 灰度期同时兼容两种牌局记录结构（`name` 字段与 `memberId` 字段并存，读时归一） |

### 12.2 上线顺序

1. 建 `personal_matches` 集合 + 索引；部署 `personalMatch` 云函数（**不写数据，不影响线上**）
2. 建 `table_members` 集合 + 索引（不写数据，不影响线上）
3. 发布客户端 Phase 0 + Phase 1（去视角化 + 独战），协议仍兼容 `schemaVersion: 2`
4. 观察日志：`list` 分页、`UPGRADE_REQUIRED` 比例、独战同步成功率
5. 部署 v3 `matchTable` 云函数（此时 `fixed-four` 行为完全不变，仅协议号升到 3）
6. 发布客户端 Phase 2
7. 开放建桌入口（灰度开关）

### 12.3 回滚

- 云函数回滚到 v2 分支即可（数据层无破坏性变更）
- 客户端 v3 对旧 `tableId` 的兼容映射保证旧数据可读
- 独战记录是独立集合，回滚客户端不影响它，也不影响四人局
- **前提**：Phase 1/2 都不做破坏性数据迁移——这是本方案"历史零迁移"策略的全部意义

---

## 13. 测试计划

现有基建：`tests/helpers/table-harness.cjs` 提供云函数 + 客户端的一体化夹具（内存版 `wx-server-sdk` 模拟），配合 `node --test`。

| 阶段 | 新增测试 | 文件 |
|---|---|---|
| Phase 0 | 视角切换不影响本人数据；徽章键隔离；视角态写操作被拒；`result` 派生正确 | `tests/match-view.test.cjs` |
| Phase 0 | 回归：四人各自的统计/徽章/玄学结果与改造前一致 | 扩展 `tests/match-badges.test.cjs`、`tests/match-mystic.test.cjs` |
| **Phase 1** | **无身份可存/取/删独战记录** | `tests/personal-match.test.cjs` |
| **Phase 1** | **独战记录不被他人读写（`_openid` 隔离）** | `tests/personal-match.test.cjs` |
| **Phase 1** | **统计分流：单人视角累计含独战；牌友视角不含独战** | `tests/personal-match.test.cjs` |
| **Phase 1** | **徽章分区：独战局不占"首战"、不中断连胜；两组互不覆盖** | 扩展 `tests/match-badges.test.cjs` |
| **Phase 1** | **视角切换器：solo/table 切换后口径、曲线数、徽章组符合 §8.6** | `tests/match-view.test.cjs` |
| **Phase 1** | 无身份时牌友视角不可用（不产生越权数据） | `tests/personal-match.test.cjs` |
| **Phase 1** | 独战局离线保存 → 恢复网络自动同步 | `tests/personal-match.test.cjs` |
| Phase 2 | 建桌/入座/移除成员/角色越权；一人多桌缓存隔离；分页游标 | `tests/table-multi.test.cjs`、扩展 `tests/match-cloud-sync.test.cjs` |
| Phase 2 | `fixed-four` 历史记录读时映射正确 | 扩展 `tests/table-migration.test.cjs` |
| Phase 3 | 视角只读；同桌成员可见范围；非成员 403 | `tests/player-view.test.cjs` |

**验收命令**（沿用 README 现有约定）：

```bash
node --test tests/match-view.test.cjs tests/personal-match.test.cjs \
  tests/match-badges.test.cjs tests/match-mystic.test.cjs \
  tests/table-multi.test.cjs tests/table-identity.test.cjs \
  tests/table-migration.test.cjs tests/match-cloud-sync.test.cjs \
  tests/match-seasons.test.cjs
```

**真机验收**（不可省略）：
- 微信 / H5 双端四账号互登，牌局数据一致
- **全新账号（无牌桌身份）走通独战记分全流程**
- 弱网/断网录分，恢复网络后自动同步
- 视角切换页在两端的交互一致性

---

## 14. 风险登记册

| ID | 风险 | 影响 | 概率 | 缓解 |
|---|---|---|---|---|
| R1 | 徽章存储键未区分视角，切视角污染本人徽章 | 高 | **高** | Phase 0.1 优先修 + 专项测试 |
| R2 | 云端权限链改造引入越权 | 高 | 中 | 权限矩阵逐条测试；非成员/越权操作必须 403 |
| R3 | 协议升级导致老用户数据"消失" | 高 | 中 | 读时映射 + UPGRADE_REQUIRED 引导 + 灰度 |
| R4 | `list` 全量返回在大桌崩掉 | 中 | 中 | Phase 2.7 分页 |
| R5 | 视角态误触发写操作污染共享数据 | 高 | 中 | service 层断言 + UI 禁用（双保险） |
| R6 | 一人多桌的本地缓存串味 | 中 | 中 | scope 加 tableId；切换桌时清理 |
| R7 | 抽签模块多桌化遗漏（每日机会是按桌还是按人） | 中 | 中 | 明确：`venueLastDraw` 是**按桌**的（现状即如此） |
| R8 | 产品过度扩张，训练主线被稀释 | 中 | 中 | 训练模式零门槛不动；牌桌功能全部放分包、Tab 不变 |
| **R9** | **独战局与四人局重复计分（同一局记两次）** | **中** | **高** | 同日软提醒（§8.4）；UI 明确区分「四人局 / 独战」 |
| **R10** | **徽章名次逻辑被独战局打穿（占"首战"、中断连胜）** | **中** | **高** | 徽章分区计算（§8.7）+ 专项测试 |
| **R11** | **独战局把"合计为 0"等四人局不变量带偏** | 中 | 中 | 校验按 scope 分流；独战局不做合计校验 |
| **R12** | **无身份用户进牌局页看到空白** | 低 | 中 | 牌局页降级为单人视角（§8.6），不留死胡同 |
| **R13** | **两视角的徽章解锁状态互相覆盖** | 中 | 中 | 存储键按 `group` 区分（§8.8）；两组各自评估、各自存储 |
| **R14** | **两个视角的"累计积分"数值不同，用户以为是 bug** | 中 | 中 | 牌友视角主卡标注「仅四人局」；单人视角标注「含独战」；口径表固化在 §8.6 |
| **R15** | **切到牌友视角后误以为可以替别人录分** | 中 | 中 | 视角态禁用写操作 + service 断言（§6.3 铁律 3） |

---

## 15. 待决策问题

| # | 问题 | 建议 | 决策人 |
|---|---|---|---|
| Q1 | 牌桌是"邀请制固定成员"还是"随时可加入的公共桌"？ | v3 先做**邀请制**（短码入座，人数上限 4，成员可移除），公共桌放到 v3.1 | 产品 |
| Q2 | `viewer/guest` 只读成员 v3 要不要做？ | v3.1 再做，v3 先用"入座即 member" | 产品 |
| Q3 | 「看某位牌友」时是否展示"TA 的玄学画像"？ | **不展示**（§7.2），可考虑展示脱敏的"TA 近 10 场正分率" | 产品 |
| Q4 | 徽章是否允许展示同桌的？ | 允许，只读 + 明确标注"TA 的荣誉" | 产品 |
| Q5 | 赛季战报海报是否对外可见？ | 是，但**只含自己的数据** | 产品 |
| Q6 | 牌桌短码长度 | 6 位（去掉易混字符 0/O/1/I），支持手输 + 小程序码 | 技术 |
| Q7 | 是否保留 `fixed-four` 的"固定四人"品牌表达？ | 保留为一张**普通牌桌**（名字"我们的小桌"），不特殊化 | 产品 |
| **Q8** | **独战记录是否允许"升级"为四人局**（补齐其他三人后转为共享）？ | v3 不做（跨集合搬移 + 幂等复杂）；v3.1 可考虑 | 产品 + 技术 |
| **Q9** | **独战局能否解锁「首战告捷」？** | **不能**（§8.7：首战 = 第一场四人局）；该徽章属牌友组，只玩独战的用户拿不到 | 产品 |
| **Q10** | **独战局的地点是否参与「福地 / 雷区」称号？** | **参与**（地点是我自己的体验数据）；但只统计 ≥5 场的地点 | 产品 |
| **Q11** | **独战局是否要求填地点？** | 不要求，可为空；为空则不参与地点分析 | 产品 |
| **Q12** | **牌局页无身份时的默认入口** | 直接进入**单人视角**（不弹认领引导），「牌友视角」置灰并提示可加入牌桌 | 产品 |
| **Q13** | **单人组是否新增"独战专属"徽章**（如「独行侠」= 累计 10 场独战、「独行连胜」= 独战连续 3 场正分）？ | 建议新增 2 枚，否则纯独战用户的徽章墙只有通用场次/分数类，缺少"独战"身份感 | 产品 |
| **Q14** | **单人视角的趋势图是否只画"我"一条线？** | 是（§8.6）；单序列时隐藏图例切换交互 | 产品 |
| **Q15** | **牌友视角要不要也保留玄学卡片？** | 当前设计**不保留**（玄学是个人画像）；若产品希望"牌友视角"也像现在的牌局页一样完整，可放宽 | 产品 |
| **Q16** | **单人视角的"累计积分"是否包含我在四人局的分？** | **包含**（= 我的总账）；牌友视角则是"仅四人局"口径，两个数不同，主卡必须分别标注（§8.6） | 产品 |

---

## 附录 A：字段映射表（v2 → v3）

| v2 | v3 | 迁移方式 |
|---|---|---|
| `tableId: 'fixed-four'` | `tableId` 动态 | fixed-four 保留为一张桌 |
| `members: { NAME: { openid, bindingId } }` | `table_members` 集合 | 读时映射 |
| `players[].name` | `players[].memberId` + `displayName` | 读时映射（name → 固定 memberId 映射表） |
| `players[].isSelf` | 派生 | 读取时按 view 计算 |
| `MatchRecord.result` | 派生 | 读取时按 view 计算 |
| `match_reviews.playerName` | `match_reviews.memberId` | 读时映射 |
| `table.adminOpenid` | `table_members[].role = 'owner'` | 读时映射 |
| `identity.playerName` | `identity.memberId` + `displayName` | 客户端双字段过渡 |
| （无） | `personal_matches` 集合 | 新增，纯私有 |

## 附录 B：错误码

| 码 | 含义 | 客户端处理 |
|---|---|---|
| `UNAUTHORIZED` | 未登录 | 引导登录 |
| `UPGRADE_REQUIRED` | 协议版本不符 | 提示升级小程序 |
| `UNBOUND` | 身份/绑定失效 | 清除身份缓存，跳牌桌选择 |
| `FORBIDDEN` | 角色权限不足 | 提示所需权限 |
| `NOT_MEMBER` | 不是该桌成员 | 返回"我的牌桌" |
| `TABLE_FULL` | 人数已满 | 提示换桌 |
| `ALREADY_MEMBER` | 已是成员 | 幂等返回 |
| `TABLE_NOT_FOUND` | 短码无效 | 提示检查 |
| `CONFLICT` | 版本冲突 | 保留草稿，刷新重试 |
| `DELETED` | 牌局已删除 | 提示并清理本地 |
| `RATE_LIMITED` | 频控（建桌/入座/录分） | 稍后重试 |
| `INVALID` | 参数非法 | 通用错误 |

## 附录 C：术语对照（代码 → 本文）

| 代码 | 本文术语 |
|---|---|
| `playerName` / `PlayerName` | `displayName` / `memberId` |
| `FIXED_MATCH_PLAYERS` | （废弃）→ `table_members` |
| `getTableIdentity()` | `getCurrentMembership()`（某桌内的身份） |
| `identityScope()` | `tableScope()`（含 tableId） |
| `fixedMatchRecords()` | `tableMatchRecords()` |
| `normalizeMatchPlayers()` | `validateMatchPlayers(members)` |
| `SELF_PLAYER_NAME` | （废弃）→ 当前身份的 memberId |
| `listMatches()` | `listTableMatches()`（四人局） + `listPersonalMatches()`（独战）+ `listMyMatches()`（合并） |
| （新增）`ViewMode` | 单人视角 / 牌友视角（数据域，§6.1） |
| （新增）`MatchBadge.group` | 徽章分组 solo / table（§8.7） |
| `settleUnit: 'score' \| 'money'` | `'money'` 为历史遗留，仅用于识别旧存档；v3 可下线 |
