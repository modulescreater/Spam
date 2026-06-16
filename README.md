# Hikka Spammer Module

**Author:** Levi  
**Date:** 2026

## Description
A module for the Hikka Telegram userbot that provides mass messaging and spam automation capabilities. Designed for high-throughput message distribution within Telegram chats.

## Key Features
- **Mass messaging:** Send messages to multiple chats or users simultaneously
- **Rate limiting:** Built-in delay controls to avoid Telegram's flood detection
- **Dynamic content:** Randomizable message templates with placeholders
- **Multi-account support:** Works with multiple Hikka instances

## Requirements
- Hikka userbot installed
- Telegram API credentials (api_id and api_hash)
- Python 3.8+

## Example Usage
```python
from hikka_spammer import Spammer

spammer = Spammer()
spammer.send_to_chat("chat_id", "Hello, world!")
spammer.broadcast(["chat1", "chat2"], "Mass message")
