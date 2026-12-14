# Contributing

Thanks for helping improve X_monitor.

## Setup

```bash
git clone https://github.com/goodge123/X_monitor.git
cd X_monitor
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
```

Fill in `.env` with your own credentials. Never commit `.env` or paste real
tokens into issues, pull requests, or logs.

## Before opening a pull request

- Run a syntax check over the Python sources:

  ```bash
  python -m compileall -q .
  ```

- Keep changes focused: one fix or feature per pull request.
- Describe what changed, why, and how you tested it. If the change affects
  polling, filtering, or Telegram delivery, say which mode you tested
  (`main.py` official API or `rss_monitor.py` RSS).
- Update `README.md` or the docs under `docs/` when behavior or
  configuration changes. Configuration examples must use placeholders only.

## Reporting bugs

Use the bug report issue template and include your Python version, which
entry point you ran, and the relevant log lines with tokens and chat IDs
removed.
