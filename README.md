# Telegram Bot - Vercel Deployment

Telegram bot for **Min Al-Sifr Tech** channel, deployed as a serverless webhook on Vercel.

## Features

- `/start` — Welcome message
- Photo/document forwarding to admin

## Setup

1. Set environment variables in Vercel project settings:
   - `BOT_TOKEN` — Your Telegram bot token from [@BotFather](https://t.me/BotFather)
   - `ADMIN_CHAT_ID` — Your Telegram chat ID to receive forwarded messages

2. Deploy to Vercel (connect this repo)

3. Register the webhook with Telegram by visiting:
   ```
   https://<your-vercel-domain>/api/set_webhook
   ```

4. Test the bot by sending `/start` or a photo in Telegram

## Project Structure

```
api/webhook.py   — Serverless webhook handler
vercel.json      — Vercel build and routing config
requirements.txt — Python dependencies
```
