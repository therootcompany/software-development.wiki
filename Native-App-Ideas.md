# Goal

Get a thing into the app store, even in a very oversimplified but unique form.

# Ideas

There's a number of specific use cases I have in mind.

I think the easiest one to tackle is Audiobook Player - it can work on Desktop and Mobile, have syncing of state and download URLs between devices, fetch data via File Browser, HTTPS, and SMB, authentication to sync files via API. There can be pro features. It's easy to scale up or down.

The one I'm most interested in is the Music Player. A scaled-down use case would be to build an app specifically for OC Remix, which is an attribution-licensed collection of video game music - everything from orchestral to 8-bit to metal to keyboard, and even country.


### Music Player

- Desktop
- Multi-Window
- Multi-Library (Christmas songs don't shuffle with metal)
- Resumable Playlists

### Audiobook Player

- Sync between Phone and Desktop
- Sleep after n chapters (Audible just added this, finally)

### Cast / AirPlay Alarm

- wake up the whole family by blasting the 5.1 AVR system

### Encrypted Notes

- synced across Phone and Desktop (Keychain Access / Password App / iCloud Passkey)

### Airplay NFC

- print cards with movie titles that the kids can tap to the iPad to play on TV
- like Yoto, but for the TV too

### Local LLM Chat

- table stakes stuff: chat history, choose model, URL and API key
- ability to read files

### ISO image burner

- like Raspberry Pi Imager
- login and sync download URLs between instances

### Bulk SMS Messenger

- likely using the URL + app-switch hack, to quickly message many people
- for messaging 100 people at church or work about an event

### Standalone Authenticator App

- Proton finally released one of these
- Sync between devices

### Server Status Monitor

- Ping
- CPU, RAM, Disk
- Load
- Use prescribed or templated JSON, for example:
  ```json
  {
    "status": "ok",
    "load": [4.3, 2.53, 2.89],
    "load_max": 8,
    "cpu": 346.95,
    "cpu_max": 800.0,
    "ram": "56mb",
    "ram_max": "1024mb",
    "disks": [
      "/": "3.54gb",
      "/_max": "8gb",
      "/mnt/storage": "22gb",
      "/mnt/storage_max": "100gb", 
    ]
  }
  ```
  ```json5
  // template-ish map
  {
    "<path>": "target:value:max_value"
    "status.code": "status:ok=200",
    "status.cpuinfo.percent": "cpu:percent:800",
    "status.memory": "ram:gb:2048",
  }
  ```
- SSH in Sandbox with ProxyCommand and JumpBox support
- Native SSH (no sandbox / download helper)
- Webhook for notifications (SMS, Email, etc)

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