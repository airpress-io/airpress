<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img alt="AirPress" src="assets/logo-light.svg" width="260">
</picture>

<h1>The CMS you install on your own server</h1>

<p>Pages built from blocks, themes and plugins without a restart,<br>47 languages built in, and your AI assistant shaping the site in conversation.</p>

<p><img alt="version 2.5.0" src="https://img.shields.io/badge/version-2.5.0-4d7c0f?style=flat-square&labelColor=111111"> <img alt="Node.js 22.18+" src="https://img.shields.io/badge/Node.js-22.18%2B-4d7c0f?style=flat-square&labelColor=111111"> <img alt="languages 47" src="https://img.shields.io/badge/languages-47-4d7c0f?style=flat-square&labelColor=111111"> <img alt="licence free, proprietary" src="https://img.shields.io/badge/licence-free%2C%20proprietary-4d7c0f?style=flat-square&labelColor=111111"> <img alt="signature Ed25519" src="https://img.shields.io/badge/signature-Ed25519-4d7c0f?style=flat-square&labelColor=111111"></p>

<p><a href="https://airpress.io/en/"><b>Website</b></a> &nbsp;·&nbsp; <a href="https://github.com/airpress-io/extensions"><b>Plugins and themes</b></a> &nbsp;·&nbsp; <a href="https://www.npmjs.com/package/airpress"><b>npm</b></a> &nbsp;·&nbsp; <a href="https://airpress.io/en/contact"><b>Contact</b></a></p>

</div>

![The visual editor of AirPress and a site in dark mode](assets/banniere.webp)

## Install

```bash
npx airpress my-site
```

The site is created and started, and a setup assistant opens in your browser: database (local, MySQL/MariaDB or PostgreSQL), site name, administrator account. All you need is [Node.js](https://nodejs.org) 22.18 or later.

## Languages

The admin, the editor, the e-mails and the public site come in 47 languages, with no plugin to add. Your content can be translated into each of them, by hand or by your AI assistant.

## Update

From the dashboard of your site, or with `npm run update`. There is nothing to download here.

## Preview

| Themes that look like you | Plugins without a restart | Your AI assistant at the controls |
|---|---|---|
| ![Choosing a theme and its settings](assets/themes.webp) | ![The list of plugins](assets/plugins.webp) | ![Connecting an AI assistant](assets/agents.webp) |
| One colour is enough to build the whole palette, light and dark. | Newsletter, bookings, redirects… turned on in one click. | Claude, ChatGPT, Gemini, Cursor… with the rights you give them. |

## Versions

**Current version: 2.5.0**, released 2 January 2027. [What's new](versions/2.5.0/README.md) · [Download](latest/airpress.tgz) (7.0 MB)

| Version | Date | Size | Package | Signed sheet |
|---|---|---|---|---|
| [2.5.0](versions/2.5.0/README.md) | 2 January 2027 | 7.0 MB | [airpress-2.5.0.tgz](versions/2.5.0/airpress-2.5.0.tgz) | [json](versions/2.5.0/airpress-2.5.0.json) |
| [2.4.0](versions/2.4.0/README.md) | 1 January 2027 | 7.3 MB | [airpress-2.4.0.tgz](versions/2.4.0/airpress-2.4.0.tgz) | [json](versions/2.4.0/airpress-2.4.0.json) |
| [2.3.4](versions/2.3.4/README.md) | 1 January 2027 | 3.7 MB | [airpress-2.3.4.tgz](versions/2.3.4/airpress-2.3.4.tgz) | [json](versions/2.3.4/airpress-2.3.4.json) |

## Licence

AirPress is free, including for commercial use, but it is not open source: its core belongs to D2R Solutions and may not be modified or forked. Plugins are free to use, modify and share. See the LICENSE file in the package.

## This repository

It distributes the built versions of AirPress. The source code is not here.

```text
latest/               the current version, always at the same address
versions/<version>/   each version: package, signed sheet, what's new
index.json            the list of versions, read by airpress.io
```

Each file comes with a signed `.json` sheet (Ed25519) that holds its size and SHA-512 digest. Your site checks them before any update: a modified file is refused.

---

<div align="center">
  <sub>AirPress is published by D2R Solutions · <a href="https://airpress.io/en/">airpress.io</a> · <a href="https://airpress.io/en/contact">Contact</a> · <a href="https://airpress.io/fr/mentions-legales">Legal notice</a></sub>
</div>
