# CUPT 基本过程——方法与案例分析

这份讲义通过单摆、水波、鸟类起飞等案例，介绍量纲分析和数量级估计。许越戈（Jack Xu） · 西华师范大学 · Beamer · 25 页

**[下载完整工程 ZIP](https://github.com/jackxu-ai/the-first-file/archive/refs/heads/main.zip)**　·　[查看原版 PDF](preview/cupt.pdf)　·　[浏览插图](figures/)

## 编译

1. 下载上面的 ZIP，解压一次。打开含有 `main.tex` 的文件夹，保留旁边的 `figures/` 目录。
2. 在这个文件夹里打开终端，运行以下命令。编译结束后打开 `main.pdf`。

```sh
latexmk -xelatex main.tex
```

如果用 TeX 编辑器，打开 `main.tex`，选择 **XeLaTeX** 并连续编译两次，让目录和侧栏更新。也可以在 Overleaf 上传整个工程 ZIP，选择 `main.tex` 为主文档，编译器设为 **XeLaTeX**。

本地推荐安装完整版 TeX Live 或 MacTeX。精简安装需要 XeLaTeX、Beamer、CTeX、Fandol 字体和 multicol，使用上述命令还需要 latexmk。源码采用 UTF-8，中文字体随 TeX 发行版提供，无需安装 Windows 系统字体。

## 文件说明

- [main.tex](main.tex) 是唯一的编译入口。封面日期随编译日期更新。
- [figures/](figures/) 包含全部 5 张插图。新增图片时，使用小写英文文件名，并在源码中写相对路径，例如 `\includegraphics[width=\linewidth]{figures/heisenberg.png}`。文件名大小写须一致。
- [preview/cupt.pdf](preview/cupt.pdf) 是最初上传的 PDF，供直接阅读。重新编译会在根目录生成独立的 `main.pdf`。
- [原始素材包](https://raw.githubusercontent.com/jackxu-ai/the-first-file/014b5755dcaa301d3eab18f05b92cb5fa599de54/2.zip) 保留了旧文件名和未使用的素材。编译本工程无需下载。

## Quick start

[Download the project](https://github.com/jackxu-ai/the-first-file/archive/refs/heads/main.zip), extract it once, and run `latexmk -xelatex main.tex` in the folder containing `main.tex`. Alternatively, run XeLaTeX twice. Keep `figures/` beside the source. The output is `main.pdf`.

