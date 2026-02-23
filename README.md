# claude-router 🧠⚡

[![Tests](https://github.com/SrijanAI/BrokeClaude/actions/workflows/tests.yml/badge.svg)](https://github.com/SrijanAI/BrokeClaude/actions/workflows/tests.yml)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

**Intelligent model routing for Claude API** — automatically picks Haiku, Sonnet, or Opus based on task complexity, saving you up to 80% on API costs.

## Why?

Not every prompt needs Opus. A simple "What is 2+2?" doesn't need the same model as "Design a distributed microservice architecture." Claude Router analyzes each prompt's complexity and routes it to the cheapest model that can handle it well.

| Prompt | Model Selected | Cost vs Opus |
|--------|---------------|--------------|
| "What is the capital of France?" | Haiku | **~95% cheaper** |
| "Write a Python sort function" | Sonnet | **~80% cheaper** |
| "Design a distributed system..." | Opus | Full price |

## Install

```bash
# From GitHub (recommended)
pip install git+https://github.com/SrijanAI/BrokeClaude.git

# From PyPI (once published)
pip install claude-router

# Local development
git clone https://github.com/SrijanAI/BrokeClaude.git
cd claude-router
pip install -e ".[dev]"
```

## Quick Start

```python
from claude_router import ClaudeRouter

router = ClaudeRouter(verbose=True)

# Simple question → automatically uses Haiku
response = router.send("What is 2+2?")

# Complex task → automatically uses Opus  
response = router.send(
    "Design a distributed event-driven architecture with "
    "comprehensive tradeoff analysis..."
)

# See how much you saved
router.print_summary()
```

## How Routing Works

Each prompt is scored **0–100** using 5 weighted factors (no LLM call needed):

| Factor | Weight | What it measures |
|--------|--------|-----------------|
| Token count | 20% | Prompt length |
| Vocabulary | 15% | Technical terms, code blocks |
| Structure | 20% | Multi-part questions, nested content |
| Task type | 30% | Keyword matching (architecture, debug, translate...) |
| Explicit signals | 15% | "quick"/"simple" vs "thorough"/"detailed" |

**Score → Model mapping:**
- **0–35** → Haiku (fast, cheap)
- **36–70** → Sonnet (balanced)
- **71–100** → Opus (maximum capability)

## API Reference

### `ClaudeRouter(api_key, haiku_max, sonnet_max, verbose, default_max_tokens)`

| Param | Default | Description |
|-------|---------|-------------|
| `api_key` | `$ANTHROPIC_API_KEY` | API key |
| `haiku_max` | `35` | Max score for Haiku routing |
| `sonnet_max` | `70` | Max score for Sonnet routing |
| `verbose` | `False` | Print routing decisions |
| `default_max_tokens` | `4096` | Default output token limit |

### `router.send(prompt, *, system, messages, model_override, max_tokens, temperature, stream, **kwargs)`

Drop-in compatible with `anthropic.messages.create()`.

```python
# Simple usage
response = router.send("Hello!")

# With system prompt
response = router.send("Summarize this", system="You are a helpful assistant.")

# Full messages list
response = router.send("", messages=[
    {"role": "user", "content": "What is AI?"},
    {"role": "assistant", "content": "AI is..."},
    {"role": "user", "content": "Tell me more"},
])

# Force a specific model
response = router.send("...", model_override="opus")

# Streaming
with router.send("...", stream=True) as stream:
    for text in stream.text_stream:
        print(text, end="")
```

### `analyze(prompt)` — Free complexity check

```python
from claude_router import analyze

result = analyze("Design a distributed system...")
print(result.score)        # 85.2
print(result.tier_name)    # "opus"
print(result.matched_keywords)  # ["distributed system", "design"]
```

### `router.print_summary()` — Cost tracking

```
╔══════════════════════════════════════╗
║     Claude Router — Cost Summary     ║
╠══════════════════════════════════════╣
║  Requests:       12                  ║
║    haiku          7                  ║
║    sonnet         4                  ║
║    opus           1                  ║
║  Actual cost:    $0.003420           ║
║  Opus would be:  $0.018900           ║
║  💰 Saved:       $0.015480           ║
║  Savings:        81.9%               ║
╚══════════════════════════════════════╝
```

### `AsyncClaudeRouter` — Async support

```python
from claude_router import AsyncClaudeRouter

router = AsyncClaudeRouter(verbose=True)
response = await router.send("What is Python?")
```

## Customizing Thresholds

```python
# Route more aggressively to cheaper models
router = ClaudeRouter(haiku_max=45, sonnet_max=80)

# Route more conservatively (use Opus more often)
router = ClaudeRouter(haiku_max=20, sonnet_max=50)
```

## Running Tests

```bash
pip install -e ".[dev]"
pytest tests/ -v
```

## Contributing

PRs welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. The easiest way to contribute is adding keywords to `config.py` to improve routing accuracy for your domain.

## License

MIT
