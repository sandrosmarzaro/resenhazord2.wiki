## 🚀 Run

### Configure the environment

Copy the template and fill in what you need. The comments in `.env.example` describe every
variable.

```bash
cp .env.example .env
```

Discord and Telegram start only when their tokens are set, so leave them empty to run the bot on
WhatsApp alone.

| Area | Variables |
|---|---|
| Storage | `MONGODB_URI`, `MONGODB_DB_NAME`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` |
| WhatsApp | `RESENHAZORD2_JID` (the bot's number), `RESENHA_JID` (the home group) |
| Discord | `DISCORD_TOKEN`, `DISCORD_SERVER_GUILD_ID` |
| Telegram | `TELEGRAM_TOKEN`, `TELEGRAM_BOT_USERNAME` |
| LLM agent | `MISTRAL_API_KEY`, `GROQ_API_KEY`, `GOOGLE_AI_STUDIO_TOKEN` (tried in that order) |
| Optional | API keys for individual commands, `SENTRY_DSN`, `OTEL_*` for telemetry |

Compose points the bot and the gateway at its own RabbitMQ and Postgres containers, so
`RABBITMQ_URL` and `DATABASE_URL` in `.env` only matter when you run the core outside Compose.

### Start the stack

```bash
docker compose up -d --build
```

This starts four containers. `whatsapp` is the Baileys gateway, `bot` is the Python core,
`rabbitmq` is the broker between them and `postgres` holds the per-group configuration. The core
applies the database migrations on startup, so there is no manual migration step.

The bot is ready once its healthcheck passes.

```bash
docker inspect -f '{{.State.Health.Status}}' bot
docker compose logs -f whatsapp bot
```

### Pair WhatsApp

On the first start the gateway has no session and logs a pairing code under the `qr_received`
event. Copy the `qr` string from the newest one into `qr.txt` and render it in the terminal.

```bash
docker compose logs whatsapp | grep qr_received | tail -1
uvx --from qrcode python -c "
import qrcode
qr = qrcode.QRCode(border=2)
qr.add_data(open('qr.txt').read().strip())
qr.make(); qr.print_ascii(invert=True)"
```

Scan it from the bot's phone under WhatsApp, Settings, Linked devices, Link a device. The session
is stored in MongoDB, so later starts reconnect without a new code.

A WhatsApp session belongs to one gateway at a time. Stop any other gateway that uses the same
session, production included, before starting a local one, or both will keep kicking each other
off. Scanning many codes in a few minutes also makes WhatsApp refuse new links for a while, so
wait a few minutes and scan a single fresh code if that happens.

### Talk to the bot

Send `,menu` in a WhatsApp chat with the bot, or `/menu` on Discord and Telegram, to see every
command.

### Run the tests and checks

```bash
uv run task test:py
uv run task test:ts
uv run task check:py
uv run task check:ts
```

`uv run task --list` shows every available task.

### Stop the stack

```bash
docker compose down
```
