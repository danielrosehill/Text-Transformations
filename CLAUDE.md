# Text-Transformations (agent notes)

Public plugin `text-transformations`, repo `danielrosehill/Text-Transformations`, created 2026-11-29 by breaking
`templates/library/` out of `danielrosehill/Transcription-Pipeline` (that plugin's `reshape-transcript` now reads
this library). Listed in the `danielrosehill` marketplace (`danielrosehill/Claude-Code-Plugins`).
Release tier: **small** (tags `v1.0`, `v1.1`...; `plugin.json` keeps semver for the plugin loader).

- `library/`: the prompts and `index.json`. Edit prompts here; the HF dataset and the old GitHub library are frozen.
  Adding or renaming a prompt means updating `index.json` (`count` too) in the same commit.
- Skills reference the library as `${CLAUDE_PLUGIN_ROOT}/library/...`, with `file:text-transformations/library/...`
  as the catalogue fallback. Keep that path stable: other plugins point at it.
- Merged on 2026-11-29 from five repos (Text-Transformation-Prompt-Library, -Collection-2, Speech-To-Text-System-Prompt-Library,
  Writing-System-Prompts, Email-Management-System-Prompts), deduplicated by meaning; provenance in `library/README.md`.
  Rule for additions: one prompt per job (check `index.json` summaries first), written as "apply this to the text provided"
  (no chatbot personas, no questions to the user, no personal details). Counts live in `index.json`, so don't hard-code
  them in skills; README, `library/README.md` and the `plugin.json` description are the only places that quote one.
- Data conversion, extraction and generation prompts belong in the sibling plugin `data-transformations`.
