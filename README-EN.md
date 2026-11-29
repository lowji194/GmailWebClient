# Gmail Web Client

[![Platform](https://img.shields.io/badge/platform-Google%20Apps%20Script-4285F4)](Code.gs)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A lightweight Google Apps Script web interface for reading your own Gmail inbox and spam folders, with optional sender/subject filtering and an existing JSON endpoint.

[Tiếng Việt](README-VI.md) · [Issues](https://github.com/lowji194/GmailWebClient/issues)

![Gmail Web Client preview](image.png)

## Features

- Browse inbox and spam messages from a single browser interface.
- Inspect message subject, sender, date and content.
- Set a retrieval limit and refresh the displayed list.
- Optional subject and sender filtering in the Apps Script backend.
- PIN-based application checks in addition to the deployment's access controls.

## Architecture

```text
Browser interface (index.html)
       |
Google Apps Script (Code.gs)
       |
Gmail service (authorized Google account)
```

| File | Responsibility |
| --- | --- |
| Code.gs | Gmail queries, filtering, authorization checks and JSON responses |
| index.html | Message list, sign-in screen and content display |
| image.png | Existing interface screenshot |

## Requirements

- A Google account with Gmail and Apps Script access.
- Permission to access the mailbox being used.
- A private Apps Script deployment restricted to authorized users.

## Setup for personal use

Create a project at [Google Apps Script](https://script.google.com/), review the backend and HTML files, and add them to the project. Review all access settings and replace any sample PIN before evaluating the app. Use your own test mailbox and keep deployment access restricted to yourself or explicitly authorized users.

Google may ask for Gmail permissions when the script runs. Review these permissions carefully.

## Data and behavior

The backend supports inbox and spam queries. Results contain message metadata and content, and the interface renders the returned messages. The retrieval limit is applied at the thread-query layer, so the number of individual messages may exceed the requested thread count.

Filtering is optional. The existing PIN configuration is not a substitute for Google account authorization or a properly authenticated deployment.

## Security and privacy

> [!IMPORTANT]
> Email content is private. Do not expose this application as an anonymous public web service.

Keep the script project and deployment private. Do not commit a real PIN, mailbox export or message contents. Treat email HTML as untrusted; review the rendering behavior before deploying beyond a personal test environment. This project is not a production-hardened email gateway.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Authorization error | Review Apps Script account permissions |
| PIN rejected | Verify your own local configuration |
| Missing messages | Check folder selection, filters and retrieval limit |
| Empty web interface | Check script deployment version and execution history |
| Quota error | Review Apps Script/Gmail service limits |

## Contributing

Use a test mailbox with synthetic messages and include a sanitized execution error, the Apps Script deployment type and steps to reproduce. Never attach actual correspondence or access credentials.

## License

[MIT](LICENSE). Independent project by [lowji194](https://theloi.io.vn), not affiliated with Google.
