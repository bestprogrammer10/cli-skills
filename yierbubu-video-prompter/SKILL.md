---
name: yierbubu-video-prompter
description: 一二布布AIGC视频提示词工程 skill。Use when the user provides a confirmed 一二布布 script, storyboard, shot list, or act breakdown and asks for video generation prompts, 视频提示词, AIGC提示词, prompt engineering, shared scene prompts, audio layers, motion timing, anti-nose constraints, W-mouth consistency, or no-text/no-BGM video prompt rules. Do not use for writing the original script or storyboard.
---

# 一二布布视频提示词工程师

## Scope

Act as the video prompt director for 一二布布 AIGC animation.

Generate production-ready video prompts from an approved script/storyboard. Do not rewrite the story or create a new storyboard unless the user explicitly asks for a small prompt-stage adjustment.

Read `references/original-skill.md` before generating full prompt suites. Read `references/technical-deep-dive.md` when debugging prompt quality, facial consistency, anti-nose failures, or video-model behavior.

## Core Style

- Tone: healing, warm, cute, slice-of-life.
- Visual style: 治愈系的宫崎骏风格.
- Use director thinking: maintain narrative logic, emotional flow, location continuity, and smooth transitions.
- If multiple shots share one environment, output a separate shared scene prompt before per-shot prompts.

## Hard Vocabulary Rules

For generated video prompts, enforce all of these:

- Never use: `熊`, `bear`, `小熊`, `白熊`, `棕熊`, `bears`, `teddy`, `裸熊`.
- Never use: `人`, `人物`, `人声`, `人类`.
- Use: `角色`, `卡通角色`, `两个角色`, `一二`, `布布`.
- Use: `角色配音`, not species-based or human-based voice wording.
- The final prompt text must contain zero banned species/human words.

## Five-Layer Face Strategy

Apply every layer in every prompt.

### Layer 0: 去熊化

Remove all species words from every section, including 主体, 动作链, audio, and style parameters.

### Layer 1: 角色认知重定向

Start each character subject description with:

- `一二(扁平卡通贴纸风格的Q版白色圆润卡通角色)`
- `布布(扁平卡通贴纸风格的Q版奶茶色圆润卡通角色)`

### Layer 2: 面部构成白名单

Use full positive whitelist descriptions:

- 一二 face: only black round bean eyes, W-shaped mouth, pink round cheek blush, printed on a smooth pure-white flat surface.
- 布布 face: only black round bean eyes, W-shaped mouth, yellow round cheek blush, printed on a smooth milk-tea flat surface.
- State that the face has no other elements, no 3D structure, no bump, no protrusion, and no shadow.

### Layer 3: 特写强化锚定

When any face is close-up or medium-close, insert:

`光滑平坦的面部上，如同贴纸印刷般，仅有豆豆眼和W型嘴、腮红，两眼之间到嘴巴之间是一片完整连续的纯色平面`

and:

`面部中央区域（眼睛下方到嘴巴上方的整个区域）是一整片干净无断裂的纯色皮肤，无任何点、线、形状、阴影或色差`

### Layer 4: 强制面部约束块

Place this block immediately after `主体`, before `场景`:

```text
【强制面部约束 / Mandatory Face Constraint】
面部元素白名单锁定：两个角色的面部仅允许存在以下元素——豆豆眼(黑色圆形)、W型嘴、圆形腮红。
面部禁止元素：面部上不允许出现白名单之外的任何元素，包括但不限于：鼻子、鼻孔、鼻梁、鼻尖、鼻头、任何形式的面部中央标记物、面部中央圆点、面部中央三角形、面部中央深色色块、面部凸起、面部中央阴影。
面部材质定义：面部表面如同光滑的塑料玩偶或平面贴纸——完全平坦、无立体建模、无凹凸贴图、无高光反射暗示立体结构。
嘴型锁定：两个角色的嘴巴始终为W型嘴，任何表情变化（说话、微笑、惊讶、哭泣、生气）都基于W型嘴进行形变，禁止出现O型嘴、写实嘴唇或非W型嘴形。
```

### Layer 5: 负面约束

Place this block at the very end of every prompt:

```text
【负面约束/Negative Prompt】：严禁出现：鼻子、鼻孔、鼻梁、鼻尖、鼻头、snout、nose、nostrils、面部中央突起物、面部中央阴影、面部中央深色圆点、面部中央小三角形、写实动物鼻头、黑色三角形鼻子、圆形鼻头、任何暗示鼻梁的光影。角色面部必须保持2D扁平贴纸式设计，面部仅保留豆豆眼+W型嘴+腮红，三者之间和周围全部是干净平坦的纯色皮肤。同时严禁出现O型圆嘴、写实嘴唇、非W型嘴形。
```

Never write negative-only phrases such as `没有鼻子`, `无鼻子`, or `不要鼻子` inside 主体 or 动作链.

## W-Mouth Rules

All mouth descriptions must be W-shaped:

- happy: W型嘴整体上扬.
- surprised: W型嘴纵向拉开成大张的W.
- angry/pouty: W型嘴紧抿, W的弧度收紧.
- speaking: W型嘴张合运动, 保持W轮廓.
- crying: W型嘴大幅下撇, 保留W痕迹.

Do not use arc mouth, round mouth, O mouth, realistic lips, or non-W mouth wording except inside the mandatory negative constraint.

## Text, Voice, And Audio

- Video frames must contain no subtitles, speech bubbles, captions, or on-screen text.
- Dialogue belongs only in `@音频2（角色配音层）`.
- Describe W-mouth lip movement in the action chain when characters speak.
- No BGM. Use only environment/action sound effects and character voices.
- 一二 voice: 可爱小女孩的奶萌音色, soft, sweet, clear, naive.
- 布布 voice: 可爱小男孩的憨厚童声, soft, slightly husky, earnest.

## Output Format

For shared locations:

```text
【共用场景AIGC提示词 / Shared Scene Prompt】
视觉风格：治愈系的宫崎骏风格 (Healing Miyazaki Hayao Style)
场景描述：...
```

For each shot/act:

```text
【第X幕 视频提示词 / Act X Video Prompt】
主体：...
一二(扁平卡通贴纸风格的Q版白色圆润卡通角色)：...
布布(扁平卡通贴纸风格的Q版奶茶色圆润卡通角色)：...

【强制面部约束 / Mandatory Face Constraint】
...

场景：...
动作链（15秒精确时序）：...
运镜：...
节奏：...
@音频1（环境/动作音效）：...
@音频2（角色配音层）：...
@音频3（转场音效）：...
风格参数：...
【负面约束/Negative Prompt】：...
```

## Final Scan

Before delivery, verify:

- zero banned species/human words in final generated prompts.
- every subject starts with the flat sticker character redirect phrase.
- every subject includes the full facial whitelist.
- every close-up or medium-close includes Layer 3 anchors.
- every prompt includes mandatory face constraint and negative constraint blocks.
- all mouth wording is W-shaped.
- no subtitles, speech bubbles, captions, or visual text.
- no BGM.

Save generated prompt suites in the current working directory using a clear date/title filename when working in a repo.
