---
"@chat-adapter/slack": patch
---

Keep `•` (U+2022 BULLET) visible in native Slack streams. Slack's native streaming rewrites every `•` in `markdown_text` to `-`, even mid-line and inside inline code, so text such as `Checking •• 1234` showed as `Checking -- 1234`. The adapter now sends `⦁` (U+2981 Z NOTATION SPOT) in its place, which looks almost the same and which Slack renders as written. A `•` that starts a line and is followed by a space is left alone, since it reads as a list item. Fenced code is included. Messages sent with `postMessage`, `editMessage`, and the post-and-edit streaming fallback keep `•` unchanged.
