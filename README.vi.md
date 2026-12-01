
---

### 2. File `README.vi.md` (Bản Tiếng Việt)

```markdown
# 🎵 Discord Song Requests

[🇺🇸 Read in English](README.md)

Một phiên bản khác của "Twitch Song Requests" trên Spicetify Extension, nhưng dành cho Discord!

Một bot Discord siêu nhẹ, cho phép điều khiển Spotify từ xa thông qua extension **Spicetify**. Được viết bằng Python, bot chạy mượt mà trên Windows, Linux và macOS mà không cần FFmpeg hay thư viện voice.

## ✨ Tính năng
- **Prefix Commands:** Các lệnh đơn giản như `?play`, `?skip`, `?np`, `?queue`.
- **Admin ảo:** Cấp quyền điều khiển cho User ID cụ thể mà không cần tạo Role trên Discord.
- **Giao diện Now Playing:** Embed hiển thị thông tin bài hát, thanh tiến trình và ảnh bìa album.
- **Không stream âm thanh:** Bot chỉ điều khiển Spotify, không phát nhạc vào voice channel.

## 🚀 Cách hoạt động
1. Bot Python (`bot.py`) chạy một WebSocket server ngầm.
2. Extension Spicetify (`discord-requests.js`) trên Spotify của bạn kết nối tới WebSocket này.
3. Bạn gõ `?play <tên bài>` trên Discord -> Bot gửi lệnh qua WebSocket -> Spotify phát nhạc.

## 📦 Cài đặt

### Yêu cầu
- Đã cài **Spotify** và **Spicetify**.
- Có **Bot Token** từ [Discord Developer Portal](https://discord.com/developers/applications).
- **Python 3.10+** (Script cài đặt sẽ tự động tải nếu chưa có).

### Cài đặt tự động

**Linux / macOS:**
```bash
chmod +x install.sh
./install.sh
