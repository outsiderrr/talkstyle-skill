---
name: talkstyle-skill
description: 写 CRPG / 小说 / 剧本 / chatbot 角色对白时的"人物说话风格"控制 skill。v0.1 强制 locution ≈ illocution（字面意义 ≈ 意图意义），通过 6 个并列维度（字面直达 / 拒绝装饰 / 避免晦涩 / 避免歧义 / 简明 / 有序）检查每句对白；任一命中即 fail。专治 LLM 写中文对白爱犯的"活比喻 / 文人对仗 / 古汉语腔 / 双重否定 / 句序乱"等 anti-pattern。覆盖 NPC 引号内对白 + 玩家第一人称选项。
---

# talkstyle-skill v0.1

> Talk-Style Skill —— 控制 AI 写中文对白时的说话风格。
> 跟 [`baimiao-skill`](https://github.com/outsiderrr/baimiao-skill)（叙述层）配套使用。

## 一、本质定义

`talkstyle-skill` 管的是 **AI 生成的人物对白本身的说话风格**——不管叙述层（旁白 / 物理描写），不管角色身份匹配（v0.3+），只管这一句话**说出口**时是否符合"人话该有的样子"。

v0.1 的核心断言：

> **句子的字面意义 ≈ 说话人想让听者接收的意图意义**（locution ≈ illocution）

也就是说，v0.1 不允许活比喻、不允许形式装饰、不允许晦涩字、不允许歧义、不允许冗余、不允许顺序乱。这是 6 维度并列检查，任一维度命中即 fail。

**跟 baimiao-skill 的对应关系**：

| skill | 管什么层 | 取消什么 AI 习惯 |
|---|---|---|
| `baimiao-skill` | 叙述层（narration / 物理描写）| 抒情升华、心理代入、白话化"作者感" |
| `talkstyle-skill` | 对白层（dialogue / 选项）| 活比喻、文人对仗、古汉语腔、双重否定、答非所问 |

两层独立判定，**取合集** —— 一段 AI 生成内容必须同时通过两层才算合规。

## 二、构成要件（6 维度并列）

每句对白必须**同时**通过以下 6 个维度。任一 fail → 整句 fail。

| # | 维度 | 一句话 | 学术锚点 |
|---|---|---|---|
| D1 | **字面直达** | 字面 ≈ 意图，不用活比喻 / 借代 / 反语 / 委婉 / 暗示 | Austin locution ≈ illocution |
| D2 | **拒绝装饰** | 不为美感重排句式（对仗 / 排比 / 押韵 / 字数对齐 / 反复 / 成语堆叠 / 一虚一实）| Leech & Short formal patterning |
| D3 | **避免晦涩** | 不用生僻字 / 古汉语 / 未解释 jargon / 长嵌套句 | Grice manner-1 |
| D4 | **避免歧义** | 字面有且仅一种合理理解；上下文消歧需显式锚点 | Grice manner-2（三态：pass / fail / flag）|
| D5 | **简明** | 字数对得起信息量；无客套铺垫 / 冗余动名词 / 副词堆叠 / 双重否定 / 句内反复 | Grice manner-3 |
| D6 | **有序** | 信息颗粒按合理顺序（时序 / 因果 / 条件 / 主次 / 答问）；仅允许 ≤10 字句首前置 | Grice manner-4 |

详细 spec 见 [`references/d1_spec.md`](references/d1_spec.md) ~ [`references/d6_spec.md`](references/d6_spec.md)。

## 三、实现机制

### D1 字面直达

- 禁止 9 类修辞：活比喻 / 明喻 / 活借代 / 拟人 / 用典 / 夸张 / 委婉 / 反语 / 显性 A 代 B 暗示
- 工程后端：调用 [`zh-dict-mcp`](https://github.com/outsiderrr/zh-dict-mcp) 的 `lookup_dictionary` 工具——CC-CEDICT 收录"意图义"为独立义项的属死比喻，pass；否则属活比喻，fail
- 详细：[`references/d1_spec.md`](references/d1_spec.md)

### D2 拒绝装饰

- 禁止 7 类形式装饰：对称结构（对仗 / 交错配列 / 回环）/ 一虚一实 / 排比 / 押韵 / 字数对齐 / 反复 / 成语堆叠
- 严格 fail，命中即砍，不留 flag
- 详细：[`references/d2_spec.md`](references/d2_spec.md)

### D3 避免晦涩

- 禁止 4 类：生僻字 / 古汉语虚词 / 专业 jargon 与缩写无解释 / 长嵌套句
- 工程：客观触发词表前置扫描（GB2312 / 文言虚词 / 缩写型 token / 句长 30 字）+ LLM 兜底判定
- 详细：[`references/d3_spec.md`](references/d3_spec.md)

### D4 避免歧义（**三态独有**）

- 禁止 3 类：指代歧义 / 句法歧义 / 词汇歧义无消歧
- **三态输出：pass（显式锚点消歧）/ flag（上下文不足但可能可解）/ fail（单句明显冲突或双解都合理）**
- 这是 v0.1 唯一引入 flag 路径的维度——D4 结构性最难判，中文重上下文
- 详细：[`references/d4_spec.md`](references/d4_spec.md)

### D5 简明（**含替换测试**）

- 禁止 5 类：客套铺垫 / 冗余动名词 / 副词堆叠 / 双重否定 / 同义并列
- **类别 1 / 2 走替换测试**（删除或替换后信息是否不变）—— 保留字面承载信息的"看似冗余"短语
- **语气粒子边界**（吧 / 啊 / 呢 / 嘛 / 了）只有在删后句类 / 时体 / 确认状态不变才算冗余
- 详细：[`references/d5_spec.md`](references/d5_spec.md)

### D6 有序（**白名单局部豁免**）

- 禁止 5 类：时序倒置 / 因果条件倒置无标记 / 主信息埋藏（句首 NP >10 字）/ 答前铺垫过长 / 信息流颠倒
- **唯一允许的 reordering**：句首短前置成分（≤10 字 topic / 时间 / 地点 / 条件）+ 逗号 + 完整句
- **关键：白名单只局部豁免该 reordering，不让句子整体短路 pass**——其余部分仍扫
- 详细：[`references/d6_spec.md`](references/d6_spec.md)

## 四、运作机制（设计原理）

### Why 6 维度并列？

来自 Grice 合作原则的**方式准则**（manner maxim）拆分为 4 条（avoid obscurity / avoid ambiguity / be brief / be orderly），加上 Austin locution-illocution 对齐（D1）+ Leech & Short formal patterning 反装饰（D2），刚好覆盖 v0.1 的"字面 ≈ 意图 + 形式直白"完整范围。

### Why locution ≈ illocution 收敛？

LLM 写中文对白时高频陷阱是"为了显得像人 / 像文学"加各种修辞、铺垫、装饰、暗示。这些都让"字面"和"意图"产生偏差，听者要做推理才能理解。v0.1 强制把这个偏差砍到零——所有"额外的语用层"留给 v0.2 再加回来。

代价：失去一些"自然口语模式"（afterthought / 双重否定的勉强承认 / 角色磨叽风格等）。
收益：清晰、可工程化、跑得稳。

### Why 各维度有不同判定立场？

- **D1**：替换测试 + 字典查询 + 兜底 fail（有客观背书）
- **D2**：严格 fail，不留兜底（装饰永远不承重信息）
- **D3**：触发词表前置扫描 + LLM 兜底（混合 mode）
- **D4**：**三态独有**（中文重上下文，必须有 flag 路径）
- **D5**：替换测试组 + 机械模式组（区分"承载信息 vs 纯冗余"）
- **D6**：白名单局部豁免 + 模式扫描（不允许整体短路）

每个维度的"严格度策略"按其结构特性选择，不一刀切。

## 五、边界条件

### v0.1 不处理

| 留给 | 内容 |
|---|---|
| **v0.2** | subtext / implicature / motivation / 子动机 / 双重否定的语用层 / 委婉的"避讳"动机 / afterthought 的"想起补充"动机 |
| **v0.3** | sociolect / register matching / 角色身份相关词袋（颔首 / 凛然 / 释怀 / 啜饮 / 莞尔）/ 角色阶层用语 / 角色磨叽磨蹭性格 |
| **v0.4+** | tone / relational dynamics（aggressive / 婉转 / 防御 / 攻击）/ 跨多句的信息组织顺序 |

### 不在 talkstyle-skill 范围

- 叙述层文字（旁白 / 物理描写 / 心理描写）→ 走 [`baimiao-skill`](https://github.com/outsiderrr/baimiao-skill)
- 配音 / TTS / 翻译 / 字幕
- 角色人设设计 / character card（character.ai 那种）

## 六、相邻概念辨析

| 相邻 skill / 工具 | 关系 |
|---|---|
| [`baimiao-skill`](https://github.com/outsiderrr/baimiao-skill) | 叙述层 vs talkstyle 对白层。**两者独立判定，取合集** |
| [`zh-dict-mcp`](https://github.com/outsiderrr/zh-dict-mcp) | talkstyle D1 的**字典查询后端**。Reviews use `lookup_dictionary` MCP tool |
| `talkstyle-rpg-node-skill`（待建）| talkstyle 的 CRPG 节点级扩展，处理 dialogue_graph 节点类型 3 / 5 的工程约束（待 v0.2 出） |
| Claude 训练自带"creative writing" | talkstyle 通过 6 维度约束**反**这些 AI 创作惯性 |

## 七、写完后自检清单（统合 D1-D6）

每写完一句对白，按顺序检查：

```
□ D1：字面 ≈ 意图？无活比喻 / 借代 / 反语 / 委婉 / 暗示？
  （疑似 figurative 时调 lookup_dictionary 验证）
□ D2：无形式装饰？无对仗 / 排比 / 押韵 / 字数对齐 / 反复 / 成语堆叠 / 一虚一实？
□ D3：无生僻字 / 古汉语 / 未解释 jargon / 长嵌套句？
□ D4：字面有且仅一种合理理解？有显式锚点支持？
  （边缘 case → flag 给人审）
□ D5：字数对得起信息量？无冗词 / 双重否定 / 副词堆叠？
□ D6：信息颗粒按合理顺序？仅句首短前置（≤10 字）？

任一不过 → 重写
全部通过 → 进入下一句
```

## 八、与 baimiao + zh-dict-mcp 的调用顺序

```
┌─────────────────────────────────────────────────────┐
│  生成对白：作者 / LLM 输出一句话                       │
└───────────────────┬─────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────┐
│  Layer 1: baimiao-skill 判（仅叙述层 narration）     │
│  → 对白本身跳过这一层                                  │
└───────────────────┬─────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────┐
│  Layer 2: talkstyle-skill 判（本 skill）             │
│  D1 → lookup_dictionary 调 zh-dict-mcp 查字典         │
│  D2-D6 → LLM 模式识别 + 触发词表扫描                  │
│  → 任一 fail / flag → 重写或人审                      │
└───────────────────┬─────────────────────────────────┘
                    ↓
                  发布
```

**注意事项**：

1. **D4 三态**：pass / fail / flag。其他 5 维度都是 pass / fail。flag 的对白需要人审
2. **多维度命中**：取合集报告，不去重——一句话被 D1 + D6 同时 fail 比只被一个 fail 更易写清楚反馈
3. **跟 baimiao-skill 共用 review pipeline**：可以两层串联跑（baimiao 先 / talkstyle 后），也可以并行跑（两个独立 reviewer）
4. **依赖 zh-dict-mcp**：D1 reviewer 必须能访问 lookup_dictionary 工具。配置见 [zh-dict-mcp README](https://github.com/outsiderrr/zh-dict-mcp)

---

## 版本与演进

- **v0.1**（当前）：locution ≈ illocution 收敛，6 维度并列检查
- **v0.2**（规划）：引入动机分层，处理 subtext / implicature / 子动机
- **v0.3**（规划）：引入 sociolect / register / 词袋匹配（角色身份决定用词）
- **v0.4+**（规划）：tone / relational dynamics

## 许可

MIT
