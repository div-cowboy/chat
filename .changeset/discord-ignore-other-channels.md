---
"@chat-adapter/discord": minor
---

Add an `ignoreOtherChannels` option to the Discord adapter. When it's `true`, the adapter drops guild messages whose channel, or whose thread's parent channel, isn't in `respondToChannelIds`. It drops them before it creates a Discord thread or calls a handler, so a mention in another channel no longer starts a thread there. This applies to forwarded Gateway events, to the Gateway listener in direct mode, and to the forwarder, which stops forwarding those messages to your webhook. DMs, slash commands, and component interactions are not affected. The option defaults to `false`, so existing bots behave as before.
