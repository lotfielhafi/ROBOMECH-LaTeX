# AGENTS.md

Instructions for AI agents working on this LaTeX template, which `README.md` describes.

## 🌐 Project Overview

This public repository holds the template of ROBOMECH 2017, the Robotics and Mechatronics Conference of the Japan Society of Mechanical Engineers, changed as little as possible to compile without pLaTeX.

- `template_robomech_utf8.tex`: The example paper, whose text is the formatting guide of the conference.
- `robomech.sty`: The style of the conference.
- `fig1.eps`: The example figure.

## 🛡️ Template Rules

- Keep every change to `robomech.sty` as small as possible, since the layout has to match the official template.
- Keep the text of the example paper as the conference wrote it, since it states the format that a submission follows.
- Keep the compatibility with LuaLaTeX and Overleaf, and never bring back a dependency on pLaTeX.
- Update the English and the Japanese part of `README.md` together, with the Japanese in plain polite です and ます.

## 🧪 Checking Commands

- Compile the template with `latexmk -lualatex -outdir=/tmp/robomech template_robomech_utf8.tex`, which has to give two pages.
- Delete `fig1-eps-converted-to.pdf` afterwards, which the compilation writes beside the sources.
- Compare the pages before and after a change to `robomech.sty`, since a layout can break without an error.

## 🤝 Working Rules

- Ask the owner before every `git add`, `git commit`, `git push`, `git merge`, `git rebase`, `git reset`, and branch deletion, and show the diff first.
- Treat a permission as given for one change only, and leave every other change in the working tree for the owner to review.
- Match the commit messages of the history, which are one imperative sentence that opens with a capital and has no type prefix, such as `Fix Japanese dimension units`.
- Close a commit written by an agent with `Co-authored-by: <agent and model> <noreply address>` after a blank line, while the owner stays the author.
- Never delete `main` or `dev`, the two permanent and protected branches.
- Work on `dev`, the principal working branch, and start a branch from the latest `dev` of the remote only for unattended work or when the owner asks for one, named `<type>/<description>` with a description that opens with an imperative verb, such as `fix/update-readme-links`.
- Never push to `main` directly, since `main` is the default branch, holds the published template, and receives `dev` only when the owner asks.
- Never put a secret, such as a token, a password, or an API key, in a tracked file, a commit message, or a log.
- Change only what was asked, match the style of the file, and never reformat a line that the change does not touch.
- Keep every working file, such as a script, a download, a log, or a draft, in the folder `_tmp/` at the root of the repository, which Git ignores, and never in `/tmp`, in another folder outside the repository, or in the scratch folder that an agent proposes, since a restart of the computer can erase them.
- Empty `_tmp/` once its content has served, and move out first whatever is worth keeping.
- Write documentation and comments in US English, with one sentence per line, code in backticks, and no em dash, en dash, or semicolon in prose.
- Keep `README.md` true to what the repository holds today, and say plainly what was not checked.
