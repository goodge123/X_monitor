# Security Policy

## Reporting a vulnerability

Please do not open a public issue containing real credentials, tokens, or
exploit details that would put other users' bots at risk.

Instead, contact the maintainer through GitHub
([@goodge123](https://github.com/goodge123)) with a description of the
issue, the affected file or entry point (`main.py`, `rss_monitor.py`, or
`callback_handler.py`), and steps to reproduce using placeholder values.

## Handling credentials

- All secrets (Telegram bot token, X bearer token, RSSHub auth token, AI
  API key) belong in a local `.env` file, which is gitignored. Start from
  `.env.example` and replace the placeholders locally.
- If a token was ever committed or shared, treat it as compromised:
  revoke or rotate it with the provider first, then clean up the history.
- Logs and issue reports should have tokens, chat IDs, and auth cookies
  removed before sharing.
