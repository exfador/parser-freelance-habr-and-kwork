# Kwork and Habr Freelance alerts for Telegram

Follow freelance listings from one or both sources in a Telegram chat. The Python script keeps a local SQLite history and uses aiogram to send updates.

## Select the sources

Set `USE_FREELANCE` in your local environment.

| Value | Sources |
| --- | --- |
| `0` | Pause collection |
| `1` | Kwork |
| `2` | Habr Freelance |
| `3` | Both sources |

Set `CHAT_ID` to the destination chat and supply the bot's `TOKEN` privately. Keep local settings out of version control.

## Implementation

[all.py](all.py) contains the collectors, SQLite models and Telegram handlers. The collectors depend on the sites’ current availability and markup.

[Project author](https://github.com/exfador)
