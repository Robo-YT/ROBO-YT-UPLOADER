# Security Policy — ROBO YT UPLOADER

## Security Design
- **Bring-your-own OAuth credentials:** Users sign in using their own Google Cloud `client_secret.json`. The developer never receives or stores user credentials or tokens.
- **Encrypted token storage:** OAuth tokens are serialized as JSON and encrypted with **Windows DPAPI** (`CryptProtectData`), so they cannot be read on another Windows account or PC.
- **Config backups:** Automatic `.pre_clipuploader.bak` backups are created before modifying OBS Studio, Aitum Vertical, or Streamer.bot files.
- **Safe cleanup:** Auto-delete only removes video files inside the user-selected Clips folder and always keeps the 3 newest files.
- **Checksums:** Verify every release download against `SHA256SUMS.txt`.

## User Safety Tips
- Never share your `client_secret.json` or `token.dpapi` with anyone.
- Only download **ROBO YT UPLOADER** from the official GitHub Releases page.

## Reporting a Vulnerability
If you discover a security or privacy issue, please open a private report or security advisory on this repository before disclosing it publicly.
