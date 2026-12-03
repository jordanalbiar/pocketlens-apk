![PocketLens logo](pocketlens-logo.webp)

# PocketLens

> *Take photos without opening your phone.*

PocketLens is the cover camera app for the Motorola Razr 2026. It puts the camera on your widgets, so you take photos and videos from the cover screen without opening a camera app. Photos save to Pictures/CoverCam on your phone.

Website: [jordanalbiar.github.io/pocketlens](https://jordanalbiar.github.io/pocketlens/) (served by GitHub Pages from the [pocketlens repo](https://github.com/jordanalbiar/pocketlens)).

---

## In one line

Your pocket camera. Tap a widget button, the photo is taken, and the camera app never opens.

## What it does

| Area | What you get |
| ---- | ---- |
| **Photo** | One tap takes a photo, blind, from the widget. The button flashes yellow while it takes. |
| **Burst** | One tap takes a burst of photos, 3, 5, 10, 20, 50, or 100, with a time between shots of 0.3, 0.5, 1, 2, or 3 seconds. Each burst shot focuses on its own, and the burst keeps shooting in the background while you use your phone. |
| **Focus wait time** | A setting for how long each burst shot waits for focus before it fires anyway: 0.2, 0.4, 0.7, or 1.0 seconds. Short for fast bursts, long when you want it sharp. |
| **Rapid Burst** | A one button widget. One tap takes 10 fast photos with autofocus. |
| **Record** | One tap starts video, one tap stops it. The record button is green while recording and blue when it is not. No camera app opens, and no notification shows while recording. |
| **Live** | A live view of what the camera sees, refreshing about twice a second. Tap to start it, tap again to stop it. |
| **Photos** | Scroll through your taken photos with left and right arrows. Tap a photo to open it in your gallery. |
| **Mini** | A small widget with just three buttons: photo, burst, record. |
| **Settings on the widget** | Autofocus on or off, brightness (EV) up or down, flash on or off, and a diagnostics button that copies a full report you can paste to the developer. |
| **Counts and log** | Small text under the buttons shows how many photos and videos you have made, with a live log of actions under that. |

## Screenshots

![Illustration of the six PocketLens widgets on the home screen](screenshots/widgets-illustration.webp)

Illustration of the six widgets on the home screen.

## Download

**[Download PocketLens v2.8 (APK, 71 KB)](https://github.com/jordanalbiar/pocketlens-apk/raw/main/cover-camera-v2.8.apk)**

Hosted on GitHub, github.com/jordanalbiar/pocketlens-apk. Install it over any older version.

## Quick start

1. Download the APK above and open it on your Razr. Allow installing from that source if your phone asks.
2. Close the phone and open the Widgets panel on the cover screen. Add the PocketLens widgets you want.
3. Tap PHOTO to take a photo, BURST for a burst, REC to start and stop video. Photos and videos land in Pictures/CoverCam.

That is the whole install. No account, no server, no sign in.

## Requirements

| | Minimum | Recommended |
| ---- | ---- | ---- |
| Phone | Motorola Razr 2026 | Motorola Razr 2026 |
| Android | 16 | 16 |

The cover screen is only the active display while the phone is closed. While the phone is open, the cover is off and the widgets run on the main screen.

## The honest limits

- A widget cannot show a live camera preview by itself, so the Live widget is a still image refreshed about twice a second, not smooth video.
- The burst keeps shooting in the background, but the camera is one client at a time: taking a photo or a burst stops the live view first, and it comes back after if it was on.
- Builds here are verified on the developer side only. Your phone is the field test, so if a version behaves differently there, the diagnostics button gives the report to send back.

## Contributing

PocketLens is built by Jordan Albiar, find him at [paypal.me/jordanalbiar](https://www.paypal.me/jordanalbiar).

---

## Current version

**PocketLens is currently on v2.8** (version code 19).

v2.8 fixes the live preview (it now shows real frames again after a v2.7 bug left it on the camera icon), and adds the focus wait time setting for bursts. Burst count goes up to 100. Record is untouched and still works the way it did in v2.2.
