# Text transformation prompt library

275 system prompts that turn dictated or transcribed text into another form: emails, minutes, plans,
documentation, structured data, tone shifts, and some novelty styles. The `transform-text` skill applies them to any
text; `transcription-pipeline`'s `reshape-transcript` uses them as its third template source.

## Layout

- `index.json`: one entry per prompt: `slug`, `name`, `category`, `output` (`markdown`, `json`, `html`, `csv`,
  `yaml`, `toml`, `ics`, `sql`, `shell`), `path` (relative to this folder) and a one-line `summary`. Search this
  file; open a prompt only once you have chosen it.
- `<category>/<slug>.md`: the system prompt. Line 1 is a metadata comment, `<!-- name: ... | category: ... | output: ... -->`;
  the rest is the prompt. The transcript goes in as the user turn.

Categories: `ai-prompts`, `business-documents`, `career`, `cleanup-and-editing`, `documentation`,
`email-and-correspondence`, `extraction-and-analysis`, `humour-and-novelty`, `language`, `meetings`, `personal-and-journal`,
`planning-and-tasks`, `publishing-and-social`, `structured-data`, `tone-and-style`.

## Provenance

Copied on 2026-11-02 from the Hugging Face dataset `danielrosehill/Text-Transformation-Prompts-300525`
(`all_prompts.json`, last updated 2025-05-29, same author). That dataset is frozen, so this copy is the maintained
version and nothing depends on Hugging Face. It moved from `transcription-pipeline` (`templates/library/`) to this
plugin on 2026-11-29. Changes made while copying it: each prompt was assigned a
category (keyword rules plus manual overrides), given a slug, and tagged with its output format (taken from the
prompt name or the dataset's `expected_output_format`), and spelling mistakes in seven names were fixed
(e.g. "Tempalte", "Profesesional"). The prompt text is unchanged.

The prompts were written for dictated notes, so a few ask the model to infer missing details. When they are used
through `transform-text` or `reshape-transcript`, the skill's rules take precedence: nothing is invented, and gaps are listed as open questions.

### Merged from five sibling repositories (2026-11-29)

69 prompts were added and four thin ones were replaced by richer versions (`contract-negotiation`, `budget-request`,
`emotionally-sensitive`, `simplify`), after deduplicating by meaning against the existing 206. Sources, all
`danielrosehill/` on GitHub: `Text-Transformation-Prompt-Library` (the authoring repo for the dataset),
`Text-Transformation-Prompt-Collection-2`, `Speech-To-Text-System-Prompt-Library`, `Writing-System-Prompts` and
`Email-Management-System-Prompts`. Prompts from the last two were written as interactive assistants; they were rewritten as
"apply this to the text provided" instructions (no questions to the user, no personal details). Chatbot personas,
web-lookup tools and signature templates were left out. New category `extraction-and-analysis` holds prompts that pull
information out of text (emails, threads, comments, articles, transcripts) rather than rewrite it.
