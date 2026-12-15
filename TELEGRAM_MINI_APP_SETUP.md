# Telegram Mini App setup

The `feature/telegram-mini-app` branch prepares the existing calculator for Telegram and submits Mini App orders to the existing bot backend.

## Required deployment settings

### Vercel (website project)

Add this environment variable for the Production environment:

- `VITE_TELEGRAM_API_URL` = the public base URL of the existing Render bot service, without a trailing slash (for example, `https://your-bot-service.onrender.com`).

Redeploy the website after adding it. This value is public and must contain no secrets.

### Render (existing Telegram bot service)

The backend reads these optional settings:

- `TELEGRAM_MINI_APP_URL` = `https://www.yourcleanhome.org/` (default).
- `MINIAPP_ALLOWED_ORIGINS` = `https://www.yourcleanhome.org,https://yourcleanhome.org` (default).

Keep the existing `BOT_TOKEN`, `OWNER_CHAT_ID`, `GOOGLE_SHEETS_URL`, `GOOGLE_SHEETS_SECRET`, `TELEGRAM_WEBHOOK_SECRET`, and `RENDER_EXTERNAL_URL` variables configured as before. Never place these secrets in Vercel or frontend code.

## How it works

1. The bot's chat menu opens the website as a Telegram Mini App.
2. Telegram's WebApp SDK initializes the app and provides signed `initData`.
3. The bot backend verifies the signature and freshness of `initData` before accepting an order.
4. The backend saves the request through the existing Google Apps Script integration and sends a manager notification with the existing order-status keyboard.
5. The regular website continues using its existing Formspree form when opened outside Telegram.

The Mini App order API currently accepts text details only. The website's photo input is still available for the regular website form; photo transfer from the Mini App needs a separate implementation.

## Test checklist

- Open the bot in Telegram and tap its menu button.
- Confirm the calculator loads and language selection works.
- Submit a low-value test request with a test phone number.
- Confirm the row appears in Google Sheets and the manager receives the order.
- Confirm the manager can still update the order status and use existing commands.
- Try opening the API from an unapproved origin or with missing/invalid Telegram initData; the backend should reject the request.
