---
title: chromecast-wallpaper
summary: Puts a wallpaper (an image or a color, with optional text) on the TVs in my house, cast for right now and kept in a Google Photos album for the TV's screensaver.
keepCase: true
status: done
links:
  - label: App homepage
    href: /oscar-wallpaper/
  - label: Privacy policy
    href: /oscar-wallpaper/privacy.html
  - label: Code
    href: https://github.com/baron-hines/chromecast-wallpaper
tags: [home-server, python, google-photos, chromecast]
---

A small command-line tool on my home server for putting something on the TVs: a photo, a solid color, or a message like "Dinner's ready". It's [open source](https://github.com/baron-hines/chromecast-wallpaper) now; it started as part of the [oscar](https://github.com/baron-hines/oscar) home server and still runs there.

```mermaid
flowchart LR
  cli["wallpaper set"] --> render["Renders a<br/>4K image"]
  render -- "cast, on screen now" --> tv["TV"]
  render -- "upload" --> album[("A Google Photos<br/>album per TV")]
  album -. "screensaver,<br/>when idle" .-> tv
```

## How it works

- **It renders the image** at 3840×2160 with Pillow: the picture or color, plus text with a choice of size, color, position and backdrop. Every command is a dry run until `--apply`, which renders a preview to check first.
- **Casting puts it on screen right away**, using [catt](https://github.com/skorokithakis/catt) over the home network. It isn't permanent: the streamer drops a cast after anywhere from a few minutes to most of an hour, and anyone casting something else replaces it.
- **The album keeps it there.** Each TV has its own Google Photos album holding only the current wallpaper, and the TV's ambient screensaver shows that album whenever it's idle.
- **It leaves room for the screensaver's overlays.** Ambient mode draws the device name, the weather and clock, and the album name on top of the photo. The tool puts soft dark boxes behind those spots, so they stay readable on a bright image.

## Why it has public pages

Google only lets an app keep a sign-in for more than a week once it's published, and publishing needs a homepage and a privacy policy on a domain the app controls. Those are the two pages linked above. The app uses Google Photos with access limited to what it creates itself: its own albums and the images it uploads. It can't see the rest of the library.

## What we learned about Google

Almost none of how Google TV ambient mode and the Photos API behave with an app like this is written down anywhere. These came from trying it:

- **A cast doesn't last.** A cast is meant to show the picture right away, not keep it there. Measured on 2026-11-22 with both TVs in standby, it lasted anywhere from 2 to 40 minutes before the streamer went back to sleep and dropped it. That's the streamer's own sleep, not a timeout on the tool's side; it wasn't measured with the TV on. So "stop" can only end a cast that's still showing the wallpaper; if something else has taken over the TV, it's left alone.
- **Ambient mode needs at least four different photos, and curation off.** With curation on, Google filters the album's images out and shows its stock photos instead. With one, two or three photos it still falls back, and four works. Near-identical photos count as one: five copies of the same picture, differing only in bytes nobody can see, failed. So the tool uploads two copies of the current wallpaper with different invisible bytes, but that alone isn't enough; the album needs the earlier wallpapers too.
- **Google Photos dedupes byte-identical uploads.** The same wallpaper in both rooms' albums is one photo in the library, named after whichever room uploaded it first. So the album checks can show one room's filename in the other room's album.
- **The API can't delete.** It can take a photo out of an album, but the photo stays in the library until someone trashes it on the Google Photos site. "Clear" empties the album, not the library.
- **It only writes to albums it created.** An album made by hand, even with the same name, can't be written to by the app.
- **The TV side drifts too.** The choice of album has to be re-checked after changing it (curation can turn itself back on), and the screensaver's overlays move a little over time — the album name's left edge was seen from 0.023 to 0.036 of the frame width, probably to avoid burn-in — so the dark boxes behind them are sized for that range, not for one photo.

The exact commands and setup steps are in the [repo's README](https://github.com/baron-hines/chromecast-wallpaper); the findings above are what the code is built around.
