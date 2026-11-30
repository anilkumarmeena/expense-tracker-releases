# 🔒 Expense Tracker — Privacy Policy

> **In one line: your financial data never reaches us.** Expense Tracker reads your bank messages on your own devices, keeps them in an encrypted database there, and has no server, no account, no analytics and no ads.

*Last updated: 29 November 2026*

---

## What the app reads, and where it goes

| Source | What is read | Where it goes |
|---|---|---|
| 📨 **Bank SMS** (Android: the SMS inbox · iPhone: messages you hand over through a Shortcuts automation · Mac: the Messages app) | Messages from **business senders** such as `VM-HDFCBK`. Messages from people are skipped | **Only into the encrypted database on that device** |
| 📧 **Gmail** (optional, only if you connect it) | Bank and card alert emails, **read-only** | Straight from Google to your device. Never to us |
| 🍎 **Apple Mail** (Mac only, optional) | Bank and card alert emails already on your Mac | Only into the encrypted database on your Mac |
| ✍️ **What you enter** | Your name, budgets, categories, notes, fixes | Only into the encrypted database |

**We collect nothing.** No personal data, financial data, usage data, crash reports, device identifiers or location is ever sent to the developer or to any third party.

## How your data is protected

| | |
|---|---|
| 🔐 **Encrypted at rest** | The database is encrypted (SQLCipher, AES-256). Its key lives in the **iOS/macOS Keychain** or the **Android Keystore** and never leaves the device |
| 👆 **Locked** | The app asks for Face ID, Touch ID, fingerprint or your device passcode |
| 🔄 **Syncing your own devices** | If you pair your phone with your Mac, they talk **directly over your own Wi-Fi**. Every message between them is sealed (XChaCha20-Poly1305) with a key only those two devices share |
| 🙅 **No tracking** | No analytics, advertising or tracking SDKs, and no account to sign up for |

## Connections the app makes

The app only contacts these services, and only for the reason given:

| Service | Why | What it sees |
|---|---|---|
| **Google** (`accounts.google.com`, `gmail.googleapis.com`) | Only if you connect Gmail: to sign in and read bank alert emails | Your Google sign-in, as with any Google app |
| **GitHub** (Mac app only) | To check for and download app updates | Your IP address, as with any download |
| **Your own paired device** | Syncing over your Wi-Fi | Sealed data only that device can open |

## Gmail and Google user data

If you connect Gmail, the app asks Google for **read-only** access (`gmail.readonly`). It uses that access **only** to find bank, card and wallet alert emails and turn them into transactions **on your device**.

Expense Tracker's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the **Limited Use** requirements:

- Gmail data is used only for the feature you see: listing your own transactions.
- It is **never** transferred to the developer or anyone else, used for advertising, sold, or read by a human.
- You can disconnect at any time (**Health → Gmail → Disconnect**). This revokes the app's access with Google and deletes the stored sign-in from your device.

## Your control

| You want to… | How |
|---|---|
| **See everything** | It's all in the app; there is nothing anywhere else |
| **Export** | Settings → **Export** (Excel or CSV), or **Backup** (encrypted with a passphrase you choose) |
| **Delete everything** | Settings → Your data → **Delete all data** removes the database and its key from that device. Deleting the app does the same on a phone |
| **Stop SMS or email reading** | Turn off SMS permission or the Shortcuts automation, or disconnect Gmail, at any time |

## Children

Expense Tracker is not directed at children under 13 and does not knowingly process their data.

## Changes

If this policy changes, the new version will be posted here with a new date. Because the app has no server, a change can never give anyone access to data already on your device.

## Contact

Questions or requests: [open an issue](https://github.com/anilkumarmeena/expense-tracker-releases/issues). Please don't include bank messages or account details.
