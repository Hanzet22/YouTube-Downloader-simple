# ⚡ YouTube Downloader Simple v2.0

A super simple Google Colab notebook to download YouTube videos — no codec selection, no batch, no SponsorBlock. Just paste URL → download.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hanzet22/YouTube-Downloader-simple/blob/main/New_Yt_downloader_simple.ipynb)

---

## ✨ Features (v2.0)

- ✅ **One-click download** — paste URL, get video (best quality auto-selected)
- ✅ **Deno JS runtime auto-install** — YouTube extraction works reliably (min 2.3.0)
- ✅ **Google Drive output toggle** — files survive runtime disconnect
- ✅ **Progress feedback** — see download speed & percentage in real-time
- ✅ **Basic error handling** — human-friendly messages for common issues
- ✅ **MKV merge** — auto-merge video+audio streams (VP9/AV1/Opus compatible)

---

## 🚀 How to Use

1. Click the **Open In Colab** badge above
2. Run **Cell 1 (Setup)** — installs yt-dlp + Deno (~30s)
3. Run **Cell 2 (Download)**:
   - Paste YouTube URL (video, shorts, or direct link)
   - Toggle `output_to_drive` if you want files saved to Google Drive
   - Click **Run** → wait for completion
4. Find your file in `/content/yt-simple/` or Google Drive (`/MyDrive/YouTube/`)

---

## ⚠️ Important Notes

### Rate Limiting & Bot Detection
- Colab uses **shared IPs** → YouTube may rate-limit or show bot-checks
- If download fails with `Sign in to confirm you're not a bot`:
  - Re-run **Setup** cell (updates yt-dlp)
  - Try a different video
  - Wait 10–30 minutes before retrying
- **No cookies required** — but some age-gated or members-only videos won't work

### Output Format
- Default: **MKV** (universal container, preserves original codecs)
- MKV plays in VLC/MPV/Chrome but **not WhatsApp/Instagram**
- For social media upload: use the [full version](https://github.com/Hanzet22/YouTube-Downloader) with H.264+MP4 option

### File Persistence
- **Without Drive toggle**: files stored in `/content/` → deleted when runtime disconnects
- **With Drive toggle**: files saved to `/content/drive/MyDrive/YouTube/` → permanent

---

## 🛠 Troubleshooting

| Symptom | Fix |
|---|---|
| `No supported JavaScript runtime` | Re-run **Setup** cell (auto-installs Deno) |
| `Sign in to confirm you're not a bot` | Re-run Setup (updates yt-dlp), wait 10-30 min, try different video |
| `403 Forbidden` | Video is private/region-blocked |
| `Video unavailable` | Video deleted or geo-restricted |
| `File disappeared after disconnect` | Enable `output_to_drive` toggle |
| `Can't upload to WhatsApp/Instagram` | MKV not supported — use [full version](https://github.com/Hanzet22/YouTube-Downloader) for MP4 export |

---

## 📦 Want More Features?

This simple version is intentionally minimal. For advanced features, use the **full version**:

| Feature | Simple v2.0 | Full v2.4 |
|---|---|---|
| Codec selection (H.264/ProRes/DNxHR) | ❌ | ✅ |
| SponsorBlock | ❌ | ✅ |
| Batch/playlist download | ❌ | ✅ |
| Subtitle download | ❌ | ✅ |
| Metadata/chapters/cover art | ❌ | ✅ |
| Cookies support | ❌ | ✅ |
| Audio-only extraction | ❌ | ✅ |

👉 [YouTube Downloader v2.4 Full](https://github.com/Hanzet22/YouTube-Downloader)

---

## 📌 Disclaimer

This project is for **personal archiving and educational purposes only**.  
Please respect copyright, creator rights, and YouTube's Terms of Service.  
The author is not responsible for misuse of this tool.

---

## 🔒 Security

- ✅ No cookies stored or transmitted
- ✅ No User-Agent spoofing (uses yt-dlp defaults + impersonate)
- ✅ All processing happens in your Colab runtime
- ⚠️ Don't share notebook outputs (may contain URLs)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) file for details.

---

Made with ❤️ by [Hanzet22](https://github.com/Hanzet22)  
Last updated: December 2026 (v2.0)
