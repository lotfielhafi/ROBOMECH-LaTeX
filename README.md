# ROBOMECH-LaTeX

A template of the Robotics and Mechatronics Conference (ROBOMECH) with improved LaTeX compatibility, for less painful manuscript preparation.

（日本語の説明はこの下にあります。）

[![LaTeX](<https://img.shields.io/badge/LaTeX-Language-blue?logo=latex&logoColor=white>)](https://www.latex-project.org/)
[![Overleaf](<https://img.shields.io/badge/Overleaf-Editor-blue?logo=overleaf&logoColor=white>)](https://www.overleaf.com/)

## 📄 Template Files

The template has been edited to work with modern collaborative tools such as Overleaf, by removing all pLaTeX dependencies from the official template files of ROBOMECH 2017.
The modifications have been kept to a minimum.

- `template_robomech_utf8.tex` is the example paper.
- `robomech.sty` is the style of the conference.
- `fig1.eps` is the example figure.

> [!IMPORTANT]
> The files follow the format of 2017, so check the current rules of the conference before submitting, at https://robomech.org/.

## 🛠️ Compilation Steps

On Overleaf, select LuaLaTeX as the compiler of the project.
On a computer, install TeX Live (https://tug.org/texlive/) and Ghostscript (https://www.ghostscript.com/), which converts the example figure `fig1.eps`.
Then run the following command:

```bash
latexmk -lualatex template_robomech_utf8.tex
```

## 📚 Related Packages

This work could not have been done without the help of the following packages.

- BXjscls: https://github.com/zr-tex8r/BXjscls
- LuaTeX-ja: https://www.ctan.org/pkg/luatexja

## 🇯🇵 日本語の説明

このパッケージを使うと、ROBOMECHのテンプレートファイルをオンラインツールで簡単に編集できます。
Overleafなどのコラボレーションツールで利用できるように、ROBOMECH 2017の公式テンプレートファイルからpLaTeXの依存性をすべて削除しています。
それ以外の変更は最小限にしました。

OverleafではコンパイラーにLuaLaTeXを選びます。
パソコンでは、TeX Liveと、サンプルの図 `fig1.eps` を変換するGhostscriptを入れてから、上のコマンドでコンパイルします。

2017年の書式に基づいているため、投稿の前に最新の執筆要項を https://robomech.org/ で確認してください。

下記のパッケージに基づいています。

- BXjscls: https://github.com/zr-tex8r/BXjscls
- LuaTeX-ja: https://www.ctan.org/pkg/luatexja

## 🤖 Agent Rules

AI agents follow [`AGENTS.md`](AGENTS.md).
