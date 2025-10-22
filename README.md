[README_Version2.md](https://github.com/user-attachments/files/23060114/README_Version2.md)
```markdown
# MinimalWebViewApp — SMS → Telegram Forwarder + WebView

This project is a minimal Android app that:
- Loads a WebView pointing to https://digicelcom-postpaid.replit.app
- Provides Settings to enter a Telegram bot token and chat id (stored with EncryptedSharedPreferences)
- Registers an SMS BroadcastReceiver that forwards incoming SMS to the configured Telegram chat when enabled
- Uses OkHttp to call the Telegram Bot API

Security & Play Store warnings
- Do NOT commit your Telegram bot token or chat id to any public repository. If a token was posted publicly, revoke/rotate it immediately using @BotFather.
- You MUST obtain explicit user consent before forwarding users' SMS to external services. Display a clear consent screen and privacy policy to end users.
- Google Play has strict SMS/Call policy restrictions. Apps that handle SMS must meet the policy requirements (limited core use-cases). If you intend to publish on Play, ensure your app meets the required use-case and provides a permission declaration and privacy policy. Non-compliant apps may be removed from Play.
- The app stores Telegram credentials locally in EncryptedSharedPreferences; this helps protect them at rest but does not make them upload-safe — treat them like sensitive secrets.

Build & run
1. Open the project in Android Studio (recommended Arctic Fox or newer).
2. Add the appropriate signing properties to ~/.gradle/gradle.properties or CI secrets (the example gradle.properties in this repo must not include real secrets).
3. Install the app on a device. The app requests runtime SMS permissions; if you enable forwarding, the app will forward incoming SMS to the configured Telegram chat.

Files of interest
- MainActivity.kt — hosts the WebView and triggers permissions flow
- SettingsActivity.kt — UI to set bot token, chat id and enable/disable forwarding (stored encrypted)
- SmsForwardReceiver.kt — listens for incoming SMS and forwards them if enabled
- TelegramClient.kt — small OkHttp helper to call Telegram Bot API
- proguard-rules.pro — keep OkHttp classes required at runtime

Privacy & consent
- Before enabling SMS forwarding, make sure your app displays an explicit consent dialog explaining:
  - What data will be sent (full SMS contents, sender number)
  - Where it will be sent (Telegram bot/chat)
  - How long it will be stored
  - How users can opt-out and delete their data
- Comply with local laws and regulations for handling personal communications.

Notes
- This sample is intentionally minimal. Consider adding:
  - A visible consent screen and a link to a privacy policy.
  - Server-side relay if you don't want tokens in client apps.
  - Logging and delivery retry/backoff for network errors.

License: MIT
```
