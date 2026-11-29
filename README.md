# AdutzzMod PRO V3

A responsive static web application built with vanilla HTML, CSS and JavaScript.

## Features

- Demo login and registration
- Responsive dashboard and mobile navigation
- Six browser-based utilities:
  - Text transformer and statistics
  - JSON formatter, minifier and validation
  - Base64 encoder / decoder (UTF-8 aware)
  - Random password generator using Web Crypto
  - Unix timestamp converter
  - HEX color preview
- Activity history
- Accent color, compact mode and reduced-motion settings
- No build tools, package manager or server required

## Project structure

```text
adutzzmod-pro-v3/
├── index.html
├── README.md
└── assets/
    ├── app.js
    └── style.css
```

## Run locally

1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. Register a demo account, then use the dashboard and tools.

For a local HTTP server (recommended for clipboard API support), run this from the project directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a repository on GitHub, for example `adutzzmod-pro-v3`.
2. Upload `index.html`, `README.md`, and the `assets` folder to the repository root.
3. Commit the files to the `main` branch.
4. Open **Settings → Pages** in the repository.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for the Pages deployment to finish. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/adutzzmod-pro-v3/`

If the repository is named `YOUR-USERNAME.github.io`, the site is normally published at the root domain:
`https://YOUR-USERNAME.github.io/`

## Important security notes

This project intentionally uses frontend-only demo authentication. Demo usernames, passwords and session state are stored in browser `localStorage`. This is **not secure authentication**:
- Do not use real or reused passwords.
- Users can inspect or edit local browser storage.
- There is no server-side identity verification, authorization, password hashing or cross-device account support.
- Do not put API keys, private tokens or secrets in frontend files.

For production accounts, connect a real authentication provider or backend (for example Supabase Auth or Firebase Authentication), enforce authorization server-side, and use HTTPS.

## Browser compatibility

Use a current version of Chrome, Edge, Firefox or Safari. Password generation uses the browser Web Crypto API. Clipboard access is best supported on HTTPS or localhost.

## License

Use and modify this starter project as permitted by your own project requirements. Add a license file if you intend to distribute it publicly.
