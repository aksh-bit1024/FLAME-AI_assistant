# Component tests

This folder contains staged Python prototypes for the FLAME local AI assistant. The stages add functionality incrementally:

| Folder | Stage |
|---|---|
| `test1/` | Direct chat through Lemonade/OpenAI-compatible API |
| `test2/` | Intent classification and model routing |
| `test3/` | Rich terminal UI, SQLite preferences, and short-term context trimming |
| `test4/` | Autonomous tools, persistent JSON memory, model consensus, and sandboxed file/command operations |

Each stage is standalone. Run a stage from its own directory so relative imports and memory paths resolve consistently:

```powershell
cd test4
python main.py
```

The `component_tests/component_tests/` subfolder is a nested mirror/copy of the same test stages. Treat `component_tests/test1` through `component_tests/test4` as the primary copy unless the nested copy is specifically being maintained. It is not a separate application or package.

Data created by test programs is stored in stage-local `data/` or `memory.json` files. Cached Python bytecode in `__pycache__/` directories should not be edited or committed.
