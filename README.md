<p align="center">
  <img src="src/app/icon.svg" width="96" height="96" alt="DROP logo">
</p>

<h1 align="center">DROP</h1>

<p align="center">
  Send files, photos and text between your phone and laptop on the same Wi-Fi or hotspot.<br>
  Peer-to-peer and encrypted: nothing is uploaded, no account.
</p>

<p align="center">
  <a href="https://drop.arafat.com.bd"><b>Open DROP in the browser</b></a> ·
  <a href="https://github.com/arafataft/drop/releases/latest/download/DROP-Windows-Setup.exe"><b>Windows</b></a> ·
  <a href="https://github.com/arafataft/drop/releases/latest/download/DROP-Android.apk"><b>Android</b></a> ·
  <a href="https://github.com/arafataft/drop/releases/latest/download/DROP-macOS.dmg"><b>Mac</b></a> ·
  <a href="https://github.com/arafataft/drop/releases/latest/download/DROP-Linux.deb"><b>Linux</b></a>
</p>

---

## Install

Pick your device. Each takes about a minute.

| Device | Download |
|---|---|
| Android phone or tablet (Android 7 or newer) | [DROP-Android.apk](https://github.com/arafataft/drop/releases/latest/download/DROP-Android.apk) |
| Windows PC (Windows 10 or 11, 64-bit) | [DROP-Windows-Setup.exe](https://github.com/arafataft/drop/releases/latest/download/DROP-Windows-Setup.exe) |
| Mac (Intel or Apple chip) | [DROP-macOS.dmg](https://github.com/arafataft/drop/releases/latest/download/DROP-macOS.dmg) |
| Linux: Ubuntu 22.04+, Debian 12+, Linux Mint 21+ | [DROP-Linux.deb](https://github.com/arafataft/drop/releases/latest/download/DROP-Linux.deb) |
| Linux: other distributions from 2024 or newer | [DROP-Linux.AppImage](https://github.com/arafataft/drop/releases/latest/download/DROP-Linux.AppImage) |
| iPhone, iPad, or any device without the app | Open [drop.arafat.com.bd](https://drop.arafat.com.bd) in the browser. Nothing to install. |

### Android

1. On the phone, tap the [Android download](https://github.com/arafataft/drop/releases/latest/download/DROP-Android.apk). If the browser asks, tap
   **Download anyway**.
2. Tap **Open** when the download finishes (or open *DROP-Android.apk* from *Downloads*).
3. If the phone says it can't install apps from this source: tap **Settings**, turn on
   **Allow from this source**, go back and tap **Install**.
4. If Google Play Protect warns about an unknown app: tap **More details**, then **Install anyway**.
5. Open DROP and allow notifications, so you see when someone sends you something.

**New version:** DROP shows a banner. Tap **Update**: DROP downloads it and Android asks you to
install it (the first time, allow DROP to install apps, then go back). Your chats and settings
stay. (Before 0.4.2: tap **Download** and install it over the old one.)

### Windows

1. Download [DROP-Windows-Setup.exe](https://github.com/arafataft/drop/releases/latest/download/DROP-Windows-Setup.exe) and open it.
2. If *Windows protected your PC* appears: click **More info**, then **Run anyway**.
3. Follow the installer, then open DROP from the Start menu.
4. When Windows Firewall asks about DROP, tick **both** *Private* and *Public networks* and click
   **Allow access**. Without this, other devices can't send to your PC. Missed it? In DROP, open
   *Settings*, click **Get help** under *Connection help*, then **Let DROP in**.

**New version:** DROP updates itself. Click **Update** on its banner.

### Mac

1. Download [DROP-macOS.dmg](https://github.com/arafataft/drop/releases/latest/download/DROP-macOS.dmg) and open it.
2. Drag **DROP** onto the **Applications** folder.
3. Open DROP from *Applications*. The first time, macOS says it can't check the app (DROP is not
   signed by Apple): click **Done** (or **OK**).
4. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to
   DROP. Enter your password, then click **Open**. You only do this once.
5. When DROP asks to find devices on your local network, click **Allow**.

**New version:** DROP updates itself: click **Update** on its banner. (Before 0.4.2: download the
new file and drag DROP onto *Applications* again, choosing **Replace**.)

### Linux

**Ubuntu, Debian, Linux Mint:** download [DROP-Linux.deb](https://github.com/arafataft/drop/releases/latest/download/DROP-Linux.deb), then open a terminal
in your *Downloads* folder and run:

```sh
sudo apt install ./DROP-Linux.deb
```

Open DROP from your apps menu.

**Other distributions:** download [DROP-Linux.AppImage](https://github.com/arafataft/drop/releases/latest/download/DROP-Linux.AppImage), then make it
runnable and start it (or right-click it → *Properties* → *Allow executing file as program*, then
double-click):

```sh
chmod +x DROP-Linux.AppImage
./DROP-Linux.AppImage
```

If a firewall is on (ufw, firewalld), DROP's *Settings → Connection help → Get help* shows the
command that lets other devices send to you.

**New version:** DROP updates itself: click **Update** on its banner (the .deb asks for your
password). (Before 0.4.2: download the new file and install it the same way.)

All versions: [Releases](https://github.com/arafataft/drop/releases).

## How to use it

1. Connect both devices to the **same Wi-Fi**, or one to the other's **hotspot**.
2. Open DROP on both (the website or the app). Each one shows the other under *Nearby*.
3. Tap a device, pick files or photos, and send. The other device accepts, and the files go
   straight from one device to the other.

Received files go to *Downloads/DROP*, sorted into Pictures, Videos, Audio, Documents and Other.

## What it does

- **Send files and folders** of any size, to one device or several at once. A transfer between
  the apps that breaks off continues where it stopped.
- **Chat** with text, voice messages, photos and files, one to one or in groups.
- **Voice and video calls**, with screen sharing, on the same Wi-Fi without internet.
- **Folder sync** (apps): keep a folder the same on two of your devices.
- **Share by link**: a device without DROP sends or receives files through its browser.
- **Share DROP app** (Android): a friend downloads DROP straight from your phone, no internet needed.
- **Ring a phone** you have lost nearby, with its Find PIN.
- **Relay messages** (apps): carry chat messages through other DROP devices, also over Bluetooth
  between phones, where there is no internet. They stay sealed on the way.

## Private by design

Files, messages and calls go directly between your devices (WebRTC, encrypted). A small server
only helps the devices find each other on the web version; it never sees your files. No account,
no sign-up, no ads.

## Questions

**The other device does not show up.** Check that both are on the same Wi-Fi (not a guest
network, which often keeps devices apart) or that one is on the other's hotspot. A device on a
different network is marked *Other WiFi*. In the app, *Don't see your other device?* checks this
device (firewall, Local Network permission on a Mac) and shows what to change.

**Do I need internet?** The apps work on a Wi-Fi or hotspot with no internet. The website needs
internet once to open.

**Is it free?** Yes.

---

<sub>This repository is for downloads. The source code in it is an older version and is not the
source of the current apps.</sub>
