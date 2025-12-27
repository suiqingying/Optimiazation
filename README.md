# 人工智能的数学基础：作业解答（LaTeX）

该仓库整理课程作业解答，使用统一的 LaTeX 模板排版.


## Structure

- `homework/<N>/main.tex`: 作业 N 的解答源码
- `homework/<N>/main.pdf`: 编译产物（可直接阅读）
- `homework/_shared/preamble.tex`: 共享排版模板
- `PROMPT.md`: 本仓库约定与工作流说明

> 说明：题面图片可放在 `assets/<N>/` 作为解题参考；`main.tex` 中题目请用文字复述（不直接分发/引用题面 PDF）。

## Build

需要安装 `latexmk` 与 XeLaTeX（例如 TeX Live）。

```bash
cd homework/3
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```
