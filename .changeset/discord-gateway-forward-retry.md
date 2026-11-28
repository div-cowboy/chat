---
"@chat-adapter/discord": patch
---

Retry a forwarded Gateway event when the webhook request fails. Discord doesn't resend Gateway events, so a single failed `fetch`, such as an `ECONNRESET` while the webhook function cold starts, used to drop the event and the bot never answered that message. The Gateway listener now tries up to 3 times, waiting 500 ms and then 1.5 s, when `fetch` throws or the webhook returns a 5xx status. A 4xx status isn't retried. Each retry logs `Retrying Gateway event forward` as a warning.

`Error forwarding Gateway event` and `Failed to forward Gateway event` now include `messageId`, `channelId`, and `attempt`. `Error forwarding Gateway event` also includes `errorCode`, the code from the `fetch` error's `cause`, such as `ECONNRESET`.
