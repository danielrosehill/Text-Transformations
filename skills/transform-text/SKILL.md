---
name: transform-text
description: Transform text or a file with one of 275 library prompts - email, minutes, SOP, cover letter, to-do, JSON/CSV/YAML/.ics, tone shift, extraction, Hebrew, novelty styles. Use on "turn this into X", "rewrite as", "format this as".
---

# Transform text

Apply one prompt from the library to a piece of text: pasted text, a file, a transcript, a note.

## Library

`${CLAUDE_PLUGIN_ROOT}/library/`:

- `index.json`: `{"source", "count", "prompts": [...]}`, one entry per prompt with `slug`, `name`, `category`,
  `output` (`markdown`, `json`, `html`, `csv`, `yaml`, `toml`, `ics`, `sql`, `shell`), `path` (relative to
  `library/`) and a one-line `summary`.
- `<category>/<slug>.md`: the system prompt. Line 1 is a metadata comment; the rest is the prompt.

If the plugin root is not available (skills read through a catalogue rather than installed), read the same
files as `file:text-transformations/library/index.json` and `file:text-transformations/library/<path>`.

## Steps

1. **Input.** Pasted text, or a file path (read it). Note where the output should go: a file next to the
   input by default, `<stem>.<slug>.<ext>`, or inline if the input was pasted.
2. **Pick the prompt.** Search `index.json` for the request (`name`, `summary`, `category`). One clear
   match: use it. Two or three plausible: name them in one line and pick the best unless the choice
   changes the result a lot. Open only the chosen `<category>/<slug>.md`, never the whole library.
3. **Apply it.** Use the prompt body as the system instruction and the input as the text it works on. Do it
   yourself by default; if the caller names an external model or script, hand the prompt and input to it.
4. **Write the output.** Extension follows `output` (`json` -> `.json`, `ics` -> `.ics`, `csv` -> `.csv`,
   `yaml` -> `.yaml`, otherwise `.md`). Never overwrite the input. Structured outputs must parse: check JSON,
   YAML, CSV and `.ics` before reporting.

## Rules

- Never invent content. Everything in the output must trace back to the input. Missing details (dates,
  names, recipients, figures) go in an "Open questions" section or as visible placeholders, not into the text.
- These rules override the library prompt where they conflict: some prompts were written for dictated notes
  and ask the model to infer missing details. Don't.
- Spoken or written order is not document order: put things where they belong in the target format.
- Where the input contradicts itself, keep the later statement and flag the contradiction.
- No prompt fits: write the instruction from the request and use it; say that you did.
- Several transformations of one input are fine; each gets its own file.

## Report

The prompt used (`category/slug`), the output path or the output itself, and any open questions.
