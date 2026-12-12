# Twitch Follow Bot

A Windows desktop application for automated Twitch follow campaigns using OAuth tokens. Features a modern interface, flexible delivery pacing, Discord account linking, and real-time session telemetry — all packed into a single `.exe`.

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20EXE-2f81f7?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Lunarterboost/Twitch-Follow-Bot/releases/tag/TwitchFollowBot)

![Twitch Tool Preview](screenshot-panel.webp)

---

## Features

* **Campaign Setup:** Enter any target Twitch channel URL or `@handle`, set the follower count, and configure action delays (minimum 500 ms).
* **Delivery Modes:** Choose between **Gradual** delivery for steady pacing or **Instant burst** for rapid execution.
* **Built-in Daily Limits:** Track usage with automatic caps (up to 500 followers per channel and 1,000 daily).
* **Real-Time Telemetry:** Monitor delivered count, target progress, and current action pace live during active campaigns.
* **Discord Integration:** Link your Discord account directly inside the app to authorize and manage campaigns.
* **Standalone Windows App:** Distributed as a single `.exe` file with no Python, Node.js, or external dependencies required.
* **Upcoming Modules:** Built-in framework for **Twitch Views** and **Twitch SpamBot** (coming soon).

---

## Install & Usage

1. Download `twitch tool.exe` from the [release page](https://github.com/Lunarterboost/Twitch-Follow-Bot/releases/tag/TwitchFollowBot).
2. Run `twitch tool.exe` on Windows.
3. Click **Connect a Discord account** in the top bar to link your profile.
4. Enter your target channel, adjust the follower count, delay, and delivery mode, then click **Start campaign**.

---

## Privacy & Data

* Local settings, session states, and imported token data are stored locally on your machine.
* The application communicates directly with Twitch and Discord services without exposing credentials to third-party servers.

---

## Disclaimer

> Use only accounts you own or are authorized to manage, and follow [Twitch's Terms of Service](https://twitch.tv) and Developer Services Agreement. This is an independent project and is not affiliated with Twitch.

---

## Support

Questions, bug reports, or updates:
* **Discord:** [discord.gg/muNEd7r4D](https://discord.gg/muNEd7r4D)
* **Issues:** Open an issue in the [Phantomshiclimb/Twitch-Follow-Bot](https://github.com) repository.

---

## License

See [`LICENSE`](LICENSE). If no license file is present, all rights are reserved.
