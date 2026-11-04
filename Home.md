Welcome to the Resenhazord 2 wiki.

Resenhazord 2 is a chatbot that answers on WhatsApp, Discord and Telegram with one shared set of
commands. A Python core holds all the business logic, and each platform has a thin adapter that
turns its native messages into command calls. These pages walk you through getting it running, and
[CONTRIBUTING.md](https://github.com/sandrosmarzaro/resenhazord2/blob/develop/CONTRIBUTING.md) in
the repository covers contributing to it.

| Page | What it covers |
|---|---|
| [Install](Install) | Tools needed to run the bot and to develop it |
| [Run](Run) | Configuring `.env`, pairing WhatsApp and starting the stack |

Design and operations documents live next to the code, so they change together with it.

- [Architecture](https://github.com/sandrosmarzaro/resenhazord2/blob/develop/docs/architecture.md)
- [Branching and releases](https://github.com/sandrosmarzaro/resenhazord2/blob/develop/docs/git-flow.md)
- [Logging and observability](https://github.com/sandrosmarzaro/resenhazord2/blob/develop/docs/logging.md)
- [Architecture decision records](https://github.com/sandrosmarzaro/resenhazord2/tree/develop/docs/adr)
