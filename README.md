# Music Sync: support

Music Sync copies your Spotify liked songs, saved albums and playlists to your Apple Music library, on iPhone and Mac.

- [Privacy policy](privacy.md)
- A question or a problem: [open an issue](https://github.com/aouicher/music-sync-support/issues/new). Say what you did, what you expected and what the app showed. Don't post your Spotify Client ID or anything personal.

The app's own Help screen (More › Help on iPhone) covers the setup step by step, with pictures.

## What you need

- A Spotify Premium account. Spotify only lets a Premium account create the Client ID the app asks for.
- An Apple Music subscription, with Sync Library turned on in Settings › Apps › Music.

## Common questions

**Spotify says "INVALID_CLIENT: Invalid redirect URI".**
The redirect URI of your Spotify app is missing or misspelt. It must be exactly `musicsync://callback`, and the form must be saved.

**Spotify says "INVALID_CLIENT: Invalid client".**
The Client ID is not the right one. Copy it again from your Spotify app's page, with no space before or after.

**I approve on Spotify's page, and the app lists nothing.**
You are signed in to Spotify with another account than the one that created the Client ID, or without Premium.

**Apple Music is not "Ready".**
The line names what is missing: no subscription, Sync Library turned off, or access not allowed. Fix it, then come back to the app.

**Some songs are listed as missing.**
Apple Music doesn't carry them, or carries them under another title. The Missing screen lets you search for another version, and each sync looks for them again.

**A sync stopped when I left the app.**
iOS stops an app soon after it leaves the screen. Keep Music Sync open during a sync; the next one picks up where it stopped.

**I bought the full version and the app says "Free version".**
Tap Unlock everything, then Restore Purchase, signed in with the Apple Account that made the purchase.

**How do I get a refund?**
Purchases are handled by Apple: ask at [reportaproblem.apple.com](https://reportaproblem.apple.com).

Music Sync is not affiliated with Spotify or Apple.
