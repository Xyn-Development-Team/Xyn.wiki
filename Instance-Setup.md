# Core

1. Clone the latest version of Xyn
`git clone https://github.com/Xyn-Development-Team/Xyn.git`

2. Go to the [Discord developer portal](https://discord.com/developers/applications)
3. Create or use one of your applications
4. Create a bot for that application, in case you haven't already

**You'll need the following Privileged Gateway Intents**
- Presence Intent
- Server Members Intent
- Message Content Intent

![image](https://github.com/Xyn-Development-Team/Xyn/assets/124145361/e0cef53c-21ad-4680-9f20-b22453e379ce)

*NOTE: Once your instance reaches 100 or more servers, Discord will require verification and approval to keep your bot running.*

5. Copy your bot's token

![image](https://github.com/Xyn-Development-Team/Xyn/assets/124145361/7436b4c2-2b65-4df5-836e-25360ba77748)

*NOTE: You may need to reset your token for it to show up if Discord already has shown it to you once.*

6. Repeat this process with another application if you want to have a secondary bot to use when on development mode (Recommended, unless you wanna rawdog troubleshooting whilst deploying)
7. Put your newly obtained tokens in the `.env` file inside your Xyn folder, like in the example below

```python
# Discord
token = "YourToken"
development_token = "YourDevToken"
```

*Ensure that you replace "YourToken" and "YourDevToken" with the actual tokens you obtained*

8. Go to your `settings.py` file, and configure Xyn to your taste.
- `mode` -> Defines which token Xyn should use
- `language` -> As the name implies, changes Xyn's default server language and it's terminal language.
- `resync` -> Syncs slash commands on startup, not recommended to leave on except when actually adding new commands.

9. (Optional but recommended) Create a Python virtual environment for your instance.

10. Run `pip install -U -r requirements.txt` to install all of Xyn's dependencies.

If all was done correctly, when you start Xyn through `main.py` it will connect to Discord and your instance will be online!

