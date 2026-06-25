# Obsidian Productivity + Archiving System

## Overview
This repository provides a simple, Git-friendly system for managing projects, ongoing responsibilities (Areas), and reusable knowledge using Markdown and folders.

### Core concepts
- Projects = time-bound work (live in `10_Projects`)
- Areas = ongoing responsibilities (live in `20_Areas`)
- Resources = reusable knowledge (live in `30_Resources`)
- Archive = completed work (move from Projects → `40_Archive`)

---

## Structure

```
00_Inbox/        Quick capture
10_Projects/     Active work
20_Areas/        Ongoing responsibilities
30_Resources/    Reference material
40_Archive/      Completed work
90_Templates/    Reusable templates
assets/          Files and attachments
```

---

## Naming conventions

Use date-prefixed filenames:

```
YYYY-MM-DD description.md
```

Examples:
- 2026-06-25 kickoff-notes.md
- 2026-06-25 mtg - team sync.md

---

## How to use

### 1. Capture
Drop quick notes into `00_Inbox`

### 2. Organise
- Move into a Project or Area
- Link notes using `[[Wiki Links]]`

### 3. Work in Projects
Each project has its own folder with:
- README.md (hub)
- notes/
- meetings/
- outputs/

### 4. Maintain Areas
Areas track ongoing responsibilities:
- backlog
- priorities
- linked projects

### 5. Archive
When a project completes:

Move:
```
10_Projects/... → 40_Archive/
```

---

## Design principles

- Small, atomic notes
- Date-based ordering
- Link don’t duplicate
- Keep Git diffs small

---

## LLM-friendly guidance

This repository is structured so an AI assistant can:
- find project context via README files
- trace decisions via dated notes
- understand responsibilities via Areas
- follow links between related notes

---

## Next steps

- Adapt folder names if needed
- Add your own templates in `90_Templates`
- Start with one active project
