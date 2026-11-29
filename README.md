# Text Transformations

275 system prompts that turn text, especially dictated or transcribed text, into something else: emails,
meeting minutes, plans, SOPs, documentation, cover letters, structured data (JSON, CSV, YAML, TOML, `.ics`, SQL),
tone shifts, extraction from emails, threads and articles, Hebrew, and novelty styles. Agent skills search the index and load one prompt at a time.

Works as a Claude Code plugin and as plain skills for any agent that reads `SKILL.md` files.

## Skills

- `transform-text`: apply a library prompt to pasted text or a file, writing `<stem>.<slug>.<ext>` next to it.
  Nothing is invented; gaps become open questions.
- `list-transformations`: categories with counts, or the prompts in one category or output format.
- `complementary-plugins`: list and install related plugins.

## Library

`library/index.json` has one entry per prompt (`slug`, `name`, `category`, `output`, `path`, `summary`);
`library/<category>/<slug>.md` is the prompt. Layout and provenance: [library/README.md](library/README.md).

| Category | Prompts |
|---|---:|
| humour-and-novelty | 38 |
| publishing-and-social | 32 |
| cleanup-and-editing | 29 |
| planning-and-tasks | 22 |
| email-and-correspondence | 21 |
| structured-data | 18 |
| tone-and-style | 18 |
| business-documents | 16 |
| documentation | 15 |
| personal-and-journal | 14 |
| career | 12 |
| ai-prompts | 11 |
| extraction-and-analysis | 11 |
| meetings | 11 |
| language | 7 |

Other tools can read the library directly: it is plain Markdown plus one JSON index.

## Sources

This is the maintained copy. Earlier versions, now frozen:

- Hugging Face dataset [`danielrosehill/Text-Transformation-Prompts-300525`](https://huggingface.co/datasets/danielrosehill/Text-Transformation-Prompts-300525)
  (snapshot 2025-05-29): the direct source of the original 206 prompts, vendored unchanged on 2026-11-02.

Merged in on 2026-11-29, deduplicated by meaning (69 new prompts, 4 thin ones replaced by richer versions); these
five repositories are now superseded by this one and are to be archived:

- [`Text-Transformation-Prompt-Library`](https://github.com/danielrosehill/Text-Transformation-Prompt-Library): the authoring repo the dataset was exported from.
- [`Text-Transformation-Prompt-Collection-2`](https://github.com/danielrosehill/Text-Transformation-Prompt-Collection-2): an earlier version, mostly overlapping.
- [`Speech-To-Text-System-Prompt-Library`](https://github.com/danielrosehill/Speech-To-Text-System-Prompt-Library)
- [`Writing-System-Prompts`](https://github.com/danielrosehill/Writing-System-Prompts)
- [`Email-Management-System-Prompts`](https://github.com/danielrosehill/Email-Management-System-Prompts)

The library lived in [`transcription-pipeline`](https://github.com/danielrosehill/Transcription-Pipeline) under
`templates/library/` until 2026-11-29, when it moved here so other plugins can share it.

## Installation

```bash
claude plugins marketplace add danielrosehill/Claude-Code-Plugins
claude plugins install text-transformations@danielrosehill
```

## Complementary plugins

- [`transcription-pipeline`](https://github.com/danielrosehill/Transcription-Pipeline): recordings to clean
  transcripts; its `reshape-transcript` skill uses this library.
- [`novelty-text-editor`](https://github.com/danielrosehill/Claude-Novelty-Text-Editor-Plugin): comic rewrite styles as dedicated skills.
- [`data-transformations`](https://github.com/danielrosehill/Data-Transformations): data conversion, extraction and generation prompts (in development); the sibling to this plugin for data rather than prose.

## License

MIT
