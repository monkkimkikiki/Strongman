# Bulk Note (Strongman)

Personal Android workout tracker using Android WebView and HTML/JavaScript. Workout sets, routines, rest timers, nutrition, body weight, and history are stored locally; backup and restore are supported.

This is a clean public source snapshot for portfolio review. Signing credentials, personal records, release automation and historic commits are excluded. No signed APK is distributed here.

## Development

- `app/src/main/assets/index.html`: application UI and data logic.
- `app/src/main/java/com/bulknote/app/MainActivity.java`: Android WebView wrapper.
- `app/build.gradle`: Android build configuration.

Open in Android Studio for a local debug build; keep production signing configuration and keys local. A debug build may not replace an installation signed with another key. Back up existing app records before changing installations.

## Next steps

Explore Grok-assisted workout log analysis and AI coaching. This is a planned experiment, not a shipped Grok integration.
