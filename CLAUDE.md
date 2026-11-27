# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A personal **Obsidian vault** of study notes, written in English. It is not a software project: there is no build, lint or test step. The "code" is Markdown that Obsidian renders. Most of it is technical notes (DevOps, system design, languages, AI/Claude, design patterns and more), plus book notes and notes on learning methods.

Version control runs through the **obsidian-git** plugin. Commits are created as `vault backup: YYYY-MM-DD HH:mm:ss`. Follow that format if asked to commit.

## Structure and navigation

- `map.md` is the root. It links to the three top-level areas: `technical/`, `books/`, `how-to-list/`.
- **Folder notes / hubs:** a folder usually holds a note with the same name (e.g. `technical/devops/devops.md`, `books/books.md`). It is a bullet list of links to the child notes or sub-hubs. When you add a note, link it from the hub of its folder. Some hubs are named differently (`agile-map`, `database-map`, `design-patterns`). Check the parent hub's existing links before assuming the name.
- `image/` is the single flat attachment folder (Obsidian `attachmentFolderPath`). Pasted screenshots are named `pasted-image-YYYYMMDDHHmmss.png` or `Pasted image YYYYMMDDHHmmss.png`.
- `Excalidraw/` holds Excalidraw drawings (`*.excalidraw.md`). Its name is set in the Excalidraw plugin config, so don't rename it. PNG exports live in `image/` as `*.excalidraw.png`.
- `.obsidian/` config is tracked, except plugins, themes and workspace files (see `.gitignore`). Don't edit it unless asked. The exception is renames: `.obsidian/plugins/obsidian-icon-folder/data.json` and `.obsidian/image-converter-image-alignments.json` are keyed by folder/note path and must follow renames.

## Note conventions

- **All note and folder names are kebab-case** (lowercase, `-` between words, `&` → `and`), e.g. `technical/devops/aws/dva-c02/identity-and-access-management-iam.md`. Name new notes and folders the same way.
- No YAML frontmatter. A note starts with `# Title`, then `##`/`###` sections. Many concept notes open with `## Definition`.
- The body is terse nested bullet points, with **bold** for key terms and definitions. Tables and fenced code blocks are common (YAML for k8s/Kyverno/etc.).
- **Links:** mostly wikilinks by basename with a readable alias: `[[hash-table|Hash table]]`. Use the full vault path when the basename is ambiguous (several notes share names such as `architecture`, `network`, `kubernetes`), e.g. `[[technical/devops/kubernetes/kubernetes|kubernetes]]`. Markdown links `[text](file.md)` also appear (`useMarkdownLinks` is on).
- **Placeholders are intentional:** links to notes that don't exist yet (e.g. the pattern list in `design-pattern/behavior/behavioral.md`, `[[hash-function|Hash function]]`) and empty notes (e.g. `avl-tree.md`) are notes the user plans to write. Don't flag them as broken, and don't remove or fill them.
- **Images:** embed with an absolute vault path and URL-encoded spaces: `![](/image/Pasted%20image%2020260928200318.png)`. Optional alt text and size use `![Alt|400x300](file.png)`.
- **Callouts:** both the Admonition plugin (```` ```ad-note ````, `ad-warning`, `ad-example`, `ad-danger`, `ad-important`) and native callouts (`> [!check]`, `> [!info]`, `> [!warning]`) are used.
- `strictLineBreaks` is on: a single newline does not break a line in reading view. Use list items or blank lines.

## Editing caveats

- **Don't guess when reviewing or correcting notes.** Change a technical claim only after reading the actual line and when the correction is certain. List anything unverified or time-sensitive (deprecations, renamed services, new limits) for the user instead of editing it.
- Obsidian's `alwaysUpdateLinks` fixes links only when files are renamed or moved **inside Obsidian**. If you rename or move a note from the shell, update every `[[old-name…`, `(old-name.md` and `old%20name` reference, including hub notes and `.canvas` files.
- macOS is case-insensitive, so for case-only renames, git keeps the old case unless the index is rebuilt (`git rm -r --cached -q . && git add -A`).
- `technical/ai/claude/claude-code/claude.md.md` has a doubled extension and `untitled.md` at the root is empty. Leave them unless asked.
