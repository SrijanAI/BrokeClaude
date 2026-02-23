# Contributing to claude-router

Thanks for your interest in contributing! Here's how to get started.

## Setup

```bash
git clone https://github.com/SrijanAI/BrokeClaude.git
cd claude-router
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## Running Tests

```bash
pytest tests/ -v
```

Tests in `test_analyzer.py` don't require an API key — they test the complexity scoring engine only.

## Adding Keywords

The easiest way to improve routing accuracy is to add keywords in `claude_router/config.py`:

- `TASK_PATTERNS_HIGH` → keywords that signal Opus-level complexity
- `TASK_PATTERNS_MEDIUM` → keywords for Sonnet-level tasks
- `TASK_PATTERNS_LOW` → keywords for Haiku-level tasks

Please add corresponding tests in `tests/test_analyzer.py` for any new keywords.

## Pull Requests

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/my-improvement`)
3. Make your changes and add tests
4. Run `pytest tests/ -v` and ensure all tests pass
5. Submit a PR with a clear description of what you changed and why

## Reporting Issues

Open an issue with:
- What you expected to happen
- What actually happened
- The prompt that was misrouted (if applicable)
- Output of `analyze("your prompt")` showing the scoring breakdown
