# 🎵 Discord Song Requests

Một bot Discord siêu nhẹ, cho phép điều khiển Spotify từ xa thông qua extension **Spicetify**. 

## ✨ Tính năng
- **Prefix Commands:** `?play`, `?skip`, `?np`, `?queue`.
- **Quyền Admin ảo:** Cấp quyền điều khiển cho bất kỳ User ID nào (không cần tạo Role trên server).
- **Hiển thị Now Playing:** Hiển thị thông tin bài hát, thanh tiến trình, và ảnh bìa Album.
- **Không cần FFmpeg/Voice:** Bot chỉ điều khiển Spotify, không stream audio vào voice channel.

## 🚀 Cách hoạt động
1. Bot Python (`bot.py`) chạy một WebSocket Server.
2. Extension Spicetify (`discord-requests.js`) trên Spotify của bạn kết nối tới bot.
3. Bạn gõ `?play <bài hát>` trên Discord -> Bot gửi lệnh qua WebSocket -> Spotify phát nhạc.

## 📦 Cài đặt

### Yêu cầu
- Đã cài **Spotify** và **Spicetify**.
- Có **Bot Token** từ [Discord Developer Portal](https://discord.com/developers/applications).
- **Python 3.10+** (Script cài đặt sẽ tự động cài nếu chưa có).

### Cài đặt tự động

**Linux / macOS:**
```bash
chmod +x install.sh
./install.sh
