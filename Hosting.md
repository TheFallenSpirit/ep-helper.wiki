# Hosting
To host an instance of EPH, first head to the [Discord Developer Portal](https://discord.com/developers/applications)
and create a new app.

Next, you'll need to select a hosting provider. I recommend Railway for ease-of-use.

## Railway
[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/WBDHYM?referralCode=xcXfgk)

Use the above button to easily deploy EPH on Railway. Hosting is cheap (~$3/mo), and you only need to provide your Discord bot token.
Railway will take care of the rest, and auto update your app when new features are released.

## Gateway Intents
EPH uses the following gateway intents:

- "Server Members" - EPH uses the server members intent to view member information and receive member-related events.
- "Message Content" - EPH uses the message content intent for auto reactions and to provide plaintext commands.

> [!WARNING]
> If these intents aren't enabled on your app, your EPH instance won't start.

## Environment Variables
The following environment variables are required for EPH to start:

- `REDIS_URL` - The connection URL of your running Redis instance.
- `MONGO_URL` - The connection URL of your running MongoDB instance.
- `DISCORD_TOKEN` - Your Discord bot token from the Discord Developer Poral.

## Self Hosting
To host EPH on your own hardware (Linux, MacOS, or Windows),
run the following commands inside your directory of choice:

```bash
mkdir ep-helper && cd ep-helper
git clone https://github.com/TheFallenSpirit/ep-helper
cp .env.example .env
pnpm install && pnpm build
```

EPH needs 3 services to function properly:
1. [Valkey](https://valkey.io) - EPH uses Redis/Valkey to cache data (like server configs) in memory so commands can run faster. Learn how to install Valkey [here](https://valkey.io/topics/installation/).
2. [MongoDB](https://mongodb.com) - EPH uses MongoDB as a primary database for storing all necessary data.
You can create a free MongoDB instance [here](https://www.mongodb.com/docs/atlas/tutorial/deploy-free-tier-cluster/).
3. [EP Helper App](https://github.com/TheFallenSpirit/ep-helper) - This project, the core application that connects to Discord and listens to gateway events.

To start EPH, run `pnpm start`.
Before starting, make sure to open the `.env` file and provide your bot token and DB URLs.

If you don't have pnpm or node installed,
I recommend installing [Volta](https://volta.sh), then running `volta install node pnpm`.