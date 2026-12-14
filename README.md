# Mini Google Drive

[![Node.js](https://img.shields.io/badge/Node.js-16%2B-339933)](package.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A lightweight Node.js and Express web portal for organizing files using Google Drive API v3. Designed for self-hosted, controlled environments.

[Tiếng Việt](README-VI.md) · [Issues](https://github.com/lowji194/mini-google-drive/issues)

![Mini Google Drive overview](docs/screenshots/cover-4x3.png)

## Interface preview

![Mini Google Drive interface](Screenshot.png)

![Upload files, upload folders, create folders and view Drive usage](docs/screenshots/upload-controls.png)

## Features

- Upload individual files and nested directories through a web interface.
- Browse folders, create directories and inspect storage information.
- Download or delete files through the existing portal.
- Reuse matching filenames when uploading, according to the current server logic.
- Return Google Drive share links.

## Requirements

The package declares Node.js 16 or later; use a supported Node.js LTS release where possible. You also need a Google Cloud project, an enabled Google Drive API and authorized OAuth credentials for a test or dedicated Drive account.

## Installation

```bash
git clone https://github.com/lowji194/mini-google-drive.git
cd mini-google-drive
npm install
```

Use [.env.example](.env.example) as the configuration reference. The server reads process environment variables; export them in your shell or configure them using your service manager before launching. Do not place real credentials directly in source code.

| Variable | Purpose |
| --- | --- |
| GOOGLE_CLIENT_ID | OAuth client identifier |
| GOOGLE_CLIENT_SECRET | OAuth client secret |
| GOOGLE_REDIRECT_URI | Registered OAuth redirect URI |
| GOOGLE_REFRESH_TOKEN | Authorized refresh token |
| PORT | HTTP listening port (default 3001) |

Create your OAuth client in [Google Cloud Console](https://console.cloud.google.com/) and authorize it only against the intended Drive account. See the [Google Drive API guide](https://developers.google.com/workspace/drive/api/guides/about-sdk) for current authorization requirements.

```bash
npm start
```

Open http://localhost:3001 in your local test environment.

## Architecture

```text
Browser (index.html, styles.css)
           |
Express + Multer (server.js)
           |
Google Drive API v3
```

## Existing server routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | /storage | Storage information |
| GET | /files | List entries in a folder |
| GET | /folderinfo/:id | Folder metadata |
| POST | /create-folder | Create a folder |
| POST | /upload | Upload a file with optional relative path |
| GET | /download/:id | Download a file |
| DELETE | /delete/:id | Delete a file |

These are existing implementation routes, not a security-hardened public API.

## Security and deployment

> [!WARNING]
> The current implementation can create publicly accessible Drive sharing permissions and exposes file mutation routes. Do not expose it directly to the public Internet.

Use an isolated test account, restrict network access and add a trusted authentication/authorization layer before production deployment. Review sharing behavior before uploading sensitive files. Rotate exposed secrets, and never commit OAuth tokens.

## Troubleshooting

- **OAuth error:** check the registered client and redirect URI.
- **Permission denied:** verify the authorized Google account and Drive API configuration.
- **Failed uploads:** check file sizes, network connectivity and Drive quota.
- **Unexpected overwrite or public share link:** review the server's matching and permission logic before repeating the action.

## Development

The project contains a single Express server, browser interface, stylesheet and environment example. Run locally with disposable files to verify changes. There is no dedicated automated test suite in the repository at this time.

## Detailed Google OAuth setup

1. In Google Cloud Console, select a dedicated development project and enable Google Drive API under APIs & Services > Library.
2. Configure the OAuth consent screen for the intended test user. Create a Web application OAuth client in Credentials.
3. Register the redirect URI that matches your authorized OAuth client. If using [Google OAuth 2.0 Playground](https://developers.google.com/oauthplayground/), configure its documented redirect URI and use your own OAuth credentials.
4. Authorize the appropriate Google Drive scope for the existing server against your dedicated test account. Review the permissions before granting access; the existing app can mutate files and sharing permissions.
5. Obtain your own refresh token through the authorized OAuth flow and configure the process environment. Treat all credentials as secrets.

For a local test environment, use placeholders in an environment file or shell configuration:

```dotenv
GOOGLE_CLIENT_ID=YOUR_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_CLIENT_SECRET
GOOGLE_REDIRECT_URI=YOUR_REGISTERED_REDIRECT_URI
GOOGLE_REFRESH_TOKEN=YOUR_REFRESH_TOKEN
PORT=3001
```

The server reads process environment variables, not an automatically loaded .env file. Use your shell or service manager to supply them. Do not commit the populated configuration.

## Project tree

```text
mini-google-drive/
├── server.js
├── index.html
├── styles.css
├── package.json
├── .env.example
├── Screenshot.png
├── LICENSE
└── README.md
```

### File workflow and sharing

The original design organizes uploads under the configured application folder, preserves relative paths for nested uploads and may reuse a matching file name. The server obtains webViewLink and may grant anyone-with-link access. Verify the expected target directory and sharing policy using a disposable file before using this project with real data.

The browser UI includes storage information, file/folder listing, breadcrumbs, drag-and-drop upload, progress feedback and confirmation before deletion. It is not a substitute for a multi-user access-control system.

## License

[MIT](LICENSE). Maintained by [lowji194](https://theloi.io.vn). Not affiliated with Google.

## Support the project

If this project is useful, consider starring the repository, reporting issues or supporting ongoing development.

---

## ☕ Buy me a coffee

If you find this project useful, consider buying me a coffee to support its maintenance and development. Thank you!

<div align="center">
<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/header-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/header-light.svg?lang=en" alt="Support open source" width="100%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=banh-mi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/banh-mi-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/banh-mi-light.svg?lang=en" alt="Treat a banh mi – 10,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=ca-phe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/ca-phe-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/ca-phe-light.svg?lang=en" alt="Buy a coffee – 25,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=pho"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/pho-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/pho-light.svg?lang=en" alt="Treat a bowl of pho – 50,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=bua-an"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/bua-an-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/bua-an-light.svg?lang=en" alt="Treat a nice meal – 100,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=tuy-tam"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/tuy-tam-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/tuy-tam-light.svg?lang=en" alt="Custom support" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/footer-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/footer-light.svg?lang=en" alt="VietQR, PayPal and USDT" width="100%"></picture></a>
</div>
