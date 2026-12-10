# TycoOn SU KeyGate Web Portal

Standalone Ed25519 hardware-bound license key generator and inspector (**By TycoOn Builds**).

## Usage

- Open `portal/index.html` directly in any browser (works offline via `file://`, on `http://localhost`, or hosted via GitHub Pages).
- Or run the local server:
  ```bash
  python3 portal/server.py --port 8080
  ```
  Then open `http://127.0.0.1:8080/`.
- Unlock the Admin Vault using your 64-character hex Ed25519 signing seed, enter the user's Device Hardware ID (`TYC-XXXX-XXXX-XXXX-XXXX`), select validity (`Lifetime` or days), and click **Generate Signed Key**.
