# OneSpace Workspace

**AI coding agents, a SQL client and an API client in one free desktop app for Windows, macOS and Linux.**

[Website](https://onespaceapp.net/en/) · [Download](https://onespaceapp.net/en/download/) · [Getting started](https://onespaceapp.net/en/guides/getting-started/) · [Español](README.es.md)

![Codex and Claude Code side by side in OneSpace, each in its own panel, with sample conversations](images/agents.png)

OneSpace runs the Codex, Claude Code and OpenCode clients installed on your computer, each in its own panel with its own conversation and working folder. Your databases, API requests, files and notes are in the same window.

This repository hosts the installers and their signatures. It does not contain the source code.

## Download

| System | Get it |
|---|---|
| Windows 10 and 11, x64 | [Microsoft Store](https://apps.microsoft.com/detail/9nnscc56rds8) or the `-setup.exe` from the [latest release](https://github.com/aarweb/onespace-releases/releases/latest) |
| Linux x64 | `.tar.gz` from the [latest release](https://github.com/aarweb/onespace-releases/releases/latest) |
| macOS, Apple Silicon | `.dmg` from the [latest release](https://github.com/aarweb/onespace-releases/releases/latest). [Allow it the first time](#macos) |

OneSpace is in beta and new versions come out often. To use agents, install and sign in to each provider's client first. OneSpace does not include them, and usage counts against your own account.

## What you can do with it

- **Run coding agents in parallel.** Give each panel a task and a folder, then review the recorded changes before you commit. If two agents will edit the same repository, create a Git worktree for each one. [How it works](https://onespaceapp.net/en/parallel-coding-agents/)
- **Use Claude Code without the terminal.** Read formatted replies, paste screenshots and pick up saved conversations. [Claude Code in OneSpace](https://onespaceapp.net/en/claude-code-gui/)
- **Query databases.** PostgreSQL, MySQL, MariaDB, SQLite, SQL Server, Oracle, H2, MongoDB and Neo4j.
- **Test APIs.** HTTP, GraphQL, WebSocket and gRPC, with import for Postman collections and OpenAPI definitions.
- **Automate tasks.** Combine queries, HTTP requests and agents in a visual workflow, and run it on demand or on a schedule. [Example: a scheduled PostgreSQL report](https://onespaceapp.net/en/scheduled-postgresql-report/)
- **Work with files and servers.** SFTP, FTP, WebDAV and S3 transfers, plus RDP and VNC sessions.

There is also a code editor, Markdown notes, a browser, a calendar, mail and access to password managers such as Bitwarden and 1Password.

![A OneSpace workflow that reads sales from PostgreSQL, asks an agent for a summary and waits for a manual review](images/workflows.png)

## Privacy

API requests, database queries and messages to agents go from your computer to the destination you configured, not to OneSpace servers. Agent clients send your instructions and context to their own provider. [Security and privacy](https://onespaceapp.net/en/guides/security/)

## Performance

We publish our lab timings against DBeaver, Postman and WinSCP, with the method and the cases where OneSpace is slower. [See the measurements](https://onespaceapp.net/en/performance/)

## Install

### Windows

Run `OneSpace-*-windows-x64-setup.exe`. The GitHub installer is not signed by Microsoft yet, so SmartScreen warns about an unknown publisher. After [verifying the file](#verify-your-download), choose **More info → Run anyway**.

### Linux

```sh
tar -xzf OneSpace-*-linux-x64.tar.gz
./OneSpace-Beta/start-beta.sh
```

You need a desktop session with GTK3, NSS, ALSA and GBM.

### macOS

Open the `.dmg` and drag OneSpace to Applications. It needs an M1 or later.

The app is not notarized by Apple, so macOS blocks it the first time:

1. [Verify the file](#verify-your-download) and open OneSpace. macOS says it cannot verify the app.
2. Close the alert. Do not move the app to the Trash.
3. Go to **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway**.
4. Confirm. macOS may ask again when you install a new version.

See [Apple's instructions](https://support.apple.com/en-us/102445).

If macOS says OneSpace is damaged, you have version 0.1.0-beta.526 or earlier. Download the [latest release](https://github.com/aarweb/onespace-releases/releases/latest).

## Verify your download

Download `SHA256SUMS`, `SHA256SUMS.asc` and `onespace-release-signing.pub.asc` from the same release as your installer, into the same folder.

First check the signature:

```sh
gpg --import onespace-release-signing.pub.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

GPG should report a good signature from this key. It also warns that the key is not certified, which is normal for a key you have just imported.

```
FC50 9615 2F0B 8505 CDF7  312A 38C6 A603 3FCF 75A4
```

Then check the installer:

```sh
# Linux
sha256sum --ignore-missing -c SHA256SUMS

# macOS
shasum -a 256 --ignore-missing -c SHA256SUMS
```

```powershell
# Windows: compare the result with the line in SHA256SUMS
Get-FileHash .\OneSpace-*-setup.exe
```

## Feedback

Found a bug or missing something? [Open an issue](https://github.com/aarweb/onespace-releases/issues) with your OneSpace version and operating system.

OneSpace is an independent app. It is not made or endorsed by Anthropic, OpenAI or the other companies mentioned here.
