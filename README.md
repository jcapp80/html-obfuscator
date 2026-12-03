# HTML Obfuscator

A lightweight, client-side HTML obfuscator and encryption tool built
as a single self-contained `index.html` file. All processing runs
locally in the browser with zero server uploads.

## Live Demo

Hosted on GitHub Pages:
`https://github.io`

## Features

- **File Upload & Paste:** Load `.html`, `.htm`, or `.txt` files
  directly or paste raw HTML code into the input box.
- **Strong XOR Obfuscation:** Encodes HTML bytes using a rolling XOR
  key and Base64 self-rendering wrapper to hide source markup.
- **Password Lock (AES-GCM):** Encrypts HTML with 256-bit AES-GCM and
  PBKDF2 key derivation so the page prompts for a password before
  rendering.
- **Copy & Download:** Copy the protected code to your clipboard or
  download it immediately as `obfuscated.html`.
- **Self-Healing Diagnostics:** Built-in `[DIAG]` status bar reports
  file actions and catches runtime errors cleanly.

## Usage

1. Open `index.html` in any modern browser or visit the GitHub Pages
   link.
2. Select **Strong XOR Obfuscation** or **Password Lock (Encrypted)**.
3. Upload an HTML/text file or paste your HTML into the top text area.
4. Click **Obfuscate HTML**, then click **Copy Output** or
   **Download .HTML**.

## Security Note

- **XOR Obfuscation** deters casual source viewing and basic scrapers,
  but browsers must decode it to render the page.
- **Password Lock** uses standard Web Crypto API AES-GCM encryption,
  keeping content unreadable without the password. Note that Web
  Crypto requires HTTPS (such as GitHub Pages) or `localhost`.
