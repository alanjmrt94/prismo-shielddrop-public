# Prismo ShieldDrop

<small><a href="README-es.md">Español</a></small>

**Current version (AMO unlisted):** **v3.1.31**

**Prismo ShieldDrop** is a private, internal browser extension (Manifest V3) for
recovering file downloads blocked by **Microsoft Defender for Cloud Apps (MCAS)**
in Microsoft 365 (SharePoint, OneDrive, Outlook on the web, Teams).

**Supported today:** Firefox (canonical, AMO unlisted).  
**In progress:** ports to **Microsoft Edge** and **Google Chrome**.

## Distribution

- **Unlisted** on [addons.mozilla.org](https://addons.mozilla.org/) (“On your own”).
  It is **not** listed in the public Firefox Add-ons catalog.
- This public repository contains **only**:
  - this README (EN / ES)
  - [`updates/updates.json`](updates/updates.json) for Firefox auto-update
  - [`LICENSE.md`](LICENSE.md)

**No source code** is published here (nor credentials or tenant-specific URLs).

## Auto-update

Firefox reads [`updates/updates.json`](updates/updates.json), which points to the
Mozilla-signed XPI for **v3.1.31** (`prismo@alajmrt94.com`).

## Privacy

Unauthorized use is not permitted. Do not redistribute. Source code is not
published. This project is for **private internal use only** — research,
debugging, and learning.

## License

See [`LICENSE.md`](LICENSE.md).
