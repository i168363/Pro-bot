# Pro Bot 🤖

A feature-rich Discord bot for RP servers with ticket system, giveaways, and games.

## Features

- 🎫 **Ticket System** - User-friendly support ticket management
- 🎁 **Giveaway System** - Easy giveaway creation and management
- 🎮 **Game Commands** - Fun games for server members
- ⚙️ **Configuration** - Easy bot customization

## Requirements

- Python 3.8+
- discord.py library

## Installation

1. Clone this repository
   ```bash
   git clone https://github.com/i168363/pro-bot.git
   cd pro-bot
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file with your Discord bot token:
   ```
   DISCORD_TOKEN=your_bot_token_here
   DISCORD_PREFIX=!
   ```

4. Run the bot:
   ```bash
   python main.py
   ```

## Commands

### Ticket System
- `!ticket create` - Create a support ticket
- `!ticket close` - Close a ticket

### Giveaways
- `!giveaway start [prize] [duration]` - Start a new giveaway
- `!giveaway end [giveaway_id]` - End a giveaway

### Games
- `!coinflip` - Flip a coin
- `!roulette` - Russian roulette game
- `!8ball [question]` - Ask the magic 8 ball

## Project Structure

```
pro-bot/
├── main.py              # Bot entry point
├── requirements.txt     # Python dependencies
├── .env.example         # Environment variables template
├── config/
│   └── config.py        # Configuration file
├── cogs/
│   ├── tickets.py       # Ticket system cog
│   ├── giveaways.py     # Giveaway system cog
│   └── games.py         # Game commands cog
└── utils/
    └── helpers.py       # Utility functions
```

## Contributing

Feel free to fork and submit pull requests!

## License

MIT License
