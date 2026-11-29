<div align="center">

<img src="./assets/logo.svg" width="240" alt="YouTube Music and Last.fm logos" />

<h1>Last.fm for YouTube Music</h1>

<b>Last.fm scrobbling for the YouTube Music iOS app.</b>

Sends Now Playing and scrobbles to Last.fm from inside the app. Works alongside YTMusicUltimate.

<br />

[![Stars](https://img.shields.io/github/stars/marioparaschiv/lastfm-yt-music?style=for-the-badge&labelColor=0c0c0c&color=d51007)](https://github.com/marioparaschiv/lastfm-yt-music/stargazers)
[![iOS](https://img.shields.io/badge/iOS-14%2B-d51007?style=for-the-badge&labelColor=0c0c0c)](#requirements)
[![License](https://img.shields.io/badge/license-GPL--3.0-d51007?style=for-the-badge&labelColor=0c0c0c)](./LICENSE)

**[Download](https://github.com/marioparaschiv/lastfm-yt-music/releases/latest)** · [Features](#features) · [Building](#building)

</div>

## Contents

- **For Users:** [Features](#features) · [Scrobbling Rules](#scrobbling-rules) · [Settings](#settings)
- **For Developers:** [Requirements](#requirements) · [Building](#building) · [How It Works](#how-it-works)
- **Project:** [License](#license)

## For Users

### Features

| Feature          | Description                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------- |
| Now Playing      | Updates your Last.fm profile as soon as a track starts                                   |
| Scrobbling       | Follows the Last.fm rules for length and play time                                       |
| Offline queue    | Keeps scrobbles made offline and sends them once you're back online                      |
| Metadata cleanup | Strips tags like `(Remastered)` and `(Official Video)`, and splits `Channel - Song` titles |
| MusicBrainz      | Optionally fixes artist and track capitalization                                         |
| Companion mode   | Injects next to YTMusicUltimate without crashing on launch                               |

### Scrobbling Rules

- Tracks must be longer than **30 seconds**.
- A track scrobbles after **50% of its length or 4 minutes**, whichever comes first.
- Only time actually played counts. Pauses and forward seeks don't.
- Offline scrobbles go to `Documents/lfm_scrobble_queue.plist`. They're sent oldest first, 50 at a time. Anything older than 14 days is dropped.

### Settings

Open the YouTube Music account menu and tap **Last.fm Scrobbler**.

| Setting                | What it does                                                               |
| ---------------------- | -------------------------------------------------------------------------- |
| Enabled                | Turns scrobbling on or off                                                 |
| Prefer oEmbed Metadata | Uses English titles from YouTube oEmbed instead of localized ones          |
| Regex Title Cleanup    | Removes tags from titles. Edit the list under **Regex Filters**            |
| Artist/Title Split     | Fixes tracks where YouTube passes the uploader as the artist               |
| MusicBrainz Correction | Looks up canonical capitalization. Needs a contact email                   |
| API Credentials        | Overrides the built-in API key. Saving signs you out                       |

## For Developers

### Requirements

- A Last.fm API key and shared secret. [Create one here](https://www.last.fm/api/account/create) with callback URL `http://localhost:3000`.
- [Theos](https://theos.dev) for local builds, or GitHub Actions with repository secrets.

### Building

Default build (companion mode, for use with YTMusicUltimate):

```bash
make clean package FINALPACKAGE=1 \
  LASTFM_API_KEY=your_api_key \
  LASTFM_API_SECRET=your_api_secret
```

The rootless `.deb` lands in `packages/`.

Standalone build, only when injecting **without** YTMusicUltimate:

```bash
make clean package FINALPACKAGE=1 \
  SIDELOAD_FIXES=1 \
  LASTFM_API_KEY=your_api_key \
  LASTFM_API_SECRET=your_api_secret
```

With GitHub Actions:

1. Add `LASTFM_API_KEY` and `LASTFM_API_SECRET` under **Settings > Secrets and variables > Actions**.
2. Push to `main`, or run **Build and Release Tweak** from the **Actions** tab. It builds the `.deb` and publishes a release.

### How It Works

- **Player state:** reads `contentVideoID`, `currentVideoMediaTime` and `currentVideoTotalMediaTime` from `YTPlayerViewController`, with selector checks and `MLHAMPlayerItem` state hooks.
- **Metadata:** reads track, artist, album and duration from `MPNowPlayingInfoCenter` first, which handles featured artists and uploaded tracks. Falls back to YouTube's oEmbed API.
- **Network:** every request runs on a serial background queue (`com.lfm.net`).
- **Companion mode:** `optional/Sideload.x` is left out by default, so keychain and bundle ID selectors aren't hooked twice next to YTMusicUltimate.

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).
