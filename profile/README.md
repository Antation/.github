<p align="center"><img src="banner.png" alt="Antation · Plugin Open Source" width="100%"></p>

<p align="center"><b>English</b> · <a href="https://github.com/Antation/.github/blob/main/profile/README.ko.md">한국어</a></p>

## Open-source plugins for Antation, built by anyone.

**Antation Plugin OSS** is an open-source project where anyone can freely build and submit plugins for [Antation](https://antation.com). Turn your own way of studying (notes, practice questions, flashcards) into a plugin (a Claude skill) and send it in. Plugins merged after review by the Antation team can be installed by anyone.

## Repositories

| Repository | What's inside |
|---|---|
| [med-notes](https://github.com/Antation/med-notes) | Study note skills for medical students. The first skill makes color-coded table notes from past exams and what the professor stressed |

## How to build a plugin

1. Fork the repository you want to add to (for example [med-notes](https://github.com/Antation/med-notes)).
2. Copy the `templates/plugin` folder to `plugins/<plugin-name>/`.
3. Fill it in.
   - `.claude-plugin/plugin.json`: the name and a one-line description
   - `skills/<name>/SKILL.md`: tells Claude what to make and in what order
   - `README.md`: how to use it, with a made-up example
4. Try it yourself: `claude --plugin-dir plugins/<plugin-name>`
5. Open a pull request. If you already have a skill you use, you can drop its folder in as is.

## Review and merge

- **Every PR is reviewed by the Antation team before it is merged.**
- Only merged plugins are added to the install list.
- We check that it's genuinely useful for studying and that it tells Claude clearly what to do. Plugins with scripts, hooks or MCP servers get a closer look.
- We don't merge past exams, lecture slides or transcripts, school or professor names, or someone else's prompt copied without permission.

Each repository's `CONTRIBUTING.md` has the full criteria. Docs are in English with Korean versions alongside, and skills answer in the language you write in.

## Install

```
/plugin marketplace add Antation/med-notes
/plugin install table-notes@med-notes
```
