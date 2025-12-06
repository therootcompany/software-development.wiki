# Goal

Get a thing into the app store, even in a very oversimplified but unique form.

# Ideas

There's a number of specific use cases I have in mind. I'll detail them a bit later but in very very short:

- Multi-Window, Multi-Library Music Player on Desktop (resumable playlists, christmas songs don't shuffle with metal)
- Audiobook Player with sync between Phone and Desktop (also: sleep after n chapters, which Audible just added, finally)
- Airplay Alarm (wake up the whole family by blasting the 5.1 AVR system)
- Encrypted Notes synced across Phone and Desktop (Keychain Access / Password App / iCloud Passkey)
- Airplay NFC (print cards with movie titles that the kids can tap to the iPad to play on TV)
- Ollama (local LLM) Chat (all of the ones that exist that I've tried - even paid - are pretty lackluster)
- ISO image burner (like Raspberry Pi Imager - nothing unique, except maybe syncable download URLs)
- Bulk SMS Messenger (likely using the URL + app-switch hack, to quickly message many people)
- Standalone Authenticator App (except that Proton literally released exactly what people have been wanting, yesterday)

I think the easiest one to tackle is Audiobook Player - it can work on Desktop and Mobile, have syncing of state and download URLs between devices, fetch data via File Browser, HTTPS, and SMB, authentication to sync files via API. There can be pro features. It's easy to scale up or down.

The one I'm most interested in is the Music Player. A scaled-down use case would be to build an app specifically for OC Remix, which is an attribution-licensed collection of video game music - everything from orchestral to 8-bit to metal to keyboard, and even country.

# Technologies

- Passkeys / Touch ID / Keychain
- App Settings
- Data Cache
- Concurrent network requests (downloads, API calls)
- Concurrent media use (e.g. crossfade, or playing a video and handling a UI bell)
- Multiple windows
- Requesting permissions to files and folders
- Taking files out of quarantine
- Running a privileged task
- Resume a table to its scroll position
- Capture screen or camera or something
- Resume a window/container to its last size
- Deep-linking
- Build for different environments (prod, dev)

## Linting

- General config, tools to use
- How to ignore false positive

## Apple

- Layout fundamentals (how to not be surprised)
- Privileged access vs Sandboxes
- iCloud sync

## Flutter

- Layout fundamentals (how to not be surprised)
- Theming
- Signal State management