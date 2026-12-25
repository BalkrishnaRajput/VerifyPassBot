# Telegram Rule Verification Bot (Discord-Style) **

A lightweight Telegram bot that mutes new group members on join and requires them to accept group rules via a Telegram Mini App pop-up before unmuting.

---

## 1. Dependencies

- **Python:** 3.9 or higher
- **Library:** `python-telegram-bot` (v20.0+)

Install the required package:
```bash
pip install python-telegram-bot
```

---

## 2. What to Replace in the Code

Open `bot.py` and update these **3 lines** before running:

| Line / Variable | Current Placeholder | Replace With |
| :--- | :--- | :--- |
| **`BOT_TOKEN`** | `"YOUR_BOT_TOKEN_HERE"` | Your bot token from `@BotFather` (e.g., `"123456:ABC-DEF..."`) |
| **`WEBAPP_URL`** | `"https://github.io"` | Your live HTTPS GitHub Pages URL (e.g., `"https://github.io"`) |
| **`verify_url`** *(Line 28)* | `f"https://t.me{bot_username}?start=verify_{chat_id}"` | Fix missing slash: `f"https://t.me{bot_username}?start=verify_{chat_id}"` |

*(Optional)* You can also customize the welcome message (Line 33) and confirmation reply (Line 64) to match your group's language.

---

## 3. Quick Setup Guide

### Step 1: Host `index.html` on GitHub Pages
1. Create a new public repository on GitHub and upload your `index.html` file.
2. Go to **Settings** -> **Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, select `main` (`/(root)`), and click **Save**.
4. Copy the generated HTTPS URL and paste it into `WEBAPP_URL` in `bot.py`.

### Step 2: Configure `@BotFather`
1. Open `@BotFather` on Telegram and create a bot using `/newbot`.
2. Copy the **API Token** and paste it into `BOT_TOKEN` in `bot.py`.
3. Send `/setjoingroups` to `@BotFather` and select **Enable**.

### Step 3: Run the Bot & Add to Group
1. Start the bot in your terminal:
   ```bash
   python bot.py
   ```
2. Add the bot to your Telegram group and promote it to **Admin** with the **Ban Users / Restrict Members** permission enabled.
