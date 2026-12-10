# TycoOn SU KeyGate Web Portal

Standalone multi-app Ed25519 hardware-bound license key generator and inspector (**By TycoOn Builds**).

## Features

- **10+ App Isolation (`TYCOON2`)**: Supports all 10 branded manager builds (`Chess`, `Duck detector`, `Spotify`, `Perplexity`, `Netflix`, `Pinterest`, `Vi App`, `linkedin`, `Supermoney`, `Weather`) plus `Grok`. Each app embeds its own derived Ed25519 public key and `kExpectedAppId` in native C++, so a key issued for one manager app will never unlock another even on the same device Hardware ID.
- **Single Master Admin Secret**: Derives per-app Ed25519 seeds via `SHA-512("TYCOON_MASTER_V2:<appId>:<masterSecret>")[:32]` purely offline in-browser.

## Usage

- Open `portal/index.html` directly in any browser (works offline via `file://`, on `http://localhost`, or hosted via GitHub Pages).
- Or run the local server:
  ```bash
  python3 portal/server.py --port 8080
  ```
  Then open `http://127.0.0.1:8080/`.
- Unlock the **Master Admin Vault** using your 64-character hex Master Admin Secret, select the **Target Manager App**, enter the user's Device Hardware ID (`TYC-XXXX-XXXX-XXXX-XXXX`), choose validity (`Lifetime` or days), and click **Generate Signed TYCOON2 Key**.
