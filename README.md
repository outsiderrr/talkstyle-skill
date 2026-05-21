# talkstyle-skill

Chinese dialogue writing skill that strictly enforces `locution ≈ illocution` —— the literal meaning of words equals what the speaker wants the listener to understand.

**One sentence**: controls how AI writes Chinese dialogue, blocking the LLM's habit of inventing flowery metaphors / formal parallelism / archaic vocabulary / double negatives / scrambled word order.

Companion to:

- [`baimiao-skill`](https://github.com/outsiderrr/baimiao-skill) — narration-layer prose control (白描 / "plain description")
- [`zh-dict-mcp`](https://github.com/outsiderrr/zh-dict-mcp) — Chinese dictionary lookup MCP, used as D1 backend

---

## Why this exists

LLMs writing Chinese dialogue invent expressions no real person would say. Examples from real AI output:

| LLM-typical output | Why it's wrong |
|---|---|
| "墙薄，**人耳朵更薄**。" | "ears being thin" has no physical meaning — pure AI showing off |
| "这名字在这儿**不买酒也不买平安**。" | literal + abstract parallelism — signature AI tone |
| "他**把心锁进铁盒里**。" | live metaphor compressing emotions into a fresh image |
| "**老实讲**，**我跟你说**，这事我没法办。" | redundant filler openings + double redundancy |
| "**之所以**他不来，**是因为**昨天发生了一件让他感觉到他不应该来的事。" | obscure nested sentence; main info buried |
| "**他打人很厉害。**" | syntactic ambiguity (good at fighting? hits hard?) — no anchor |

`talkstyle-skill` blocks these via **6 parallel dimensions**:

1. **D1 字面直达** (literal-direct) — no live metaphor / metonymy / irony / euphemism / implicature
2. **D2 拒绝装饰** (no ornament) — no parallelism / chiasmus / rhyme / repetition / 成语 stacking
3. **D3 避免晦涩** (avoid obscurity) — no rare characters / classical Chinese / unexplained jargon / nested long sentences
4. **D4 避免歧义** (avoid ambiguity) — no unresolvable reference / syntactic / lexical ambiguity (three-state output: pass / fail / flag)
5. **D5 简明** (be brief) — no filler openings / redundant V+N / adverb stacking / double negation / repetition
6. **D6 有序** (be orderly) — no temporal / causal / conditional inversion without markers; main info first

Any dimension hit → fail. Detailed specs in [`references/`](references/).

---

## Install

This is a Claude Skill. Drop the entire repository into your Claude Skill directory, or reference it from a parent skill.

```bash
# Recommended: clone into your skill collection
git clone https://github.com/outsiderrr/talkstyle-skill ~/.claude/skills/talkstyle-skill
```

Or use it directly via the Skill tool if your Claude Code session can discover this directory.

### D1 字典查询依赖

D1 (字面直达) requires the [`zh-dict-mcp`](https://github.com/outsiderrr/zh-dict-mcp) MCP server for dictionary lookups. Install it via your MCP-aware client:

```bash
# Claude Code
claude mcp add zh-dict-mcp -- uvx zh-dict-mcp

# Codex CLI
codex mcp add zh-dict-mcp -- uvx zh-dict-mcp

# Cursor / Claude Desktop / Windsurf / Zed — see zh-dict-mcp README
```

D2-D6 do not require dictionary lookup; they run on pure LLM pattern recognition + trigger word lists.

---

## Quick example

In Claude Code / Claude Desktop / Cursor with talkstyle-skill installed:

```
[user]
帮我用 talkstyle-skill 写一个 NPC 的对白。
角色：25 岁包厘街酒吧女招待 Lucy。
场景：玩家问她"有没有看到一个穿黑大衣的男人"。
意图：Lucy 知道但不想直说，要警告玩家"这个名字在这儿不能随便提"。

[Claude with talkstyle-skill]
（先在脑中写出动机：警告但不吓人 → 用具体物理事实"门关不严"代替"耳朵薄"等 figurative）

NPC dialogue: "莱特？这名字在我们这从来不带好消息。你把声音再压低半截——后厨门关不严。"

(D1 ✓ no live metaphor; D2 ✓ no parallelism; D3 ✓ no obscure words; D4 ✓ no ambiguity; D5 ✓ no redundancy; D6 ✓ time/causal markers explicit)
```

---

## Performance benchmark

talkstyle-skill v0.1 specifically targets these LLM dialogue failure modes (from real Forgewright project output):

| Failure pattern | Caught by | Coverage |
|---|---|---|
| Live metaphor ("把心锁进铁盒里") | D1 | High (via zh-dict-mcp lookup) |
| Literal+abstract parallelism ("不买酒也不买平安") | D2 + D1 | High (multi-class hit) |
| Tough-guy opener ("少兜圈子") | D5 (filler) + D6 (answer-before-context) | Medium |
| 双重否定 ("不是不来") | D5 | High |
| 长 NP 前置主信息埋藏 | D6 | High |
| 答非所问 / 答前铺垫过长 | D6 + D5 | High |
| AI 文学腔词（颔首 / 凛然 / 释怀）| **NOT caught by v0.1** | v0.3 work |

For "AI 文学腔" register issues (颔首类), see the planned **v0.3** roadmap.

---

## Roadmap

- **v0.1** (current): `locution ≈ illocution` convergence, 6 dimension checks
- **v0.2** (planned): motivation layering — handle subtext / implicature / 子动机
- **v0.3** (planned): sociolect / register matching — character-bound vocabulary (颔首 / 凛然 etc)
- **v0.4+** (planned): tone / relational dynamics (aggressive / 婉转 / defensive)

---

## How it fits with other skills

```
                          ┌──────────────┐
                  叙述层 → │ baimiao-skill│
                  (旁白 / │              │
                   描写)  └──────┬───────┘
                                 │
                          ┌──────┴───────┐
                          │ Final review │
                          │  取合集判定    │
                          └──────┬───────┘
                                 │
                  对白层 → ┌─────┴────────┐
                  (NPC 引号  │ talkstyle-   │ ── D1 → zh-dict-mcp
                   /玩家选项)│  skill       │
                          └──────────────┘
```

Two layers are independent. A dialogue node only goes through `talkstyle-skill`. A narration node only goes through `baimiao-skill`. Each layer reports pass / fail / flag independently; the final reviewer takes the union.

For CRPG context where `dialogue_graph` has 5 node types (narration / npc_narration / npc_dialogue / player_narration / player_option), use:

- Type 1 (narration), Type 2 (npc_narration), Type 4 (player_narration) → `baimiao-skill` + (future) `baimiao-rpg-node-skill`
- Type 3 (npc_dialogue), Type 5 (player_option) → `talkstyle-skill` + (future) `talkstyle-rpg-node-skill`

---

## Detailed dimension specs

| File | Dimension | What it covers |
|---|---|---|
| [`references/d1_spec.md`](references/d1_spec.md) | D1 字面直达 | 9 categories of literal ≠ intended (metaphor / simile / metonymy / irony / etc) + dictionary integration |
| [`references/d2_spec.md`](references/d2_spec.md) | D2 拒绝装饰 | 7 categories of formal patterning (parallelism / chiasmus / rhyme / etc) |
| [`references/d3_spec.md`](references/d3_spec.md) | D3 避免晦涩 | 4 categories (rare chars / classical / jargon / nested) + trigger word lists |
| [`references/d4_spec.md`](references/d4_spec.md) | D4 避免歧义 | 3 categories + three-state output (pass / fail / flag) |
| [`references/d5_spec.md`](references/d5_spec.md) | D5 简明 | 5 categories + substitution test + particle boundaries |
| [`references/d6_spec.md`](references/d6_spec.md) | D6 有序 | 5 categories + ≤10 char topic prepose whitelist |

---

## License

MIT

## Status

v0.1.1 — initial public release. 6 dimensions all passed through one round of adversarial code review.
