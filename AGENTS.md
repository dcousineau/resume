# AGENTS.md

This file provides guidance to LLM agents like Claude Code when working with code in this repository.

## Build

```bash
mise run build   # pdflatex resume.tex -> resume.pdf
```

Toolchain is managed by [mise](https://mise.jdx.dev/) via `mise.toml` — TinyTeX (providing `pdflatex`/`tlmgr`) and `tex-fmt`. First-time setup is `mise install && mise run setup`; the `setup` task installs the LaTeX packages `resume.tex` needs. `tlmgr` writes into mise's install directory, so `mise run setup` must be re-run after a TinyTeX version bump. No `sudo` anywhere.

If mise is unavailable, the user needs a TeX distribution on `PATH` — point them at `mise.toml`'s `setup` task for the required package list.

Format `.tex`/`.cls` source with `mise run fmt` (`tex-fmt`).

After editing, verify with `pdflatex -interaction=nonstopmode -halt-on-error resume.tex` and check the `Output written ... (N pages...)` line — target keeps the PDF to 2–3 pages.

LaTeX gotcha: bare `~` renders as a non-breaking space. Use `\textasciitilde` for a literal tilde (e.g. `\textasciitilde\$20K`).

## Structure

Single-file LaTeX resume (`resume.tex`) using custom class `resume.cls`.

Key custom commands in `resume.cls`:
- `\employer{name}{url}{dates}{title}{body}` — job entry
- `\project{name}{url}{role}{description}` — project entry
- `\stdtable{...}` — two-column table (used for education)
- `\jobitems` environment — nested bullet list inside employer body
- `\footeremail`, `\footerphone`, `\footerlink` — footer macros

Commented-out sections (`%`) are older roles/sections kept for reference. Uncomment to restore.

## Release

`.github/workflows/release.yml` — manual trigger via GitHub Actions. Builds PDF and attaches as `resume.pdf` to a new release. Optional input: release name (defaults to `Month YYYY`).
