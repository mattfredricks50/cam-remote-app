# Cam Remote

A camera app you can control from a Garmin watch, with a live color preview on the watch.

| | Download | Status |
|---|---|---|
| **Android** | [CamRemote-0.10.apk](https://github.com/mattfredricks50/cam-remote-app/releases/download/v0.10/CamRemote-0.10.apk) | Works. [How to install](#install-on-android) |
| **iPhone** | [CamRemoteTest-0.1-unsigned.ipa](https://github.com/mattfredricks50/cam-remote-app/releases/download/ios-test-0.1/CamRemoteTest-0.1-unsigned.ipa) | **Very early test, may not work.** [How to install](#install-on-iphone-very-early-test) |
| **Garmin watch** | [Camera Remote in the Connect IQ store](https://apps.garmin.com/apps/f6af69db-7098-40a0-b564-e050b836778c) | Works with Android |

The Android app has:

- Photos, videos and time-lapses
- Zoom, flash, self-timer, 5-photo burst, front and back cameras
- The watch preview is quick while things move and sharpens when the scene is still

The camera also works on its own, without a watch. The watch app is called Camera Remote in Garmin's store.

## Install on Android

You need Android 10 or newer.

1. On your phone, download [CamRemote-0.10.apk](https://github.com/mattfredricks50/cam-remote-app/releases/download/v0.10/CamRemote-0.10.apk).
2. Open the file. If Android asks, allow your browser to install apps. You can turn that off again afterwards.
3. Open Cam Remote and allow the camera and microphone. Without the microphone, videos are silent.

To update, install the newer version over the old one. New versions appear under [Releases](https://github.com/mattfredricks50/cam-remote-app/releases).

## Install on iPhone (very early test)

**This is a test, not a finished app.** It hasn't been tried on a real iPhone with a watch yet, and may not work at all. It can only show the camera, take photos and zoom. Its job is to find out if the live preview can work on iPhone.

You need iOS 16 or newer, a Windows PC or Mac, and a free Apple ID.

1. On the computer, download [CamRemoteTest-0.1-unsigned.ipa](https://github.com/mattfredricks50/cam-remote-app/releases/download/ios-test-0.1/CamRemoteTest-0.1-unsigned.ipa) and install [Sideloadly](https://sideloadly.io). Sideloadly is made by someone else and asks you to sign in with the Apple ID, so consider using a spare one.
2. Connect the iPhone by USB, open the file in Sideloadly and install it.
3. On the iPhone, turn on **Settings > Privacy & Security > Developer Mode**. This restarts the phone. If it isn't listed, it should appear after step 2.
4. Trust your Apple ID under **Settings > General > VPN & Device Management**.

With a free Apple ID, the app stops opening after 7 days. Install it again to keep using it.

Then follow the [test steps](https://github.com/mattfredricks50/cam-remote-app/releases/tag/ios-test-0.1) and send me the results. "It didn't work" is just as useful.

## Install on the watch

You need a supported Garmin watch, paired with your phone in the Garmin Connect app.

1. Open [Camera Remote](https://apps.garmin.com/apps/f6af69db-7098-40a0-b564-e050b836778c) in the Connect IQ app on your phone. The Compatible Devices tab lists the watches it works with.
2. Install it, and let the watch sync.

## Beta testers wanted

Cam Remote is coming to Google Play, and Google requires at least 12 people to test it for 14 days in a row first. You need an Android 10 or newer phone and a Google account. A Garmin watch helps, but isn't required.

**To join, email [contact@matthewfredricks.com](mailto:contact@matthewfredricks.com?subject=Cam%20Remote%20beta)** with your phone and watch models. Please use the Google account you use for the Play Store, or include its address, so I can add you.

## Use it with a watch (Android)

1. Open Cam Remote on the phone and keep it on screen.
2. Open Cam Remote on the watch.
3. **START** takes a photo, or starts and stops a video. **UP** and **DOWN** zoom. Hold **UP** for the menu.

Photos and videos are saved in `DCIM/CamRemote`.

## If the watch doesn't connect

- Check that Garmin Connect is running and shows the watch as connected.
- Close and reopen Cam Remote on both the phone and the watch.
- Move closer. The preview slows down as the Bluetooth signal gets weaker.

Still stuck? Email [contact@matthewfredricks.com](mailto:contact@matthewfredricks.com) with your phone and watch models, or [open an issue](https://github.com/mattfredricks50/cam-remote-app/issues).

## Privacy

Cam Remote has no accounts, ads or tracking, and doesn't upload your photos or videos. Preview pictures go from the app to your watch through Garmin Connect. See the full [privacy policy](PRIVACY.md).

## License

Free for noncommercial use under [PolyForm Noncommercial 1.0.0](LICENSE.md). The source code isn't published here.

Not affiliated with or endorsed by Garmin.
