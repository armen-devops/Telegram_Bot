# 💱 Telegram Exchange Rate Bot

A Telegram bot that shows up-to-date bank exchange rates in Armenia. It scrapes [rate.am](https://rate.am) with Selenium (headless Chrome) and lets you check rates and convert currencies right from the chat.

## 📸 Bot Preview

![Telegram Rate Bot Preview](Telegram_Bot/screenshot/screenshot.jpg)
*(Shows the `/start` menu, live `/rates`, the guided `/convert` flow, and the `/help` menu)*


## ✨ Features

- 📊 Live bank **buy / sell** rates for **USD / EUR / RUR** against **AMD**, with an "Updated" timestamp
- 🖼️ Welcome message with a banner image and quick-access currency buttons (🇺🇸 USD, 🇪🇺 EUR, 🇷🇺 RUR, 🇦🇲 AMD)
- 👆 Tap a currency button to see that currency's buy/sell rate instantly
- 🔄 Guided currency converter: pick *from* → pick *to* → type the amount (supports **USD, EUR, RUR and AMD**)
- 🧮 Conversion result shows the total and the unit rate, e.g. `100.00 USD = 92.56 EUR` and `1 USD = 0.93 EUR`
- 🧹 `/clear` command to wipe the chat history
- ⚡ Results cached for 120 seconds, so repeated requests are instant and rate.am isn't overloaded
- 🕶️ Headless Chrome, with no browser window popping up
- 📋 Command menu built into Telegram

## 🤖 Commands

| Command    | Description                                                  |
|------------|--------------------------------------------------------------|
| `/start`   | Start the bot, see the welcome banner and currency buttons   |
| `/rates`   | Show current bank buy/sell rates for USD, EUR and RUR        |
| `/convert` | Convert from one currency to another (e.g. `$ ➜ €`)          |
| `/clear`   | Clear the chat                                               |
| `/help`    | List all available commands                                  |

## 💬 How It Works

**Checking rates**

1. Send `/rates` to get USD, EUR and RUR buy/sell rates in one message.
2. Or send `/start` and tap a currency button (USD, EUR, RUR, AMD) to see a single rate.

**Converting currency**

1. Send `/convert`. The bot asks: *Convert from which currency?*
2. Tap the source currency (e.g. `$ USD`).
3. The bot shows `$ ➜ ?` and asks: *Convert to which currency?* Tap the target (e.g. `€ EUR`).
4. The bot asks: *How much do you want to convert?* Type the amount (e.g. `100`).
5. You get the result:

```
$ USD ➜ € EUR
100.00 USD = 92.56 EUR
─────────────
1 USD = 0.93 EUR
🕒 Updated 13:31
```

## 🗂️ Project Structure

```
Telegram_Bot/
├── Bot_folder/        # Bot source code (handlers, scraper)
├── Photo/             # Images used by the bot (welcome banner)
├── .vscode/           # Editor settings
├── .env               # Secrets (bot token)
├── .gitignore
├── requirements.txt   # Python dependencies
└── README.md
```

## 🚀 Getting Started

### 1. Prerequisites

- Python 3.10+
- Google Chrome installed
- A bot token from [@BotFather](https://t.me/BotFather)

### 2. Clone and set up the environment

```bash
git clone <repo-url>
cd Telegram_Bot

python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### 3. Configure the bot token

Create a `.env` file in the project root:

```env
BOT_TOKEN=your_telegram_bot_token_here
```

> ⚠️ Never commit `.env`. It is already listed in `.gitignore`.

### 4. Run

```bash
python Bot_folder/tbot.py
```

Then open your bot in Telegram and send `/start`.

## 🧰 Tech Stack

- [pyTelegramBotAPI (telebot)](https://github.com/eternnoir/pyTelegramBotAPI)
- [Selenium](https://www.selenium.dev/) + headless Chrome
- [python-dotenv](https://pypi.org/project/python-dotenv/)

## 🛠️ Troubleshooting

- **Chrome window appears / driver errors:** make sure Chrome is up to date and the bot is started with the headless options enabled.
- **Rates are empty:** rate.am may have changed its page layout, so the scraper selectors may need updating.
- **Bot doesn't respond:** check that `BOT_TOKEN` in `.env` is correct and the venv is activated.
- **Converter shows stale numbers:** rates are cached for 120 seconds, so wait a moment and try again.

## 📄 License

This project is for personal and educational use.