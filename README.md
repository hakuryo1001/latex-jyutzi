# latex-jyutzi

Run:

```shell
xelatex main.tex
```

to compile the document.

## Jyutzi lookup (manual registry)

Toneless jyutping-style **keys** map to **numbered variants** via plain TeX `csname` storage — no lists, no parsers, arbitrary TeX in each variant.

### API

- **`\jyutziDefine{key}{n}{tokens}`** — define variant `n` for ASCII slug `key` (e.g. `but`, `gwong`). Indices are whatever you choose (typically `1`, `2`, `3`, …).
- **`\jyutzi{key}{n}`** — expand to that variant. If undefined, you get **`[missing: key/n]`** in bold (easy to grep).

Internal names: `\jyutzi@<key>@<n>`.

### Files

| File | Role |
|------|------|
| `styles/jyutzi-core.tex` | `\jyutzi`, `\jyutziDefine` |
| `styles/jyutzi-dict.tex` | Authoritative registry — append `\jyutziDefine` lines only |

### Load order (critical)

`jyutzi-dict.tex` may call IDC macros (`\ul`, `\honzinudge`, `\honzishrink`, …). Load **IDC before** jyutzi:

```tex
\input{.../latex-ideographic-description-character/styles/idc.tex}
\input{.../latex-jyutzi/styles/jyutzi-core.tex}
\input{.../latex-jyutzi/styles/jyutzi-dict.tex}
```

This repo’s [preamble/main.tex](preamble/main.tex) already inputs `styles/idc.tex`, then `jyutzi-core`, then `jyutzi-dict`.

### Using as a submodule in another book

1. Add submodule `latex-jyutzi` (and your IDC submodule if needed).
2. In the book preamble, use the three `\input` lines above with your real paths (e.g. `submodules/latex-jyutzi/styles/...`).
3. Optionally `\input` a **book-local** `.tex` after `jyutzi-dict.tex` with extra `\jyutziDefine` lines, or fork `jyutzi-dict.tex` in your branch.

### Root shim

[jyutzi.tex](jyutzi.tex) only loads `jyutzi-core` + `jyutzi-dict` (same paths as from document root). You must still load **idc** before `\input{jyutzi.tex}` if the dict references IDC macros.

### Workflow

- Add rows only to `jyutzi-dict.tex` (or a local overlay).
- Diff- and grep-friendly; safe with commas and nested macros in `tokens`.
