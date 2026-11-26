# Krea2 提示词风格指南（蒸馏自 2681 条语料）

本指南是把 `coffmeteor_xhs_prompt.txt` 中 2677 条英文提示词（平均约 1400 字符、9–14 句）蒸馏后的写作规范。目标：让任意简单描述扩写成同样密度、同样节奏的英文长提示词。

## 一、整体结构：八段式

每条提示词是一整段英文散文（不分行、不编号、不用项目符号），由 9–14 个句子按固定顺序组成，对应八个信息层：

| 段 | 内容 | 典型句数 | 高频开头 |
|---|---|---|---|
| 1 主体 | 年龄+性别+发色发型+表情，一句话定调 | 1–2 | `A young adult woman ...` / `A young woman ...` / `An adult woman ...` |
| 2 妆容 | 眼线、腮红、唇色、眉毛、配饰细节 | 1 | `She has softly defined eyeliner, ...` |
| 3 服装 | 上衣+下装+鞋袜+材质细节，从上到下 | 1–2 | `She wears a fitted ...` / `Her outfit consists of ...` |
| 4 姿态动作 | 手、腿、身体朝向，与道具互动 | 1–2 | `Her right palm rests against ...` / `She holds ...` |
| 5 空间三层 | 前景→中景→背景，逐层交代 | 3–4 | `In the foreground, ...` / `In the midground, ...` / `Behind her, ...` |
| 6 机位构图 | 视角、画幅、主体位置、留白、引导线 | 1–2 | `Vertical full-body portrait photographed by ...` / `A single ... photographed from ...` |
| 7 光线 | 光源方向、受光面、阴影位置、反射 | 1–2 | `Soft daylight filtered through ...` / `Direct frontal camera flash ...` |
| 8 质感与氛围 | 摄影类型+材质细节+色调情绪收尾 | 1–2 | `Digital portrait photograph with ...` / `Quiet, relaxed everyday ... in ... tones.` |

**关键**：段落之间用句号连接成单一paragraph；信息顺序不可乱。非人像主体（风景/物体/动物/建筑）按同一八段式映射：主体特征→表面细节→结构部件→动态→空间三层→机位→光线→质感氛围。

## 二、常用表达库（按段落）

### 主体（段1）
- 开头：`A young adult woman` (语料中出现 640 次)、`A young woman` (441)、`An adult woman` (127)、`A woman with ...`、`A young man`、`Two young adult women`
- 发型：`long chestnut-brown hair`、`long straight dark hair`、`loosely gathered with side-swept bangs`、`wisps around her cheeks`、`long, loosely waved dark brown hair`、`hair parted slightly off center`
- 表情：`looking directly into the lens with a quiet closed-mouth expression`、`gentle open-lipped smile`、`relaxed closed-mouth expression`、`composed expression`

### 妆容（段2）
`softly defined eyeliner`、`pink blush`、`pale pink lip color`、`muted rose lipstick`、`smooth pale skin`、`fine winged eyeliner`、`softly shaded brows`、`small hoop earrings`、`delicate pendant necklace`

### 服装（段3）
`fitted sleeveless mini dress`、`loose long-sleeved sweater`、`crewneck`、`ribbed cuffs`、`pleated skirt`、`flared hem`、`knee-high stockings`、`chunky lace-up running shoes`、`silk qipao with a high Mandarin collar`
**写法**：从躯干到脚，逐件列材质/颜色/版型/装饰，鞋袜若出画要写 `footwear is outside the frame`。

### 姿态（段4）
`Her right palm rests against her right cheek`、`knees close together`、`holds a ... with both hands`、`leaning forward slightly`、`weight rests casually on one leg`、`one hand tucked into her trouser pocket`

### 空间三层（段5）
- 前景：`In the foreground, ...`（903 次）—— 描述遮挡物、地面、栏杆、花草
- 中景：`In the midground, ...`（720 次）—— 主体所处位置、家具、路面
- 背景：`Behind her, ...`（901 次）/ `In the background, ...`（696 次）—— 建筑、天空、树线、远山
- 每个空间层都要交代具体物件+颜色+材质+相对位置（left/right edge、upper/lower frame）

### 机位构图（段6）
`Vertical full-body portrait photographed by another person from a slightly elevated viewpoint`（1396 处 vertical）、`Horizontal ...`、`Medium shot`、`Close-up portrait`、`A single ... photographed from ...`
包含：画幅方向、景别、拍摄者视角（approximate eye level / slightly above）、主体在画面中的方位（just right of center）、留白（ample negative space overhead）、引导线（diagonals / vertical seams establish depth）、对焦（focus rests on her face）。

### 光线（段7）
`Soft daylight filtered through a bright sky`、`Soft diffuse indoor light falls from the front and upper left`、`Direct frontal camera flash illuminates her face`、`Warm light enters from the upper right`、`Bright sunlight illuminates ... with defined shadows beneath ...`
必须写清：光源方位 → 受光部位 → 阴影位置 → 反射/高光。

### 质感与氛围（段8）
`Digital portrait photograph with softly rendered skin texture, individual hair strands, fine knit ribbing, ...`（natural skin 出现 864 次）
`Quiet, relaxed everyday outfit portrait in warm beige and oak tones.`（Quiet 328 次、Relaxed 833 次）
收尾句式： photography 类型 + 一串材质细节名词 + 情绪色调总结句。

## 三、扩写规则

1. **忠于输入**：用户提到的每个元素（颜色、物品、场景、动作）必须出现在提示词中，不可遗漏或替换。
2. **只补不删**：输入模糊处（如"一个女生"）按语料默认值补全——年轻亚裔成人、自然妆、深色长发、柔和表情；除非用户指定年龄/性别/人种。
3. **密度对标**：输出英文约 150–300 词、9–14 句。短于 150 词视为不合格。
4. **中英对照**：先给中文逐段对照版（按八段式分句，便于用户核对），再给英文完整版；英文版是主输出，须为单一段落无换行。
5. **不限类型**：风景/物体/动物/建筑等按八段式映射扩写，主体段换成对应描述，其余层级（空间、机位、光线、质感）照写，风格保持一致。
6. **不解释**：只输出两份提示词，不加"以下是/说明/注释"等元话语。
7. **每次只给一条**：除非用户明确要求多个变体。

## 四、质量自检清单

输出前逐条核对：
- [ ] 用户描述的所有关键信息都在英文版里
- [ ] 八段式顺序完整（主体→妆容/细节→服装/部件→姿态→空间三层→机位→光线→质感氛围）
- [ ] 英文版为单一段落、150–300 词
- [ ] 中文版按八段式分句对照
- [ ] 有具体的光线方向、阴影位置、材质细节
- [ ] 没有输出任何解释性文字
