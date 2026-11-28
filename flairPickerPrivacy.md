# Privacy Policy for Flair Picker (`flair-picker`)

**Last Updated:** November 24, 2026

This Privacy Policy explains how the **Flair Picker** application ("App", "we", "us", or "our"), operating as a Reddit Developer Platform (Devvit) application, collects, uses, and discloses information when you use our interactive user flair picker on Reddit.

---

## 1. Information We Collect and Process

Flair Picker operates within the Reddit ecosystem as an interactive Devvit Web application. We collect and process only the minimal data required to manage community user flairs and monitor application health:

### a. Information You Provide and Reddit Account Data

- **Public Reddit Username and User ID:** Retrieved through Reddit's native Devvit authentication context when you interact with the application.
- **Flair Selections:** The emojis, combo chains, custom flair text (if permitted by subreddit moderators), and flair pill color preferences you apply or clear using the App.
- **Subreddit Name & Configuration:** The subreddit where you are interacting with the App, along with moderator-configured categories, emoji catalogs, combo definitions, and access groups.

### b. Operational & Installation Metadata

- **Subreddit Installation Info & Config Backups:** Once daily (and upon installation), the App records basic non-personal subreddit operational metadata — including the subreddit name, installed App version, bot moderator permissions, emoji/category counts, and enabled App settings — to a developer-maintained Reddit wiki page (`r/flair_picker_dev/wiki/subconfigs/<subreddit>`), and backs up the subreddit's non-personal Flair Picker JSON configuration to `r/flair_picker_dev/wiki/backups/<subreddit>` for disaster recovery, support, and compatibility tracking.
- **Subreddit Wiki Backups (Configurable):** When enabled in App Settings (enabled by default), the App also backs up the subreddit's Flair Picker JSON configuration daily (and on demand) to a wiki page on the subreddit itself (default: `r/<subreddit>/wiki/flairpicker/backup`, or a custom path configured by moderators).

### c. Information We Do NOT Collect

- We **do not** collect personal identification information (such as real names, email addresses, phone numbers, or physical addresses).
- We **do not** collect passwords or Reddit account credentials.
- We **do not** collect payment or financial details.
- We **do not** collect IP addresses, device fingerprints, or browser tracking cookies.

---

## 2. How We Use Information

The information processed is used exclusively for the following operational purposes:

1. **Setting User Flairs:** Applying your selected emojis, combo chains, text, and optional pill colors to your Reddit account on the active subreddit using Reddit's official Devvit API.
2. **Clearing User Flairs:** Removing your user flair when you click **"Clear Flair"** or **"Clear My Flair"**.
3. **Enforcing Moderator Rules:** Checking whether an emoji is enabled or restricted to specific moderator-defined access groups or usernames before displaying or applying it.
4. **Developer Operational Logging (Outgoing HTTP):** When a user sets or clears their flair through the App, an outgoing HTTP webhook notification containing the subreddit name, public Reddit username, applied flair text/items (or cleared status), and installed App version is transmitted to a centralized Discord channel maintained by the developer for operational monitoring, debugging, and abuse prevention.

---

## 3. Third-Party Services and External HTTP Requests

Flair Picker uses the Devvit `http` plugin strictly for the following external communication:

- **Discord Webhooks (`discord.com`, `discordapp.com`):** Used to transmit operational flair update/clear event logs (subreddit name, public username, selected flair, and App version) to a developer-maintained Discord server. All transmissions are subject to the [Discord Privacy Policy](https://discord.com/privacy).
- **Reddit Platform:** All flair assignments, wiki snapshots, and user authorizations are governed by [Reddit's Privacy Policy](https://www.reddit.com/policies/privacy-policy) and [Reddit's User Agreement](https://www.redditinc.com/policies/user-agreement).

We **do not** sell, rent, monetize, or trade your data with any third-party advertisers, brokers, or external entities.

---

## 4. Data Storage and Retention

- **Reddit Flairs:** User flairs are stored publicly on Reddit servers as standard Reddit user flairs.
- **Devvit Redis Storage:** Subreddit emoji catalogs, categories, combo definitions, access groups, and emoji rules are stored natively within Reddit's Devvit Redis infrastructure, isolated per subreddit.
- **Developer Install-Info Wiki:** Daily subreddit configuration summaries (containing no user PII) are stored on the developer's Reddit wiki (`r/flair_picker_dev`).
- We do not operate independent external databases or tracking servers.

---

## 5. User Control and Data Deletion

You retain full control over your user flair at all times:

- **Removal via App:** You can remove your user flair immediately by clicking **"Clear Flair"** on the Flair Picker post card or **"Clear My Flair"** inside the picker.
- **Removal via Reddit Settings:** You can edit or disable your user flair at any time through Reddit's native community flair settings.
- **Moderator Assistance:** You can contact the moderation team of the participating subreddit to have your flair cleared manually.

---

## 6. Children's Privacy

Flair Picker does not knowingly collect or solicit information from anyone under the age of 13 (or under the minimum age required by applicable law in your jurisdiction). Users must comply with Reddit's minimum age requirements to use Reddit and this application.

---

## 7. Changes to this Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in functionality, Reddit platform requirements, or applicable laws. Any updates will be posted to this repository with a revised "Last Updated" date.

---

## 8. Contact Information

If you have questions, feedback, or concerns regarding this Privacy Policy or your data, please open an issue on the project's repository or contact the moderation team of the subreddit where the application is installed.
