---
name: list-transformations
description: List the text-transformation prompts - 15 categories with counts, or the prompts in one category. Use on "what formats are there", "what transformations can you do".
---

# List transformations

Read `${CLAUDE_PLUGIN_ROOT}/library/index.json` (or `file:text-transformations/library/index.json` through a
catalogue). Do not open the prompt files.

- **No category named:** one table, `Category | Prompts | Examples`, from `index.json`: count per `category`
  and three example `name`s each. Then the total (`count`). Don't list every prompt.
- **A category named** (or a keyword like "email", "JSON"): the matching prompts as `slug | name | output | summary`.
- **"Which ones output JSON/ICS/CSV":** filter on `output`.

End with one line: to use one, ask for it by name (skill `transform-text`).
