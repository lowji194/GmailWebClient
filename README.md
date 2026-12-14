# Gmail Web Client

[![Platform](https://img.shields.io/badge/platform-Google%20Apps%20Script-4285F4)](Code.gs)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A lightweight Google Apps Script web interface for reading your own Gmail inbox and spam folders, with optional sender/subject filtering and an existing JSON endpoint.

[Tiếng Việt](README-VI.md) · [Issues](https://github.com/lowji194/GmailWebClient/issues)

![Inbox with demo data](docs/screenshots/gmail-inbox.png)

![Message preview with demo data](docs/screenshots/gmail-message.png)

![Spam tab with demo data](docs/screenshots/gmail-spam.png)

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
| docs/screenshots/ | Interface screenshots with demo data |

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

## Configuration reference

| Setting | Meaning |
| --- | --- |
| PIN | Application PIN; change any example value before evaluating |
| PIN_EXPIRY_DAYS | Declared duration of 30 days; not currently enforced by the existing logic |
| filterEnabled | Enables optional sender/subject filtering; default false |

The historical filter examples include promotional/newsletter subjects and sample no-reply/marketing senders. Update the rules for your own test mailbox rather than treating them as universal classifications.

## JSON contract (synthetic example)

The existing backend accepts a POST body with pin, limit (default 100 threads) and type (inbox or spam). Keep the deployment restricted to an authenticated owner; do not publish an anonymous mailbox endpoint.

Example response structure using fictional message data:

```json
{
  "success": true,
  "data": [
    {
      "id": "example-id",
      "from": "Example Sender <sender@example.com>",
      "subject": "Example subject",
      "date": "27-07-2025, 09:32",
      "snippet": "Example preview",
      "isUnread": false,
      "html": "<p>Example message</p>"
    }
  ]
}
```

Errors are returned with success set to false and an error message. The existing implementation also contains a markAsRead helper; check the current interface for how it is invoked.

### Private deployment verification

In the Apps Script editor, create a web-app deployment restricted to the intended owner or approved users. Review the Execute as setting and the Gmail authorization prompt. Open the resulting deployment from your authorized account, test inbox/spam selection with synthetic mail, and inspect the execution history. Do not use the anonymous-access setting described in the historical README.

## License

[MIT](LICENSE). Independent project by [lowji194](https://theloi.io.vn), not affiliated with Google.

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
