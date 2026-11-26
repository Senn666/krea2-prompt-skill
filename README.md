# krea2-prompt-skill

给一个简单描述，自动扩写成 Krea2 / 主流文生图模型可用的细致英文提示词，并附中文逐段对照。

**核心文件 `SYSTEM_PROMPT.md` 是平台无关的**：任何 AI 工具粘贴即用，不绑定 WorkBuddy。

## 效果

输入：`粉色Lolita花田椅子`

输出：
- 【中文对照】按主体/妆容/服装/姿态/前景/中景/背景/机位/光线/质感分句列出
- 【English Prompt】单段英文长提示词（150–300 词），可直接粘贴进 Krea2

## 通用用法（任意 AI 工具）

1. 打开 `SYSTEM_PROMPT.md`，复制全文。
2. 粘贴到目标 AI 的「系统提示词 / System Prompt / 自定义指令 / 角色设定」框：
   - ChatGPT：Custom Instructions 或新建 GPT 的 Instructions
   - Claude：Project 的 Custom Instructions
   - 豆包 / DeepSeek / Kimi：新建对话时的系统提示词或角色设定框
   - ZCode：Agent 的 system prompt
3. 在新对话里直接输入描述，例如 `雨夜霓虹街头，撑透明伞的女生`。

无需安装、无需 API、无需其他文件。

## WorkBuddy 用法（可选）

把本仓库整个目录放到用户级 skills 目录：

```bash
git clone https://github.com/Senn666/krea2-prompt-skill.git ~/.workbuddy/skills/krea2-prompt-skill
```

Windows 路径：`C:\Users\SENN\.workbuddy\skills\krea2-prompt-skill\`，重启 WorkBuddy 后生效。之后说 `扩写提示词：粉色Lolita花田椅子` 即可。

`SKILL.md` 只是一层薄包装，指向 `SYSTEM_PROMPT.md`；改提示词行为只改后者。

## 文件结构

```
krea2-prompt-skill/
├── SYSTEM_PROMPT.md        # 核心：自包含系统提示词，任何 AI 工具粘贴即用
├── SKILL.md                # WorkBuddy 薄包装（非 WorkBuddy 用户可忽略）
├── references/
│   ├── STYLE_GUIDE.md      # 八段式规范与高频表达库（深度参考）
│   └── examples.md         # 18 条完整提示词样例（深度参考）
├── README.md
└── LICENSE
```

## 语料说明

提示词风格蒸馏自 `coffmeteor_xhs_prompt.txt`（2677 条 Krea2 风格英文提示词），原始语料未随仓库分发，仅保留蒸馏后的规范与样例。

## 许可证

MIT
