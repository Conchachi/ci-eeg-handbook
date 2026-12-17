---
title: Obsidian and GitHub workflow
tags: [handbook, howto]
---

# Obsidian ↔ GitHub workflow

The handbook is a folder of plain markdown files. **GitHub** stores and versions them; **Obsidian** is a comfortable editor and graph viewer for the same files. Neither owns the notes — they are just files in a git repository.

## One-time setup

1. Clone this repository (or use the folder you already have).
2. In Obsidian: **Open folder as vault** → choose the repository folder (`EEG-Handbook`). It contains only notes, so it is fast.
3. In Obsidian **Settings → Files & links**:
   - turn **Use [[Wikilinks]]** *off*;
   - set **New link format** to *Relative path to file*;
   - set **Default location for new attachments** to a folder inside the handbook, e.g. `assets` (create it).
   These three settings make every link a normal markdown link, which GitHub also renders. `[[double-bracket]]` links do **not** work on GitHub.
4. Optional: install the community plugin **Obsidian Git** to commit and push from inside Obsidian. Plain `git` in a terminal works just as well.

## What works in both

| Feature | Obsidian | GitHub |
|---|---|---|
| Relative links `[text](file.md)` | yes | yes |
| Tables, headings, code blocks | yes | yes |
| Callouts `> [!NOTE]`, `[!WARNING]`, `[!TIP]` | yes | yes (same five types: NOTE, TIP, IMPORTANT, WARNING, CAUTION) |
| Mermaid diagrams (` ```mermaid `) | yes | yes |
| Math `$...$` | yes | yes |
| `[[Wikilinks]]`, `![[embeds]]`, `==highlight==` | yes | **no** — avoid |
| Graph view, backlinks, search | yes | no |

## Editing rules

- One idea per note; link to other notes instead of repeating them.
- File names: numbered prefix + short words, no spaces (`24-Step2c-ICA.md`). The number keeps them in reading order.
- When a note quotes a number from the code (threshold, window, filter), name the file or function it came from so the next person can check it.
- Mark guesses **(check)**. Do not present an inference as a fact.
- **Study IDs only.** No names, no dates tied to a person, no screenshots showing identifiers.
- Do not commit `.obsidian/workspace*.json` (it changes every time you open the vault). The repository's `.gitignore` already excludes it.

## Day-to-day

```text
git pull                     # get others' edits first
(edit notes in Obsidian)
git add -A
git commit -m "Handbook: explain <topic>"
git push
```

If two people edited the same note, git will ask you to resolve a conflict. Open the file, keep both changes where they do not overlap, and commit.

## Adding a figure

Save the image inside `assets/`, then link it with a relative path: `![Topographies of an ICA](assets/topographies.png)`. Only add figures with study IDs and no identifying information.
