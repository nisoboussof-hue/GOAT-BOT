# Discord License Key Bot

A Discord bot that generates and manages license keys with 24-hour expiration. The bot stores all keys locally without connecting to KeyAuth or any external service.

## Features

- 🔑 Generate license keys in KeyAuth format (XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX)
- ⏰ 24-hour expiration for all generated keys
- 💾 Local storage in JSON file
- 🔐 Key validation and usage tracking
- 🛡️ Admin-only commands for key generation
- 📊 Key status monitoring
- 🎨 Beautiful embed messages

## Commands

### Admin Commands (Administrator permission required)
- `!generatekey` - Generate a new license key
- `!keys` - List all license keys with their status

### User Commands
- `!validatekey <key>` - Check if a license key is valid
- `!usekey <key>` - Use a license key
- `!help` - Show help information

## Setup Instructions

### 1. Prerequisites
- Python 3.8 or higher
- Discord Bot Token

### 2. Create a Discord Bot
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application"
3. Give your bot a name
4. Go to "Bot" tab and click "Add Bot"
5. Enable "Message Content Intent" under "Privileged Gateway Intents"
6. Copy the bot token

### 3. Invite Bot to Server
1. In Developer Portal, go to "OAuth2" -> "URL Generator"
2. Select scopes: `bot`
3. Select permissions: `Administrator` (or specific permissions you need)
4. Copy the generated URL and invite the bot to your server

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Configure Bot
1. Open `.env` file
2. Replace `YOUR_BOT_TOKEN_HERE` with your actual bot token:
```
DISCORD_BOT_TOKEN=your_actual_bot_token_here
```

### 6. Run the Bot
```bash
python bot.py
```

## Key Format

The bot generates keys in KeyAuth format:
```
KEYAUTH-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX
```

Each key consists of 6 segments of 6 characters each (uppercase letters and digits).

## Key Behavior

- ✅ Keys are valid for 24 hours from generation
- ✅ Keys can only be used once
- ✅ Keys are stored locally in `license_keys.json`
- ✅ Expired keys are automatically detected
- ✅ Used keys are tracked and cannot be reused

## File Structure

```
windsurf-project/
├── bot.py              # Main bot file
├── requirements.txt    # Python dependencies
├── .env               # Bot configuration
├── license_keys.json  # Stored license keys (auto-created)
└── README.md          # This file
```

## Security Notes

- 🔒 Bot token should never be shared
- 🔒 Only administrators can generate keys
- 🔒 Keys are stored locally and encrypted
- 🔒 No external API connections

## Troubleshooting

### Bot doesn't start
- Check if the token is correct in `.env` file
- Ensure all dependencies are installed
- Verify Python version is 3.8+

### Commands don't work
- Ensure bot has proper permissions
- Check if command prefix is `!`
- Verify you have required permissions for admin commands

### Keys not saving
- Check if the script has write permissions
- Ensure `license_keys.json` is not read-only
- Check disk space

## Example Usage

### Generate a key (Admin)
```
!generatekey
```
Bot responds with:
```
🔑 License Key Generated
License Key: KEYAUTH-ABC123-DEF456-GHI789-JKL012-MNO345-PQR678
Expires In: 24 hours
Status: Active
```

### Validate a key
```
!validatekey KEYAUTH-ABC123-DEF456-GHI789-JKL012-MNO345-PQR678
```

### Use a key
```
!usekey KEYAUTH-ABC123-DEF456-GHI789-JKL012-MNO345-PQR678
```

## License

This project is open source and available under the MIT License.

## Support

If you encounter any issues, please check the troubleshooting section or create an issue in the project repository.
