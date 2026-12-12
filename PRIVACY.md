# Privacy Policy — ROBO YT UPLOADER

- **Local-only storage:** All configuration, upload history, retry queue, custom presets, and logs stay strictly on your local computer.
- **Encrypted credentials:** Your Google OAuth login token is encrypted locally using **Windows DPAPI** (`token.dpapi`), tied to your Windows user account.
- **No telemetry or tracking:** ROBO YT UPLOADER collects no analytics, usage data, crash reports, or ads.
- **Network connections:** Connects only to:
  1. **Google / YouTube Data API v3** (using your own `client_secret.json`) for uploading clips (`youtube.upload`) and reading your active live stream title (`youtube.readonly`).
  2. **GitHub Releases API** (only when checking for updates or installing Aitum Vertical).
  3. **gyan.dev** (only if you click **Install FFmpeg**).
- **Data removal:** Click **Reset Login** in Tab 1 to remove your encrypted OAuth token, or delete the app folder to remove all local data.
