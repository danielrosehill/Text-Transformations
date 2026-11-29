# Text Transformations

206 system prompts that turn text, especially dictated or transcribed text, into something else: emails,
meeting minutes, plans, SOPs, documentation, cover letters, structured data (JSON, CSV, YAML, TOML, `.ics`, SQL),
tone shifts, Hebrew, and novelty styles. Agent skills search the index and load one prompt at a time.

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
| humour-and-novelty | 29 |
| publishing-and-social | 20 |
| planning-and-tasks | 19 |
| cleanup-and-editing | 17 |
| structured-data | 17 |
| email-and-correspondence | 16 |
| business-documents | 15 |
| personal-and-journal | 13 |
| ai-prompts | 11 |
| career | 11 |
| tone-and-style | 11 |
| documentation | 10 |
| meetings | 10 |
| language | 7 |

Other tools can read the library directly: it is plain Markdown plus one JSON index.

## Sources

This is the maintained copy. Earlier versions, now frozen:

- Hugging Face dataset [`danielrosehill/Text-Transformation-Prompts-300525`](https://huggingface.co/datasets/danielrosehill/Text-Transformation-Prompts-300525)
  (snapshot 2025-05-29): the direct source of all 206 prompts, vendored unchanged on 2026-11-02.
- GitHub [`danielrosehill/Text-Transformation-Prompt-Library`](https://github.com/danielrosehill/Text-Transformation-Prompt-Library)
  (last pushed 2025-05-30): the authoring repo the dataset was exported from (about 214 prompts as JSON + Markdown;
  the few extras were not carried over).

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

## License

MIT
