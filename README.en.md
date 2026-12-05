# humanizar-es

English · [Español](README.md)

An agent skill that rewrites AI-sounding **Spanish** text so it reads like a person wrote it, without changing what it claims. It also has an interface mode that filters visual slop out of mockups, apps and dashboards.

```
/humanizar-es  <paste your text>
```

## Why

Language models write Spanish with an accent of their own. Anyone who has read enough generated text spots it in two lines: "No es solo una herramienta, es una revolución". "Cabe destacar que". Three adjectives where one would do. A gerund tacked onto every paragraph, "contribuyendo así a fortalecer" something nobody defined. Dashes everywhere.

Most tools that fix this were built for English. Their lists cover *delve*, *tapestry* and hyphenated pairs, and miss the habits that belong to Spanish: the gerund of posteriority, calques like "hacer sentido" or "jugar un rol", Title Case headings. They also can't tell an AI tic from a legitimate formal opening like "Junto con saludar".

humanizar-es merges two MIT-licensed projects that each solved half of the problem, translates them and fits them to the language:

- [blader/humanizer](https://github.com/blader/humanizer) for prose: the patterns based on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), with a signal-strength system.
- [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) for interfaces: hard rules, technique only with a written purpose, and a vitality floor so designs don't come out generic.

It is written for human readers. It is not meant to fool AI detectors.

## Install

**Claude Code**

```
/plugin marketplace add alvarozvprofile/humanizar-es
/plugin install humanizar-es@humanizar-es
```

**Claude Code, Codex and other agents** via [skills.sh](https://skills.sh):

```bash
npx skills add alvarozvprofile/humanizar-es --global --agent claude-code
npx skills add alvarozvprofile/humanizar-es --global --agent codex
npx skills add alvarozvprofile/humanizar-es --global --agent '*'
```

Without `--global` it installs into the current project only.

**Claude.ai and Claude Desktop:** download this repository, zip the `skills/humanizar-es` folder and upload it as a skill in settings.

**Other agents:** copy `skills/humanizar-es` into the agent's skills folder.

## Usage

- Type `/humanizar-es` and paste the text, or ask in plain words: "revisa este correo con humanizar-es".
- Give it a file path and it edits prose only. Code, data, frontmatter, links and legal citations stay as they are.
- Add a sample of your writing and it will follow your sentence length, vocabulary and punctuation.
- For a mockup, app or dashboard, interface mode kicks in and adds a PASS/FAIL report.

For pasted text, the output has three parts: the draft, the signals that survived, and the final version.

## What it detects

30 patterns in six groups (27 to 30, added in v1.1: forced metaphors, self-answered rhetorical questions, sentence-opener tics and reassurance kickers, are filed inside their groups so earlier numbers stay stable): staging instead of stating, rhythm by rule, inflation and borrowed authority, formatting by rule, chat and draft leftovers, and writing for the wrong reader. Patterns 1 to 5 and 22 are fixed on a single occurrence; the weak ones only count next to other signals. See the table in the [Spanish README](README.md#qué-detecta) and the full definitions in [`SKILL.md`](skills/humanizar-es/SKILL.md).

## Changes from humanizer

- Examples and the vocabulary watch list are written for Spanish.
- Pattern 10 checks English calques instead of hyphenated pairs.
- Pattern 15 also fixes the gerund of posteriority.
- Pattern 21 checks quotes used for emphasis. Curly and angle quotes are not flagged.
- Formal openings and closings, and legal language, are treated as conventions.
- Adds the interface mode, adapted from anti-slop.

## Credits and license

MIT. See [LICENSE](LICENSE).

- Prose patterns: [blader/humanizer](https://github.com/blader/humanizer) (MIT), based on WikiProject AI Cleanup's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
- Interface mode: [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) (MIT).
