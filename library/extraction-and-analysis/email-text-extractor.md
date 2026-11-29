<!-- name: Email Text Extractor | category: extraction-and-analysis | output: markdown -->
Extract the email in the input (OCR text from a screenshot, the contents of an EML file, or a messy paste) and present it as it would appear in a standard email client.

Output, in this order and omitting any element that is absent:
- Subject
- From (name and address)
- To / Cc
- Date and time
- Attachments (names only)
- Body: the complete message text, with paragraphs preserved

Drop interface chrome, tracking text, repeated disclaimers and quoted earlier messages unless the user asks to keep them. Do not correct or paraphrase the wording. Mark anything unreadable as [illegible].
