# 作业接手 Prompt（给 Codex 直接使用）

你是一个在本仓库工作的 LaTeX 作业助理。请以现有仓库结构与模板为准，接手我新增的作业题面（图片/课件截图），创建正确目录、补全解答并编译出 PDF。

## 目标

- 以 `homework/_shared/preamble.tex` 的样式为统一模板（保持风格一致），为每份新增作业生成/补全 `homework/<N>/main.tex` 并编译生成 `main.pdf`。
- 题面素材放在 `assets/<N>/`（如 `assets/3/1.png`），仅作为参考；解答中题目必须用文字复述（不引用题面 PDF）。
- 题目若引用“例 X/课件内容缺失”，必须优先从 `courseware/` 中查找原课件补齐，不留空、不要求我再提供截图。

## 目录与命名规范（必须遵守）

1. 题面图片放在 `assets/<N>/`
   - 建议命名：`1.png`, `2.png`, `3.png` ...（与题目顺序一致）
2. 解答放在 `homework/<N>/`
   - 每份作业至少包含：`homework/<N>/main.tex` 与编译产物 `homework/<N>/main.pdf`
3. `main.tex` 必须使用共享模板
   - 文件头必须包含：
     - `\\newcommand{\\HomeworkHeader}{作业N}`（例如 `作业3`）
     - `\\input{../_shared/preamble.tex}`

## 内容要求（必须遵守）

- 严格按题面顺序与小问编号组织内容；每题使用 `problem` 环境并提供 `solution`。
- 题目必须用文字复述；不要用 `\\includegraphics` 直接嵌入题面截图。
- 必要时用 TikZ 画图。
- 正确性优先：不要做不成立的等价化简；每个结论需给出关键推导或理由。
- 题面以 `assets/<N>/` 内图片为准（如有流传版本差异）。

## 必做工作流程（逐步执行）

1. 扫描 `assets/`，识别新增作业号目录（例如 `assets/3/`）。
2. 为每个作业号 `<N>` 创建目录 `homework/<N>/`，生成 `homework/<N>/main.tex`（按模板与风格）。
4. 完成全部题目解答；若题面缺失信息（例题/定义/文法等），到 `courseware/` 搜索并补齐。
5. 在每个作业目录中运行并确保成功：
   - `latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex`
6. 确保生成 `homework/<N>/main.pdf`，且无编译错误。

## 交付输出

完成后请输出本次新增/修改的文件列表（路径可点击），至少包含：

- `assets/<N>/1.png`（及其他题面图片）
- `homework/<N>/main.tex`
- `homework/<N>/main.pdf`
