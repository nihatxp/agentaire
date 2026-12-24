<div align="center">

# Agentaire

Run AI chat sites in a window and let them use your PC, with your approval.

[![Release](https://img.shields.io/github/v/release/nihatxp/agentaire)](https://github.com/nihatxp/agentaire/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/nihatxp/agentaire/total)](https://github.com/nihatxp/agentaire/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue)
![License](https://img.shields.io/badge/license-free%20to%20use-blue)

<img src="images/01-demo.gif" width="800" alt="ChatGPT is asked to move PDF files, Agentaire asks for approval, and the files are moved">

<sub>Waiting time is cut. Recorded with autonomous mode on.</sub>

</div>

## About

Agentaire is a Windows app that opens AI chat sites such as ChatGPT, Gemini and Claude
in a single window and gives them access to your computer. You can ask the AI to find a
file, run a command, list what is installed or clean up a folder. Agentaire carries it
out and returns the result to the chat.

## Features

- Works with ChatGPT, Gemini, Claude, Copilot, DeepSeek and Le Chat.
- Starts read-only and sees a single folder. You add folders and allow changes yourself.
- Shows the exact command and asks before it runs. A short list of harmless commands, such as `whoami`, runs without asking. You can turn that off.
- Optional autonomous mode, off by default. The AI can then read files in the allowed folders without a click. Changes and commands still ask.
- Browser profiles, password managers and SSH keys are always blocked.
- 20 languages, with right-to-left layout for Arabic and Persian.

## Install

Download the `.msi` file from the [latest release](https://github.com/nihatxp/agentaire/releases/latest) and run it.
There is also a portable `.zip` if you prefer not to install.

Requirements: Windows 10 or 11, 64-bit.

The installer is not code-signed yet, so Windows SmartScreen shows an "unknown publisher"
warning. Choose **More info**, then **Run anyway**. You can [check the file](#checking-the-download) first.

## Getting started

1. Open Agentaire and sign in to an AI site.
2. Press **New chat**. The chat is connected to your PC automatically. In a chat that is already open, press **Connect to PC**.
3. Go to **Settings > Permissions** and add the folders the AI may use. It starts with `Documents\Agentaire` only.
4. To let it change files or run commands, turn off **Read-only mode** on the same page and switch on what you need.
5. Ask for something, for example "Move the PDFs in my Downloads folder into a new folder". Read the approval window, then choose **Run** or **Deny**.

**Emergency stop** in Settings stops everything at once.

## Screenshots

| | |
|---|---|
| <img src="images/02-approval.png" width="380" alt="Approval window"> | <img src="images/03-permissions.png" width="380" alt="Permissions page"> |
| <img src="images/04-dashboard.png" width="380" alt="Dashboard with recent operations"> | <img src="images/01-languages.gif" width="380" alt="Switching the interface language"> |

## Privacy

Agentaire has no account and no telemetry, and sends nothing to its developer.

What the AI reads does leave your PC. File contents, command output and system
information go to the AI site you are chatting with, under that site's own privacy terms.
A connected chat also receives your Windows user folder path, your drives and the list of
allowed folders.

At start-up and every few hours the app downloads a small signed status file from GitHub.
It tells the app whether this version may still be used or needs an update, and it can
lock the app. The request carries nothing about you or your PC. If the file cannot be
reached for 14 days, the app locks until it is online again.

## Checking the download

Every release has a `SHA256.txt` file. Compare it with the file you downloaded:

```powershell
Get-FileHash .\Agentaire-2.4.7-Setup.msi
```

If the two values differ, do not run the file.

VirusTotal results for the 2.4.7 installer: [0 of 61 scanners flagged it](https://www.virustotal.com/gui/file/f3105a9d94fd792c5a1217e6b64a17223ded3377e076730ae41538a4704b1ca2)
on 24 December 2026.

## FAQ

**Why does it need access to my PC?**
That is what it is for. It only reaches the folders you allow.

**Does it need administrator rights?**
No. It installs for your user only and runs without administrator rights.

**How do I remove it?**
Uninstall it from Windows **Settings > Apps**. Settings, history and sign-ins are kept in
`%LOCALAPPDATA%\Agentaire`. Delete that folder too if you want nothing left.

**Can an AI site limit my account?**
You use each site with your own account. Some sites restrict automated use, so check their terms.

**Where do I report a problem?**
Open an [issue](https://github.com/nihatxp/agentaire/issues). Issues are public, so leave out anything private.

## License

Agentaire is free to use, for personal and commercial use. It is not open source, and the
installer should only be downloaded from this repository. See [LICENSE](LICENSE).

Copyright 2026 nihatxp.
