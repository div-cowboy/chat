---
"@chat-adapter/web": minor
---

Add a `name` option to `createWebAdapter`. The adapter uses it for `adapter.name`, the thread ID prefix, `encodeThreadId`, and `decodeThreadId`. Set it to the key you register the adapter under, so `chat.thread()` resolves its thread IDs and two Web adapters no longer share threads. It defaults to `"web"`, so existing thread IDs don't change. A name that is empty or contains `:` throws a `ValidationError`.
