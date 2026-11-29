---
name: complementary-plugins
description: List and install the plugins that complement text-transformations, such as transcription-pipeline for turning recordings into text. Use on "what goes with this plugin", "related plugins".
---

# Complementary plugins

Plugins that hand text to `text-transformations` or transform text in their own way.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `transcription-pipeline` | `danielrosehill` | Recordings to clean transcripts (collect, preprocess, transcribe, clean, label speakers), then reshapes them with this library | https://github.com/danielrosehill/Transcription-Pipeline |
| `novelty-text-editor` | `danielrosehill` | Deliberately ridiculous rewrites (Shakespearean, chaos-case, over-salesy) and length transforms | https://github.com/danielrosehill/Claude-Novelty-Text-Editor-Plugin |
| `data-transformations` | `danielrosehill` | Sibling plugin for data: conversion between formats, extraction and generation prompts (in development) | https://github.com/danielrosehill/Data-Transformations |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install transcription-pipeline@danielrosehill
   claude plugins install novelty-text-editor@danielrosehill
   claude plugins install data-transformations@danielrosehill   # once published
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- transcription-pipeline turns a voice note into clean text; text-transformations turns that text into an
  email, minutes, a plan or structured data. Its `reshape-transcript` skill reads this library.
- data-transformations covers data conversion, extraction and generation (CSV, JSON, YAML, tables); this plugin keeps the prose-to-document prompts and the few prompts that output a structured format from text.
- novelty-text-editor covers a handful of comic styles as dedicated skills; this library has 38 humour and novelty prompts among its 275.
