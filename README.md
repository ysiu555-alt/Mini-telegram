# Mini Feedback Bot

A simple Telegram bot that acts as a private inbox — users send messages, the admin receives them and can reply directly.

## How it works

- Any user who writes to the bot in private gets their message forwarded to the admin.
- The admin replies to a forwarded message, and the reply is sent back to the original user.
- Service messages (joins, pins, video chat events, etc.) are automatically deleted in any chat where the bot is present.

## Setup

1. Clone the repo and install dependencies:

```bash
pip install -r requirements.txt
```

2. Copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

3. Run the bot:

```bash
python bot.py
```

## Environment variables

| Variable    | Description                              |
|-------------|------------------------------------------|
| `BOT_TOKEN` | Telegram bot token from @BotFather       |
| `ADMIN_ID`  | Your Telegram user ID (numeric)          |

## Replying to users

To reply to a user, reply to their forwarded message (or the info line above it) in your chat with the bot. Replying to anything else won't work.
