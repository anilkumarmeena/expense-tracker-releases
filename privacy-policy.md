# 🔒 Expense Tracker — Privacy Policy

> **In one line: your financial data never reaches us.** Expense Tracker reads your bank messages on your own devices, keeps them in an encrypted database there, and has no server, no account, no analytics and no ads.

*Last updated: 7 December 2026*

---

## What the app reads, and where it goes

| Source | What is read | Where it goes |
|---|---|---|
| 📨 **Bank SMS** (Android: the SMS inbox · iPhone: messages you hand over through a Shortcuts automation · Mac: the Messages app) | Messages from **business senders** such as `VM-HDFCBK`. Messages from people are skipped | **Only into the encrypted database on that device** |
| 📧 **Gmail** (optional, only if you connect it) | Bank, card, wallet and UPI-app alert emails, **read-only** | Straight from Google to your device. Never to us |
| 🍎 **Apple Mail** (Mac only, optional) | Bank, card, wallet and UPI-app alert emails already on your Mac | Only into the encrypted database on your Mac |
| 📲 **UPI app files** (optional) | Statements you download from a UPI app (PhonePe, Paytm, Google Pay, BHIM) and receipt screenshots, **only the files you pick**. Screenshot text is read on the device by its own text recognition (Apple Vision on Mac and iPhone; Google's on-device text recognition on Android) | Only into the encrypted database on that device |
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
| **Hugging Face** (`huggingface.co`) | Only if you turn on **On-device AI**: to download the AI model once | Your IP address, as with any download. Nothing of yours is uploaded |
| **Your own paired device** | Syncing over your Wi-Fi | Sealed data only that device can open |

## Gmail and Google user data

If you connect Gmail, the app asks Google for **read-only** access (`gmail.readonly`) and uses it **only** to turn your bank, card, wallet, UPI-app and investment alert emails into transactions **on your device**.

| | What happens to Google user data |
|---|---|
| 📥 **Access** | The app searches your mailbox only for mail from a fixed list of bank, card, wallet and investment senders. For those emails it reads the sender, subject, date, message ID, the text of the message and the names of any attachments (not their contents). It never reads other mail, contacts or settings, and never sends, changes, labels or deletes mail |
| ⚙️ **Use** | Only to show you your own transactions (amount, merchant, account, date), and the alert each one came from. Emails are read by fixed rules on your device and, only if you turn on **On-device AI**, by an AI model that runs on your device (see below). Nothing else: no advertising, no profiling, no credit or lending decisions |
| 🔁 **Sharing** | **None.** Emails go straight from Google to your device. They're never sent to the developer or any third party, never sold, and never read by a human. The only copy that leaves the device is to **your own paired devices**, directly over your own Wi-Fi and end-to-end encrypted |
| 🔒 **Protection** | Downloaded over HTTPS, stored only in the app's encrypted database (SQLCipher, AES-256) whose key is kept in your device's Keychain or Keystore. The Google sign-in token is stored in the same Keychain or Keystore |
| 🗓️ **Retention and deletion** | Emails and the transactions made from them stay on your device until you delete them. **Disconnect Gmail** (Health → Gmail → Disconnect) revokes the app's access with Google and deletes the sign-in token; **Delete all data** (Settings → Your data) erases every stored email and transaction and the database key, and also disconnects Gmail the same way. Uninstalling the app on a phone does the same |
| 🤖 **AI and machine learning** | **On-device AI is off by default.** If you turn it on (Settings → On-device AI), a model downloaded once to your device reads your bank messages and alert emails, Gmail included, **on that device only**: to understand alerts the fixed rules don't, to sort payees into categories and to write your monthly summary. Its answers are shown to you as such and can be undone. Google user data is **never** used to develop, improve or train AI or machine-learning models (the model is never trained or changed by your data), is never sent to any AI service, and never leaves your device |

Expense Tracker's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the **Limited Use** requirements.

## Your control

| You want to… | How |
|---|---|
| **See everything** | It's all in the app; there is nothing anywhere else |
| **Export** | Activity → **Export** (Excel or CSV), or **Backup** (encrypted with a passphrase you choose) |
| **Delete everything** | Settings → Your data → **Delete all data** removes the database and its key from that device and disconnects Gmail (Google is asked to revoke access). Files you saved yourself (exports, backups, reports) and a paired device's own copy stay until you delete them. Deleting the app does the same on a phone |
| **Stop SMS or email reading** | Turn off SMS permission or the Shortcuts automation, or disconnect Gmail, at any time |

## Children

Expense Tracker is not directed at children under 13 and does not knowingly process their data.

## Changes

If this policy changes, the new version will be posted here with a new date. Because the app has no server, a change can never give anyone access to data already on your device.

## Contact

Questions or requests: [open an issue](https://github.com/anilkumarmeena/expense-tracker-releases/issues). Please don't include bank messages or account details.
