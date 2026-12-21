![Bannon at the Aether Brew Café](images/banner.png)

# Aether Brew Linkpearl

**Grand Opening Edition · Windows · Dalamud API 15**

The kettle’s on. Take your Eorzean conversations to the couch.

Linkpearl connects your phone’s browser to your running game. Read tells, follow Free Company chat and send a reply while you’re away from your desk. Your PC needs to stay awake with your character logged in.

> This unofficial plugin is unaffiliated with Square Enix. [Square Enix prohibits third-party tools](https://na.finalfantasyxiv.com/lodestone/topics/detail/36c4d699763603fadd2e61482b0c5d56cb2e4547) and using them can put your account at risk. Only install plugins from sources you trust.

**[Read the beginner’s guide (PDF)](Linkpearl-Beginners-Guide.pdf)** · [Download the PDF](https://raw.githubusercontent.com/BannonCore/Linkpearl-Releases/main/Linkpearl-Beginners-Guide.pdf)

Start on page 2 for installation or page 3 for pairing. If Windows says **Access is denied**, go to page 6. If Linkpearl says **Listening** but your phone cannot connect, see page 7.

## Install from Dalamud

1. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**.
2. Paste this address, press **+**, enable the repository and save.

```text
https://github.com/BannonCore/Linkpearl-Releases/releases/latest/download/repo.json
```

3. Open `/xlplugins`, refresh and install **Aether Brew Linkpearl** by Bannon Core.
4. Type `/linkpearl` to open Bannon’s Counter. Choose the PC address on your trusted home network and start pairing.
5. Scan the QR on your phone. Tap **Request approval on PC** and compare all six digits before approving.

[Installation and chat guide (PDF)](Linkpearl-Beginners-Guide.pdf) · [Release notes](https://github.com/BannonCore/Linkpearl-Releases/releases/latest)

If you used a development build, back up your settings and disable the development copy before installing here. Keep the repository enabled for future updates. Your Dalamud update settings determine when updates install.

## On the phone

| Conversations | Private tell | Appearance |
|---|---|---|
| ![Inbox](images/Inbox.png) | ![Chat](images/Chat.png) | ![Themes](images/Appearance.png) |

Screenshots use the offline demo and sample conversations.

## Around the café

| Feature | How to use it |
|---|---|
| Conversations | Chat in tells, FC, Party, Say, Linkshells and Cross-world Linkshells. Check the recipient before sending. |
| Friends | Follow FC announcements. Use **Refresh friends** to request an update for other friends, up to once a minute. Cached status can lag. |
| Appearance | Pick an illustrated background, a character portrait and a different emblem for each channel. |
| Sounds | Choose separate chimes for tells, FC chat, logins and logouts. Keep the page open. Use **Test notification sound** if the browser blocks playback. |

## Keep your session private

LAN pairing uses unencrypted HTTP. Anyone able to intercept local traffic could read chat or credentials. Only use your own trusted home network. Never forward the port or expose the listener publicly. Every approved phone can read and send supported messages. Select **Revoke** to remove a device or **Stop until next login** to end the session.

Linkpearl keeps a limited in-memory chat history on the PC during a session. Browser preferences and optional contacts can stay on the device. Do not share personal backup files, log excerpts with conversations or screenshots containing pairing codes.

## Troubleshooting

- **Phone cannot connect** — Check the full address and port, Windows private network profile and guest Wi-Fi isolation. The setup guide includes scoped firewall instructions.
- **No alerts** — Try **Test phone alert** on the PC. Acknowledgement confirms the phone received the test. Check media volume and sound settings separately.
- **Missing friend changes** — Open the Friends List in game if the cached list remains stale. FC announcements currently require English messages.

[Report a problem](https://github.com/BannonCore/Linkpearl-Releases/issues) with the plugin version and steps to reproduce. Remove names, addresses, codes and private chat first.

*Bannon Core · Aether Brew Café*
