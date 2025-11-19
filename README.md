# Telegram TikTok Lite Bot

This project is a Telegram bot built using the aiogram library that simulates a TikTok Lite referral registration flow. The bot guides users through the registration process, validates referral links, and manages user data.

## Project Structure

```
telegram-tiktok-lite-bot
├── bot
│   ├── __init__.py
│   ├── main.py
│   ├── handlers
│   │   ├── __init__.py
│   │   ├── start.py
│   │   ├── referral.py
│   │   └── error.py
│   ├── middlewares
│   │   ├── __init__.py
│   │   └── logging.py
│   ├── services
│   │   ├── __init__.py
│   │   ├── database.py
│   │   └── referral_logic.py
│   ├── utils
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── validators.py
│   └── keyboards
│       ├── __init__.py
│       └── inline.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd telegram-tiktok-lite-bot
   ```

2. Create a virtual environment:
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. Install the required packages:
   ```
   pip install -r requirements.txt
   ```

4. Set up your environment variables in the `.env` file. You will need to provide your Telegram bot token and database connection strings.

## Usage

To run the bot, execute the following command:
```
python bot/main.py
```

## Features

- User registration flow with referral link validation.
- Email verification process.
- User data management and statistics tracking.
- Inline keyboards for user interactions.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for details.