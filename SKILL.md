---
name: krea2-prompt-skill
description: This skill should be used when the user gives a simple description and wants it expanded into a detailed image-generation prompt for Krea2 / Krea 2 / Midjourney-style generators. Trigger phrases include "扩写提示词", "Krea 提示词", "krea2", "生成提示词", "把这个描述写成提示词", "补全成提示词", or any short scene description the user wants turned into a polished prompt. Outputs a Chinese line-by-line version plus a single-paragraph English prompt in a fixed eight-section style distilled from 2677 real prompts.
agent_created: true
---

# Krea2 Prompt Skill

## Overview

Expand any short description into a dense, production-quality English image prompt in the exact style of the bundled Krea2/Xiaohongshu corpus, with a Chinese counterpart for review. The corpus is not loaded wholesale; two distilled reference files capture the pattern.

## When to Use

Use this skill when the user:
- Gives a short phrase (e.g. "粉色Lolita花田椅子", "白色连衣裙", "雨夜霓虹街头") and wants a full prompt.
- Asks to expand, polish, or complete a description into an image-generation prompt.
- Mentions Krea, Krea2, or similar text-to-image generators and wants a ready-to-paste prompt.

Do not use this skill for general writing, translation of existing long prompts, or code tasks.

## Workflow

### Step 1: Load references

Read both files in `references/` before writing:
- `STYLE_GUIDE.md` — the eight-section structure, vocabulary banks, expansion rules, and quality checklist. This is the authoritative spec.
- `examples.md` — 18 full-length sample prompts covering flower fields, mirror selfies, street style, qipao, cafes, night flash, elevators, couples, men, close-ups, palaces, markets, sports, and more. Use as few-shot anchors for tone and density.

### Step 2: Parse the input

Extract every concrete element from the user's description: subject, age/gender, hair, makeup, clothing items and colors, pose, props, foreground/midground/background, scene, time of day, mood. Anything the user explicitly mentioned is mandatory and must appear verbatim in meaning in the output.

For elements the user did not specify, fill defaults from the STYLE_GUIDE vocabulary banks. Only assume young adult human subjects when the input clearly describes a person; otherwise map the eight sections to the actual subject (landscape, object, animal, architecture).

### Step 3: Compose the prompt

Write one English prompt following the eight-section order in STYLE_GUIDE.md:

1. Subject (age, gender, hair, expression)
2. Makeup / surface details
3. Clothing (top to bottom) / object components
4. Pose and action
5. Space in three layers: foreground → midground → background
6. Camera: orientation, shot size, viewpoint, subject placement, negative space, leading lines, focus
7. Lighting: source direction, lit surfaces, shadows, highlights/reflections
8. Texture and mood: photographic style, material details, tonal emotion

Rules:
- Single continuous English paragraph, no line breaks, no numbering, no bullets.
- 150–300 words, 9–14 sentences.
- Concrete nouns and adjectives; avoid vague words like "beautiful", "nice", "very".
- Use the exact high-frequency phrases from the guide where they fit.
- Output exactly two parts: `【中文对照】` with the eight sections as separate lines, then `【English Prompt】` with the single-paragraph English prompt. No other text.

### Step 4: Self-check

Before returning, verify against the checklist in STYLE_GUIDE.md:
- All user-mentioned elements present
- Eight sections in order
- English is one paragraph, 150–300 words
- Chinese is line-by-line by section
- Specific light direction, shadows, and material details included
- No explanatory meta-text

## Examples

Input: `粉色Lolita花田椅子`

Output structure:

```
【中文对照】
主体：一位年轻女性坐在白色花园长椅上，微微侧头，温柔微笑。
妆容/发型：中棕色头发松散扎起，斜刘海，脸颊两侧有碎发；淡眼线、粉色腮红与浅粉唇色。
服装：黑粉配色荷叶边Bonnet系带帽；无袖粉裙，上身花卉蕾丝、黑丝带装饰，宽层裙摆带黑蕾丝与深色薄纱；浅色及膝袜与深色绑带鞋；怀抱米色小兔玩偶。
姿态：双膝并拢、小腿向右倾斜，双手抱兔贴于胸前。
前景：大片虚化的粉白波斯菊花朵与绿色花茎遮挡裙摆与腿部。
中景：白色旧木条长椅横跨狭窄花园木道，四周密集花丛。
背景：花田向远处柔和树线延伸， pale 天空，右上方细电线杆。
机位：竖幅全身坐姿，拍摄者略高视角，主体位于画面下部偏右，上方留白充足；前景虚化营造景深。
光线：柔和日光穿透明亮天空照亮面部与裙装上表面，帽檐、下巴与裙褶下有柔和阴影。
质感氛围：户外数码时尚摄影，发丝分明、皮肤柔和、蕾丝精细；安静甜美的花田写真，粉色与白色为主调。

【English Prompt】
A young adult woman sits on a white garden bench, ... (single paragraph, 200+ words)
```

See `references/examples.md` for 18 complete prompt pairs.

## Resources

### references/
- `STYLE_GUIDE.md` — Authoritative eight-section spec, phrase banks, expansion rules, and self-check list. Read first.
- `examples.md` — 18 full-length sample prompts grouped by scene. Use as tone and density anchors.
