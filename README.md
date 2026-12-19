# Muse Account Switcher for Android

Switch between multiple Muse accounts in one Android app. Each account gets its own WebView Profile (AndroidX WebKit MULTI_PROFILE), so cookies, local storage and service workers stay fully isolated and every account stays signed in.

The app never reads or stores cookie values; it only stores account names and profile IDs. Unofficial tool, not affiliated with Meta or Muse.

## Download

Get `muse-switcher-android-v1.2.1.apk` from Releases and install it (allow installs from your browser/files app if prompted).

## Use

1. Tap a tab at the top and sign in to that Muse account on muse.ai.
2. Tap another tab and sign in with a different account. They don't interfere; no sign-out needed.
3. Switch accounts by tapping tabs; page state is preserved.
4. Add more accounts with the + button; long-press a tab to rename it, clear its sign-in, or delete it.
5. Conversation attachments can be downloaded to the Download folder (v1.2.0+).

## Limitations

- This runs the muse.ai web app, not the official app UI; there are no push notifications.
- Requires Android System WebView with multi-profile support; the app warns if unavailable.
- Microphone/camera permission is requested only when the web app asks (voice/photo features), and can be denied.
- Uninstalling deletes all accounts' sign-in state.

Source code is in the Release source zip. SHA-256 of v1.2.1 APK: c957040a3ee52579b19d626e217143cf4ca11321f31b30a4ae760573cc047f1d
