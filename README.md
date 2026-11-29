# Mini Google Drive

[![Node.js](https://img.shields.io/badge/Node.js-16%2B-339933)](package.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A lightweight Node.js and Express web portal for organizing files using Google Drive API v3. Designed for self-hosted, controlled environments.

[Tiếng Việt](README-VI.md) · [Issues](https://github.com/lowji194/mini-google-drive/issues)

![Mini Google Drive interface](Screenshot.png)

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

## License

[MIT](LICENSE). Maintained by [lowji194](https://theloi.io.vn). Not affiliated with Google.
