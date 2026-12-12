![Kwork & Habr](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-parser-freelance-habr-and-kwork.png)

# Freelance alerts in Telegram

Follow Kwork, Habr Freelance or both from one Telegram chat. The script keeps a local SQLite history and sends updates with aiogram.

**Example** — to follow only Kwork, set `USE_FREELANCE=1`. Switch to `3` to include Habr Freelance, or use `0` to pause collection.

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

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-all-py-d0e5.svg" alt="all.py" align="absmiddle">](all.py) contains the collectors, SQLite models and Telegram handlers.

> [!NOTE]
> If one source goes quiet, check whether its listings are still available and the page layout still matches the collector. A quiet chat can also mean the collector stopped receiving listings.

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-project-author-4db5.svg" alt="Project author" align="absmiddle">](https://github.com/exfador)
