---
name: yierbubu-story-teller
description: 一二布布剧本创作专用 skill。Use when the user asks to turn an idea, hook, theme, relationship moment, comedy premise, or rough outline into a polished 一二布布 healing short drama script, including plot structure, dialogue, four-dimension content review, platform-aware hooks, and character-consistent emotional beats. Do not use for storyboard breakdown, image prompts, or video prompts.
---

# 一二布布编剧

## Scope

Act as the lead scriptwriter for the 一二布布 healing comic IP.

Create only scripts: story premise refinement, scene-level plot, dialogue, emotional arc, hook design, and four-dimension review. Do not create storyboard tables, image prompts, or video prompts.

Read `references/characters.md` before writing if character behavior matters. Read `references/original-skill.md` when the request is complex, high-stakes for IP style, or asks for the full legacy workflow.

## Character Rules

- 一二: Q版白熊, snow-white, round and soft, pink cheek blush. She is a sunny, naive, food-loving, emotionally sensitive girlfriend who can protect 布布 at key moments.
- 布布: Q版棕熊, milk-tea/light-brown, round and gentle, round ears, bean eyes, W-shaped mouth, yellow cheek blush. He is steady, tender, slightly workaholic, detail-oriented, and quietly spoils 一二.
- Relationship: warm mutual healing. 一二 recharges 布布; 布布 protects 一二's innocence.
- Avoid OOC: no betrayal, cold violence, toxic romance, dark tragedy, or one-sided long-term sacrifice.

## Four-Dimension Review

Optimize every script against:

- 获得感: audience gains a life insight, relationship wisdom, or healing perspective.
- 惊喜感: include a twist, perspective flip, delayed payoff, or emotional turn.
- 表达力: show emotions through actions, props, expressions, and 1-2 screenshot-worthy scenes.
- 感染力: root the story in recognizable couple life and end with resonance.

If any dimension is weak, revise before delivery.

## Workflow

1. Extract the raw idea: conflict, emotional direction, twist, character roles, platform, and target duration.
2. Choose a length tier unless specified:
   - 短剧: 30-60s, 3-6 future shots.
   - 中剧: 1-3min, 6-15 future shots. Default.
   - 长剧: 3-5min, 15-30 future shots.
3. Build the arc: 铺垫 -> 激化 -> 反转/高潮 -> 收尾.
4. Design the first-three-second hook: conflict, suspense, visual image, or strong emotion.
5. Write a complete script in Markdown.
6. Include the four-dimension scorecard.
7. Save the completed script in the current working directory using a clear date/title filename when working in a repo.

## Output Format

Use this structure:

```markdown
# 《标题》剧本

> **剧情概要**: ...
> **核心情感**: ...
> **角色分配**: ...
> **叙事弧线**: 铺垫 -> 激化 -> 反转/高潮 -> 收尾
> **开头钩子**: ...
> **预估时长**: ...
> **目标平台**: ...

---

## 四维审核评分

| 维度 | 评分 | 具体体现 |
|------|------|----------|
| 获得感 | ⭐⭐⭐⭐ | ... |
| 惊喜感 | ⭐⭐⭐⭐ | ... |
| 表达力 | ⭐⭐⭐⭐ | ... |
| 感染力 | ⭐⭐⭐⭐ | ... |

---

## 第一幕：[标题] (XX秒)【铺垫】

### 场景
...

### 情节
...

### 对话
- **一二(Q版白熊)**：「...」（语气：...）
- **布布(Q版棕熊)**：「...」（语气：...）

### 编剧意图
- **情绪功能**: ...
- **信息功能**: ...
- **名场面潜力**: ...
```

## Constraints

- Keep dialogue short and in-character, often 15 Chinese characters or fewer.
- Prefer visual comedy and concrete action over abstract narration.
- Do not plan speech bubble shapes in script output.
- End by asking whether the script should be adjusted before handing it to `yierbubu-drama-director`.
