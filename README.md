<div align="center">
  <h1>Glory Kobre — Community & Operations Discord Bot</h1>
  <p><strong>Modular Discord.js v14 automation suite with real-time duty tracking, badge leaderboards, ticketing & Gemini AI</strong></p>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Discord.js-v14-5865F2?style=flat-square&logo=discord&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/AI-Google%20Gemini-0ea5e9?style=flat-square" />
</div>

---

## Overview

**Glory Kobre Discord Bot** is a lightweight, modular management bot built with **Node.js**, **Discord.js v14**, **Firebase Firestore**, and **Google Gemini AI**. It automates member activity tracking, voice-channel duty logs, badge leaderboards, support tickets, ID card issuance, and administrative reporting.

## Core Capabilities

- **Automated Activity & Duty Analytics:** Tracks member engagement and voice state activity (`voiceStateUpdate`) with full reporting (`/aktivnost`, `/neaktivni`, `/izvestaj`).
- **Badge & Merit Leaderboard (`utils/badgeLeaderboard.js`):** Assign, update, and rank member badges and merit points (`/znacka`, `/izmeni-znacku`, `/plus`, `/minus`).
- **Interactive Control Panels:** Deploy persistent button/modal panels for tickets, ID cards, absence forms, duty check-ins, and server rules (`/postavi-tiketi`, `/postavi-licne-karte`, `/postavi-odsustvo`, `/postavi-duznost`, `/postavi-pravila`, `/postavi-znacke`).
- **AI Integration:** Connects to **Google Generative AI** (`@google/generative-ai`) for smart responses and administrative workflows.
- **Cloud Persistence & Health Endpoint:** Backed by **Firebase Admin SDK** (`utils/firebase.js`) with an **Express v5** HTTP health-check server for zero-downtime cloud hosting.

## Project Structure

```text
├── commands/           # 17 modular slash commands
├── events/             # interactionCreate, messageCreate, voiceStateUpdate, guildMemberRemove, ready
├── utils/              # firebase, dutyStore, statsStore, badgeLeaderboard, config
├── deploy-commands.js  # Registers guild/global slash commands
└── index.js            # Main entry point & Express keep-alive server
```

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Create a local `.env` file** (never commit secrets):
   ```env
   DISCORD_TOKEN=your_discord_bot_token
   CLIENT_ID=your_application_id
   GUILD_ID=your_server_id
   GEMINI_API_KEY=your_gemini_api_key
   ```
3. **Deploy commands and run:**
   ```bash
   npm start
   ```
