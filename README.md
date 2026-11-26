# krea2-prompt-skill

给一个简单描述，自动扩写成 Krea2 / 主流文生图模型可用的细致英文提示词，并附中文逐段对照。

## 效果

输入：`粉色Lolita花田椅子`

输出：
- 【中文对照】按主体/妆容/服装/姿态/前景/中景/背景/机位/光线/质感分句列出
- 【English Prompt】单段英文长提示词（150–300 词），可直接粘贴进 Krea2

## 安装

把本仓库整个目录放到 WorkBuddy 的用户级 skills 目录：

```bash
git clone <your-repo-url> ~/.workbuddy/skills/krea2-prompt-skill
```

Windows 路径：`C:\Users\SENN\.workbuddy\skills\krea2-prompt-skill\`

重启 WorkBuddy 后生效。

## 使用

直接说：

- `扩写提示词：粉色Lolita花田椅子`
- `krea2 提示词：雨夜霓虹街头，撑透明伞的女生`
- `把这个描述写成提示词：一只橘猫坐在窗台上晒太阳`

不限类型——人像、风景、动物、物体、建筑都可以扩写。

## 文件结构

```
krea2-prompt-skill/
├── SKILL.md                    # skill 主文件：触发词、工作流、输出格式
├── references/
│   ├── STYLE_GUIDE.md          # 八段式结构与常用表达库（核心规范）
│   └── examples.md             # 18 条代表性完整提示词样例
├── README.md
└── LICENSE
```

## 语料说明

提示词风格蒸馏自 `coffmeteor_xhs_prompt.txt`（2677 条 Krea2 风格英文提示词），原始语料未随仓库分发，仅保留蒸馏后的规范与样例。

## 许可证

MIT
