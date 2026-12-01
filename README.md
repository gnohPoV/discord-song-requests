# 🎵 Discord Song Requests

[🇻🇳 Đọc bằng Tiếng Việt](README.vi.md)

An another version of "Twitch Song Requests" on Spicetify Extension, but for Discord!

A lightweight Discord bot that allows you to control Spotify remotely via the **Spicetify** extension. Built with Python, it runs seamlessly on Windows, Linux, and macOS without the need for FFmpeg or voice dependencies.

## ✨ Features
- **Prefix Commands:** Simple commands like `?play`, `?skip`, `?np`, `?queue`.
- **Virtual Admin:** Grant control permissions to specific User IDs without creating Discord roles.
- **Now Playing UI:** Beautiful embed with track info, progress bar, and album art.
- **Zero Audio Bloat:** The bot only controls Spotify, no audio streaming into voice channels.

## 🚀 How It Works
1. The Python bot (`bot.py`) runs a WebSocket server in the background.
2. The Spicetify extension (`discord-requests.js`) running on your Spotify client connects to this WebSocket.
3. You type `?play <song>` in Discord -> The bot sends the command via WebSocket -> Spotify plays the song.

## 📦 Installation

### Prerequisites
- **Spotify** and **Spicetify** installed.
- A **Discord Bot Token** from the [Developer Portal](https://discord.com/developers/applications).
- **Python 3.10+** (The installation script will install it automatically if missing).

### Auto-Install

**Linux / macOS:**
```bash
chmod +x install.sh
./install.sh
