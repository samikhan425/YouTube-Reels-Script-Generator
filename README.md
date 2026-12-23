# n8n YouTube Shorts & Reels Script Generator

An automated Telegram bot built with **n8n** and **Google Gemini AI** that instantly generates viral hooks, 30-second camera-ready scripts, and hashtags in Hinglish for YouTube Shorts and Instagram Reels.

## How It Works
1. **Telegram Trigger:** Listens for any topic message sent to the Telegram bot (e.g., `Charminar sunrise`).
2. **Google Gemini (`Message a model`):** Uses Gemini 2.5 Flash to generate:
   - 3 Viral Hooks (1 line each)
   - A 30-second engaging script
   - 5 best hashtags
3. **Telegram (`Send a text message`):** Sends the generated script directly back to the user on Telegram.

## Tools & Stack
- **Automation:** n8n Cloud
- **AI Model:** Google Gemini 2.5 Flash
- **Interface:** Telegram Bot API (@BotFather)

## Setup Instructions
1. Import the `.json` workflow file into your **n8n** workspace.
2. Create a new bot using **@BotFather** on Telegram and connect the API token to both the **Telegram Trigger** and **Send a text message** nodes.
3. Connect your **Google Gemini** credentials (or Gateway credits) in the **Message a model** node.
4. Click **Publish / Active** to run the bot live.
