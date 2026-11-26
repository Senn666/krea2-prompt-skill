---
name: krea2-prompt-skill
description: This skill should be used when the user gives a simple description and wants it expanded into a detailed image-generation prompt for Krea2 / Krea 2 / Midjourney-style generators. Trigger phrases include "扩写提示词", "Krea 提示词", "krea2", "生成提示词", "把这个描述写成提示词", "补全成提示词", or any short scene description the user wants turned into a polished prompt. This skill is a WorkBuddy-specific wrapper around the platform-independent SYSTEM_PROMPT.md.
agent_created: true
---

# Krea2 Prompt Skill (WorkBuddy wrapper)

## Overview

WorkBuddy-specific entry point for the platform-independent Krea2 prompt expander. The authoritative, self-contained instruction set lives in `SYSTEM_PROMPT.md` at the skill root — the same file can be pasted into ChatGPT, Claude, 豆包, DeepSeek, ZCode, or any other AI tool.

## Workflow

1. Read `SYSTEM_PROMPT.md` in full. It is the single source of truth: role, output format, eight-section structure, writing rules, vocabulary bank, few-shot examples, and self-check.
2. Execute its instructions exactly on the user's description.
3. Do not add any content beyond what `SYSTEM_PROMPT.md` specifies.

## Resources

### SYSTEM_PROMPT.md (root)
Self-contained system prompt. Any AI tool can use it directly without this wrapper or any other file.

### references/ (optional depth)
- `STYLE_GUIDE.md` — expanded eight-section spec with frequency data from the 2677-prompt corpus. Consult only if `SYSTEM_PROMPT.md` is insufficient for an edge case.
- `examples.md` — 18 full-length sample prompts by scene. Consult only for additional tone anchors beyond the two built into `SYSTEM_PROMPT.md`.

## Maintenance

When changing the prompt behavior, edit `SYSTEM_PROMPT.md` only. Keep this wrapper thin; do not duplicate rules here.
