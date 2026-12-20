## !!!Be aware of scam!!! The sites like https :// fermata-auto . com  are 100% scam. This app is free and opensource!


## FermataAuto
[FermataAuto releases](https://github.com/fontsvr/FermataAuto/releases)

## About
Fermata Media Player is a free, open source audio, video and TV player with a simple and intuitive interface. It is focused on playing media files organized in folders and playlists.

Supported features:

* Play media files organized in folders
* IPTV addon with support for XMLTV EPG and Catchup
* Remembers the last played track and position for each folder
* Support for favorites and playlists
* Support for CUE and M3U playlists
* Support for bookmarks
* Audio effects: Equalizer, Bass/Volume Boost and Virtualizer
* Configure audio effects for individual tracks and folders
* Configure playback speed for individual tracks and folders
* Customizable titles and subtitles
* Support for Android Auto
* Support for Android TV
* Show favorites and playlists on Android TV home screen
* Pluggable media engines: MediaPlayer, ExoPlayer and VLC
* Video player with support for subtitles and audio streams (VLC Engine only)

## FermataAuto by FontsVR

This edition builds on [FontsVR's Fermata-Pavlenko](https://github.com/fontsvr/Fermata-Pavlenko), with a Morphe YouTube shortcut, broader Catalan localization, and controls for how videos fit the screen.

### Morphe YouTube

Install Morphe YouTube separately on your phone. Fermata looks for the package `app.morphe.android.youtube`. In Fermata, open **Settings → Addons → YouTube**.

**Build it yourself with Morphe.** The [official Morphe site](https://morphe.software/) provides the Android patcher, which applies Morphe's patches to YouTube and installs the modified app.

**Install a pre-built APK.** [Download the latest pre-built Morphe YouTube APK](https://vanced.to/morphe-youtube#download-apk) from vanced.to. The site says its builds are unofficial and that it is independent of Morphe's developers.

* **Open Morphe YouTube from the YouTube button** makes a press on Fermata's YouTube button launch Morphe on your phone. If Morphe is unavailable, Fermata opens its built-in player. Android Auto and Android TV use the built-in player.
* **Check Morphe YouTube** shows whether Morphe YouTube is installed.
* Morphe YouTube uses MicroG-RE for Google account sign-in. [MicroG-RE downloads](https://github.com/MorpheApp/MicroG-RE/releases)

### Catalan and video display

* **Catalan interface.** Catalan translations cover the main app and the built-in web and YouTube add-ons, including their settings and playback controls.
* **Video scaling.** Choose how a video fits your screen. On a phone, long-press a local video to show the scaling control, or pinch to switch between fitting and filling the screen. The built-in YouTube player also offers scaling controls in fullscreen when using Fermata's playback controls.

## Building the project
* Download and install the latest Android SDK or Android Studio from https://developer.android.com/studio/
* Set the environment variable ANDROID_SDK_ROOT pointing to the SDK directory
```bash
export ANDROID_SDK_ROOT=<path to android SDK>
```

### Clone the repository
```bash
git clone https://github.com/fontsvr/FermataAuto.git
cd FermataAuto
```

Open the repository folder in Android Studio. The Android Auto release variant uses the application ID `me.aap.fermata.auto.fontsvr_a53`. The debug variant appends `.debug`.

### Build AAB
```bash
./gradlew :fermata:bundleAutoRelease
```

The bundle is in `fermata/build/outputs/bundle/autoRelease/`.

### Build APK
```bash
./gradlew :fermata:packageAutoReleaseUniversalApk
```

The universal APK is in `fermata/build/outputs/apk_from_bundle/autoRelease/`. On Windows, use `gradlew.bat` from the repository folder.

### Building in docker
```bash
docker build -t fermataauto docker
docker run -ti --name FermataAuto fermataauto
```
Enter the requested key alias and password, when prompted.
Build the required package using the above commands.
To copy the built package to the host machine, open a new terminal and run:
```bash
docker cp FermataAuto:/home/mobiledevops/Fermata/fermata/build/outputs/bundle/autoRelease/ .
```


## Donation
If you like the application, please consider making a donation:

[PayPal](https://www.paypal.com/donate/?hosted_button_id=NP5Q3YDSCJ98N)

[CloudTips](https://pay.cloudtips.ru/p/a03a73da)

[Yandex Money](https://money.yandex.ru/to/410014661137336)
