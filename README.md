<p align="center"><img src="icon.png" alt="FlashKey" width="96"></p>

<h1 align="center">FlashKey</h1>

<p align="center"><b>A keyboard for your TV and phone.</b><br>
Easy with a remote. Beautiful on a phone.<br>
Free · 0.88 MB · no sign-up · no ads · no tracking</p>

<p align="center">
  <a href="https://github.com/FlashDapp/FlashKey/releases/latest"><b>Download</b></a> ·
  <a href="https://flashdapp.app/flashkey">flashdapp.app/flashkey</a> ·
  <a href="https://t.me/FlashDapp">Telegram</a> ·
  <a href="https://x.com/Flashdapp">X</a>
</p>

<p align="center"><img src="shots/main.webp" alt="FlashKey on a TV and on a phone" width="820"></p>

## Why FlashKey

Typing on a TV with a remote is slow, and most keyboards were never made for it. FlashKey was: large keys, short ways between them, and when there is a lot to type - use your phone.

## What you get

- 📺 **Made for the remote** - the arrows and OK reach every key. On a phone it becomes a usual touch keyboard by itself.
- 📱 **Type on the TV from a phone** - point the camera at the code on the screen and type. Nothing to install on the phone; both must be on the same Wi-Fi. With FlashKey on the phone there is a safer way too: **Type on the TV** in its settings.
- ✍️ **Swipe typing** - draw your finger over the letters without lifting it: the word shows while you draw. Choose the colour and width of the line. On a phone, in English and Russian.
- 🌍 **12 languages with word suggestions** - English, Russian, Chinese, Japanese, Hindi, Spanish, French, German, Italian, Portuguese, Polish and Turkish. Suggestions work without the internet.
- 🎨 **Your own theme** - dark, light or your own: choose the colours and put your own picture under the keys, on a TV too.
- 📋 **Clipboard** - copied texts at hand, the important ones pinned.
- 🎤 **Voice and translator** - on a phone they work through the apps you already have on it.
- 📏 **Height and vibration** - on a phone, pull the keyboard by its top edge and choose how strongly the keys vibrate.
- 😊 Smileys and undo for erased text.

The menu is in English, Russian and Chinese.

| Swipe typing | Themes | Clipboard |
|---|---|---|
| <img src="shots/swipe.webp" alt="Swipe typing" width="270"> | <img src="shots/themes.webp" alt="Themes" width="270"> | <img src="shots/clipboard.webp" alt="Clipboard" width="270"> |

## FlashKey and popular keyboards

<p align="center"><img src="shots/compare.webp" alt="FlashKey compared with LeanKey, Gboard, SwiftKey, Samsung and Yandex keyboards: size, TV remote, typing by QR, privacy, customization, clipboard, languages" width="820"></p>

## Your privacy

- What you type is not sent to us or to anyone else.
- Your words and copied texts stay on your device; you can switch this off and delete them in the settings.
- Words typed in password fields are never remembered.
- FlashKey needs the network only for typing and sending a picture from your phone, inside your home Wi-Fi. On someone else's Wi-Fi, connect through **Type on the TV** in the FlashKey settings on your phone: it is safer. For that it asks for the camera, only to read the code on the TV. The camera is optional and not needed on a TV.

Android warns that a keyboard can see everything you type. It shows this warning for every keyboard you install.

## Download

Latest version: **2.2** - [FlashKey-2.2.apk](https://github.com/FlashDapp/FlashKey/releases/latest)

Works on Android TV, TV boxes and phones with Android 8 or newer.

## How to install

**On a TV** - open the browser on the TV and type `flashdapp.app/key`. The file downloads by itself; open it and choose «Install». No browser? Copy the file to a USB stick and open it on the TV.

**On a phone** - download the file, open it and allow installing from this source.

**Turn it on** - open FlashKey, press the first line, «Keyboard», and switch FlashKey on. Then press «Keyboard» once more and choose FlashKey. Your usual keyboard stays on the device, you can switch back at any time.

Some TVs have no list of keyboards in the settings - there FlashKey can be turned on only from a computer.

## How to check the file

Download FlashKey only from **[flashdapp.app](https://flashdapp.app/flashkey)** or from **this page**. A file from anywhere else may be changed by someone. Here is how to make sure yours is the real one.

**1. Checksum (SHA-256)**

| File | SHA-256 |
|---|---|
| FlashKey-2.2.apk | `2068acea312880ae41fb76b4a7da0a0dbcaf4a5091e3cccca6d29ee7fa84818f` |

Count it for your file and compare:

- Windows: `certutil -hashfile FlashKey-2.2.apk SHA256`
- macOS / Linux: `shasum -a 256 FlashKey-2.2.apk`

**2. Our signature**

Every FlashKey file is signed with the same key. The SHA-256 fingerprint of its signing certificate:

```
0de4ba41ecbb9229a2fb6fecddaf6e867432517289f64bc3fa5b98eaa895304a
```

How to compare:

- On a computer (Android SDK build-tools): `apksigner verify --print-certs FlashKey-2.2.apk` - the line «certificate SHA-256 digest» must show the fingerprint above.
- On a phone or TV: any app that shows an APK's signature (for example the open-source App Manager).

The fingerprint never changes from version to version. If it is different, the file is not ours - do not install it.

## Questions and ideas

Write in [Issues](https://github.com/FlashDapp/FlashKey/issues) or in [Telegram @FlashDapp](https://t.me/FlashDapp) · support@flashdapp.app

## License

FlashKey is free to use. This page holds the releases of the app; the source code is not published.

The app includes open-source components and word lists - their licenses are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

---

<p align="center">Made by <a href="https://github.com/FlashDapp">Flash Dapp</a> - simple apps for TV and phone</p>
