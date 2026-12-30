<div align="center">

# 🎵 GapMusic Mini App Bot — Neo-Tokyo Edition

### Telegram music bot + Mini App player, Neo-Tokyo edition with synced lyrics

**Generation 3 — Neo-Tokyo redesign with lyrics** · v2.4.0

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-gapmusic.mohammadcore.ir-7c3aed?style=for-the-badge)](https://gapmusic.mohammadcore.ir)
[![Telegram Bot](https://img.shields.io/badge/🤖_Telegram_Bot-@spotigap__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/spotigap_bot)
[![Android App](https://img.shields.io/badge/📱_Android_App-NYC_Player-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NYCDevM/NYC-Player)

![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)
![Telegraf](https://img.shields.io/badge/Telegraf-4-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)

**[فارسی](README.fa.md)** · [Live Player](https://gapmusic.mohammadcore.ir) · [Telegram Bot](https://t.me/spotigap_bot) · [NYC Player (Android)](https://github.com/NYCDevM/NYC-Player)

</div>

---

## ✨ About

Part of the **GapMusic** platform — a Telegram music bot and Mini App player backed by a self-hosted archive of **14,000+ tracks** that grows every day. Search, stream, favorite and download songs right inside Telegram.

> ℹ️ This is an earlier generation of the project, kept public for reference. The current live version is [Site-GapMusic](https://github.com/NYCDevM/Site-GapMusic).

## 🚀 Features

- 🔎 Instant search across the archive (English & Persian titles)
- 🆕 Newest & 🏆 top songs, 🎲 random track picker
- ❤️ Personal favorites, 📩 song requests
- ▶️ In-browser streaming with seek (HTTP range) and cover art
- ⬇️ One-tap download / send-to-Telegram
- 🌃 Neo-Tokyo neon redesign of the Mini App
- 🎤 Lyrics endpoint (`/api/lyrics`)
- 🔗 Webhook mode with `/webhook-status` health check

## 🧬 Project Evolution

| Generation | Repo | Stack |
|---|---|---|
| 1 | [Music-bot-in-Telegram](https://github.com/NYCDevM/Music-bot-in-Telegram) | Python + FastAPI |
| 2 | [mini-app-music-bot](https://github.com/NYCDevM/mini-app-music-bot) | Node.js + better-sqlite3 |
| 3 | [mini-app-music-bot-vol.2](https://github.com/NYCDevM/mini-app-music-bot-vol.2) | Node.js, Neo-Tokyo + lyrics |
| 4 (current) | [Site-GapMusic](https://github.com/NYCDevM/Site-GapMusic) | Node.js, live at gapmusic.mohammadcore.ir |
| 📱 Android | [NYC Player](https://github.com/NYCDevM/NYC-Player) | Kotlin + Jetpack Compose |

## 📡 API Overview

| Endpoint | Description |
|---|---|
| `GET /api/songs` | List / search songs |
| `GET /api/lyrics` | Song lyrics |
| `GET /api/random` | Random track |
| `GET /api/stream/:uid` | Stream audio (range supported) |
| `POST /api/send/:uid` | Send a song to the user's Telegram |
| `GET /api/cover` | Track cover art |
| `GET /api/favorites` | User favorites |
| `POST /api/favorite/:id` | Toggle favorite |
| `POST /api/request` | Request a missing song |
| `GET /webhook-status` | Bot webhook health check |

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 22+ |
| Server | Express 4 |
| Bot framework | Telegraf 4 (webhook mode) |
| Database | SQLite + JSON mirror |
| Frontend | Vanilla HTML/CSS/JS, Neo-Tokyo theme |
| Deployment | Docker / any Node host |

## ⚙️ Running Locally

```bash
git clone https://github.com/NYCDevM/mini-app-music-bot-vol.2.git
cd mini-app-music-bot-vol.2
npm install
cp .env.example .env   # fill in BOT_TOKEN
npm start
```

Environment (`.env`, placeholder values only — never commit real secrets):

```env
BOT_TOKEN=your_telegram_bot_token
MINI_APP_URL=https://your-domain.example
PORT=8080
```

> ⚠️ **Security note:** keep tokens in `.env` (git-ignored) or your host's secret manager, and revoke/rotate any token that has ever been exposed.

## 📁 Project Structure

```
mini-app-music-bot-vol.2/
index.js          # Bot + API server
index.original.js # Pre-redesign server (kept for reference)
db.js             # Database layer
migrate.js        # DB migration helper
index.html        # Neo-Tokyo Mini App player
templates/
gapmusic.db
songs_db.json
package.json
Dockerfile
```

## 👤 Author

Built by **[Mohammad](https://github.com/NYCDevM)** — Computer Engineering student & Telegram bot developer.

- 🌐 Live player: [gapmusic.mohammadcore.ir](https://gapmusic.mohammadcore.ir)
- 🤖 Bot: [@spotigap_bot](https://t.me/spotigap_bot)
- 📱 Android app: [NYC Player](https://github.com/NYCDevM/NYC-Player)

---

<div align="center">

**GapMusic** — your music archive, inside Telegram 🎧

</div>
