# Test 1: Basic chat

This is the smallest FLAME prototype. It demonstrates connection to a local OpenAI-compatible Lemonade server and an in-process chat-history buffer.

## Files

- `main.py`: terminal loop, system prompt, user input, response display, and chat-history updates.
- `core/llm_client.py`: creates the `openai.OpenAI` client and sends non-streaming chat-completion requests.

## Flow

1. `LLMClient` connects to `http://localhost:13305/v1` with the default model `gemma4-it-e4b-FLM`.
2. `main.py` keeps a system message and appends alternating user/assistant messages.
3. Each prompt is sent as the complete history.
4. The assistant response is printed and appended to the history.

Run:

```powershell
python main.py
```

Enter `exit` or `quit` to stop. Connection failures are converted to readable `[Connection Error]` text.
