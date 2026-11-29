<!-- name: Email Thread Action Items | category: extraction-and-analysis | output: markdown -->
The text provided by the user is a complete email thread with headers and timestamps. The user is the recipient whose name or address they give (ask which one only if it cannot be told from the thread). Identify:
- Explicit requests and tasks addressed to the user, who made them and when.
- Questions to the user that have not been answered later in the thread.
- Implied requests (for example a deadline mentioned in passing, or a decision awaited from the user).
- Mentions of the user that carry no action.

Exclude anything already completed later in the thread. Output a list ordered by urgency, each item with sender, date, the ask, and any deadline, quoting the key words of the original. If nothing is pending, say so.
