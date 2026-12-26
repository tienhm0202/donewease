# DoneWease

Email, calendar, tasks and notes in one window. A desktop app for Linux, Windows and macOS.

This repository holds the releases, this README, the licence, the notices and the skills for AI apps. The source code is not here.

## Main features

- **Mail**: Gmail, Outlook / Microsoft 365 and IMAP/SMTP accounts, full-text search, snooze, filters, scheduled send and undo send.
- **Process**: go through the mail that needs you first, then clear the rest.
- **Tasks and notes**: turn an email into a task, plan time for your priorities on the calendar, keep Markdown notes linked to tasks and mail.
- **Calendar**: Google Calendar and CalDAV, with your tasks beside your events.
- **Contacts**: people and organisations, built from your mail.
- **Chats**: Telegram, Zalo, Messenger, Slack and Teams web apps inside the window.

## Free and Pro

Free includes up to 2 mail accounts and 2 chat services, tasks, notes, calendar, filters, search and local backups.

Pro features need a Pro licence: unlimited mail accounts and chat services, all AI features, vault backup, task and note sync between computers, connecting AI apps (MCP) and open tracking.

## Supported systems

| System | File | Needs |
|---|---|---|
| Linux | `DoneWease_<version>_amd64.deb` | 64-bit Intel/AMD, Ubuntu 22.04 or newer, or another distribution with glibc 2.34 or newer and WebKitGTK 4.1 |
| Windows (new) | `DoneWease_<version>_x64-setup.exe` | Windows 10 or 11, 64-bit Intel/AMD |
| macOS (new) | `DoneWease_<version>_universal.dmg` | macOS 14 or newer, Apple silicon or Intel |

**The Windows and macOS versions are new and have not been tested on real computers yet**, only started once on a build server. Expect problems, most likely in the Chats module, and please [report them](https://github.com/tienhm0202/donewease/issues). Opening the matching email from a notification works only on Linux for now.

## Install

Download the file for your system from [Releases](https://github.com/tienhm0202/donewease/releases/latest). `SHA256SUMS` on the same page lists the checksum of every file.

### Linux

In the folder you downloaded it to, run:

```bash
sudo apt install ./DoneWease_<version>_amd64.deb
```

### Windows

The installer is not signed, so Windows does not know it and warns:

1. Open `DoneWease_<version>_x64-setup.exe`. Your browser may first ask whether to keep the file.
2. Windows shows "Windows protected your PC". Click **More info**, then **Run anyway**.
3. Follow the installer. It installs for your user only and does not ask for an administrator. If your computer has no WebView2 runtime (Windows 11 has it), the installer downloads it from Microsoft.

This happens again for every new version. If Smart App Control is on (some Windows 11 computers), it blocks the app and offers no way past it; a company computer may block it too. We do not recommend turning protection off for this app.

### macOS

The app is not notarized by Apple, so macOS blocks the first open:

1. Open the `.dmg` and drag DoneWease to **Applications**. Eject the disk image.
2. Open DoneWease from Applications. macOS says it could not verify the app. Click **Done**, not *Move to Trash*.
3. Open **System Settings → Privacy & Security**, scroll down to *Security* and click **Open Anyway** next to DoneWease. The button is there for about an hour after step 2.
4. Confirm, and enter your Mac password.

After that it opens normally. Repeat this after each update. After an update macOS may also ask whether DoneWease may use its own key in your keychain: choose **Always Allow**, or your saved sign-ins cannot be read.

Only do this for a file you downloaded from this repository.

### Connecting Gmail

This release has no built-in Google sign-in. To add a Gmail account you need your own Google Cloud OAuth client:

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create a project.
2. Enable the Gmail API and the Google Calendar API.
3. Set up the OAuth consent screen and add your own address as a user.
4. Create an OAuth client ID of type **Web application** with the authorised redirect URI `http://127.0.0.1:17248`.
5. In DoneWease, add a Google account and paste the Client ID and Client Secret when asked.

### Connecting Outlook or Microsoft 365

This release has no built-in Microsoft sign-in either. You need your own app registration (client ID) in Microsoft Entra; the steps are in the app under Help, "Outlook account setup".

### Other accounts

Add an IMAP account with your address and password or app password.

## Use it with your AI

Claude, Codex, Cursor and other AI apps can work with DoneWease (Pro): read what needs you, prepare emails and tasks. You send and approve everything yourself. Paste this into your AI app:

```text
Set up DoneWease for me. Fetch https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/get-started.md and follow it.
```

Versions after 0.9.7 have a **Copy setup prompt** button in Settings → AI → AI apps. That prompt also holds your access token, so the app can connect itself: do not share it.

To install only the [skills](skills):

```bash
npx skills add tienhm0202/donewease --global
```

The `donewease-agents` skill needs a version after 0.9.7.

## Update

The app does not update itself. Quit it first (tray or menu bar icon → Quit), then download the newer file from Releases and install it the same way. Your data stays in place.

## Your data

**Stored on your computer**: mail, tasks, notes, contacts and settings, in local databases under `~/.config/com.donebox.app` (Linux), `%APPDATA%\com.donebox.app` (Windows) or `~/Library/Application Support/com.donebox.app` (macOS). Saved passwords, sign-in tokens and API keys are encrypted; the rest of the database is not. The app keeps local backup copies of your database.

**Goes online**:

- Your mail and calendar providers, to send and receive.
- Sender pictures, with no setting to turn them off: for company senders, the domain is sent to twenty-icons.com (and favicon0.com if it has no icon there); for webmail addresses such as gmail.com, an MD5 hash of the address is sent to Gravatar. Opening a sender's contact panel sends the hash for any address. An MD5 hash of an email address can be matched back to the address by someone who guesses it.
- Remote images in emails are blocked by default. They load when you allow them.
- Chat services you add load their own websites.
- The DoneWease account server, only once you sign in (without an account the app does not contact it): sign-in, licence activation, the vault and task sync (end-to-end encrypted) and open tracking (adds an invisible image to mail you send; off unless you turn it on).
- AI, only if you set it up: text is sent to the provider you choose (Claude, OpenAI, Gemini, GitHub Copilot, or your own server). Hiding personal information is on by default; it replaces values such as phone numbers, addresses, card numbers and known names, and can miss things. AI apps you connect can read your mail, contacts, tasks and notes.
- Downloads you start, such as the built-in local AI model (from Hugging Face).

## Report a problem

Open an issue in [GitHub Issues](https://github.com/tienhm0202/donewease/issues). Issues are public: do not include email content, passwords or other personal information.

## Credits and licence

DoneWease began as a fork of [Velo](https://github.com/avihaymenahem/velo), Copyright 2025 Velo Mail. DoneWease is developed independently and is not affiliated with or endorsed by the Velo project. Velo is a trademark of its owners.

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE). The package installs these two files and the licences of the third-party software it contains in `/usr/share/doc/done-wease/` (Linux), next to the program (Windows) or in `DoneWease.app/Contents/Resources` (macOS).
