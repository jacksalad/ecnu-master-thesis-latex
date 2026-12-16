# 华东师范大学硕士学位论文模板 · LaTeX

基于 `ctexbook` 和 XeLaTeX 的非官方模板，适用于从空白稿开始写作。中文正文默认小四宋体、25 磅行距。示例保留中英文封面、声明、答辩委员会、双语摘要和目录。PDF 第 10 页用一页正文展示三级标题、公式、三线表、双语图题和文献引用。[查看示例 PDF](main.pdf)

## 编译第一份 PDF

在本目录打开终端，使用含中文支持、`unicode-math` 和 `gbt7714` 的 TeX Live 或 MiKTeX。Windows 上已使用 TeX Live 2025 验证。执行以下命令，`latexmk` 会调用 XeLaTeX 和 BibTeX，直至目录和引用稳定。

```sh
latexmk -xelatex main.tex
```

输出为 `main.pdf`。没有 `latexmk` 时，依次执行 `xelatex main.tex`、`bibtex main`、`xelatex main.tex`、`xelatex main.tex`。若编辑器使用 pdfLaTeX，请把主文件设为 `main.tex`、编译引擎设为 XeLaTeX。

## 换成自己的论文

| 要改的内容 | 文件和位置 |
| --- | --- |
| 题目、作者、导师、学号、培养单位、年月 | [meta.tex](meta.tex) 中的 `\ECNUsetup` 和 `\ECNUsetupEN`。英文题名填在 `titleen`，月份英文填在 `monthname` |
| 委员会、摘要、关键词、致谢 | [main.tex](main.tex) 中对应的命令。摘要中的占位文字用于预览，请按院系要求写足正文 |
| 章节、图表、公式 | [chapters/example.tex](chapters/example.tex)。标题、题注和公式均自动编号 |
| 参考文献 | [refs.bib](refs.bib)。增加条目，在正文写 `\cite{条目键}`，再重新编译 |
| 全局版式 | [ecnuthesis.sty](ecnuthesis.sty)。全文统一的改动集中在这里 |

新增章节时，创建 `chapters/method.tex`，从 `\chapter{研究方法}` 开始，在主文件的 `\bibliography{refs}` 前加入 `\input{chapters/method}`。图、表用 `\caption{题名}\label{标签}`，正文用 `\figref{标签}` 或 `\tabref{标签}` 引用。插图清单和附表清单随文中实际出现的图表生成。

### 常用设置

- **公式字体**　在 `meta.tex` 的 `\ECNUsetup` 中设置 `math-font={word}`（默认，Cambria Math）或 `math-font={latex}`（New Computer Modern Math）。也可以直接填写本机可用的 OpenType 数学字体族名，例如 `math-font={DejaVu Math TeX Gyre}`。行内和行间公式会一起切换。找不到指定字体时自动切换到 LaTeX 风格，缺少 New Computer Modern Math 时使用 Latin Modern Math。
- **英文封面**　`titleen` 中的长题名自动换行，每行下划线与该行文字等宽。院系、导师等信息留空时仍保留填写横线。
- **专业学位**　在 `meta.tex` 将 `degtype` 改成 `professional`，在中英文设置中分别填写 `category` 和 `field`。学术学位使用 `academic`。
- **长题目**　在中文 `title` 中用 `|` 指定断行，例如 `title={题目第一行|题目第二行}`。题名首行与“论文题目”共用基线。
- **目录和引文**　默认的 `toc-style={numeric}` 在目录中使用 `1`、`1.1`、`1.1.1`。如需中文章号，选择 `simple`。如需样张中的双编号，选择 `official`。`\ECNUcitestyle{super}` 为上标引文，`inline` 为行内引文。
- **盲审**　`blind=true` 会隐去封面作者、导师和 PDF 作者字段。学号、委员会名单、正文和自引由作者按本次送审要求核对。

## 二次开发

调整字号和行距时，在 `ecnuthesis.sty` 中查找 `\geometry`、`\linespread` 和 `\ctexset`；图表题注由 `\captionsetup` 管理。前置页各自有独立间距。中文封面由 `\makecover` 排版，`\ecnu@cv@*` 控制各行间距，`\ecnu@title@render` 控制题名首行的基线和下划线。

中文封面默认并排显示校徽和书法校名，两者垂直居中。若需换用获准使用的组合图，可将图片保存为 `local-assets/school-mark.pdf`，并在 `meta.tex` 末尾加入以下定义。

```tex
\renewcommand{\ECNUcovermark}{%
  \includegraphics[width=.78\linewidth,height=24mm,keepaspectratio]
    {local-assets/school-mark.pdf}}
```

改动样式后，先用 `latexmk -xelatex main.tex` 编译默认示例，再试一次两行中文题目。检查封面基线、题名下划线、正文第一页的引用，以及图表清单列出的页码。

## 来源与许可

模板代码和使用文档采用 [MIT 许可证](LICENSE)。学位声明依据华东师范大学学位论文样张，正式提交时请核对所在院系当期版本。校徽取自学校的《标志形态ABC》，书法校名矢量图取自 modern-ecnu-thesis。两项学校标识随模板提供给华东师范大学师生排版学位论文。

中文字体会优先选择可用系统字体，缺少相应字体时使用 TeX 发行版的候选字体。仓库没有附带字体文件。
