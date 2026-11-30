# Test 3: Rich terminal UI and memory

Test 3 combines routing, persistent preferences, short-term chat context, and Rich terminal rendering.

## Files

- `main.py`: Rich console UI, commands, model routing, and conversation loop.
- `core/llm_client.py`: OpenAI-compatible chat client.
- `core/router.py`: intent classification.
- `core/memory.py`: SQLite preference storage and context-window trimming.
- `data/`: SQLite database directory.

## Features

- `/clear` clears the displayed session and conversation history.
- `/memory` prints the stored `user_name`.
- `/help` displays commands.
- Entering text containing `my name is` stores the first following word as `user_name`.
- Chat history is trimmed to a system prompt plus the latest messages.
- Responses are rendered as Markdown inside Rich panels.
