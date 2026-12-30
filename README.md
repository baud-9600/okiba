<img src="screenshots/icon-512.png" width="96" alt="">

# Parked

Remembers where you left the car, and how long you have. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![A marked spot](screenshots/1-marked.png) | ![How far and which way](screenshots/2-how-far.png) | ![The meter ended](screenshots/3-meter-ended.png) | ![Settings](screenshots/4-settings.png) |

## Features

- **Mark the spot:** one press when you get out, with a note if you like.
- **Find it:** how far the car is and which way.
- **Parking meter:** rings before your time is up and again when it ends.
- **Maps and sharing:** open the spot in a maps app or send it as text.
- **Earlier spots:** the last five are kept.
- **Units:** meters or feet.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- The meter is a reminder. Check the parking rules and the real meter yourself.
- A garage or a roof can hide the sky. Mark the spot at the entrance and put the level in the note.
- On a Kompakt, switch Parked on in DuraSpeed, or it can be shut down and its alarm with it.

## Install

Download [okiba.apk](https://github.com/wanderwildwood/okiba/releases/latest/download/okiba.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

The app has no internet permission, so it sends nothing anywhere. Location is read only when you press a button. No ads and no tracking. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

Written from scratch, with Mudita's [MMD](https://github.com/mudita/MMD). Icons from Material Symbols (Apache 2.0).

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
