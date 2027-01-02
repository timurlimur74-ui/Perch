<p align="center">
  <img src="screenshots/icon.png" width="128" alt="Perch icon">
</p>

<h1 align="center">Perch</h1>

<p align="center">A Dynamic Island for your Mac: music, files, calendar and translation, right in the notch.</p>

<p align="center">
  <img src="screenshots/player.png" width="500" alt="The open island showing the player">
</p>

**[Download Perch.dmg](Perch.dmg)** · macOS 14 or later · Apple silicon

## Install

1. Open `Perch.dmg` and drag **Perch** onto **Applications**.
2. Open Perch. The first time, macOS blocks it because it isn't notarized by Apple.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

Move your pointer to the notch to open the island. On a Mac without a notch it sits at the top centre of the screen.

## How to like a YouTube video

Perch can press YouTube's like button for you, so you never have to switch windows. It works with **Safari**.

### One-time setup

1. Sign in to YouTube in Safari.
2. In Safari, open **Settings → Advanced** and turn on **Show features for web developers**.
3. Open the new **Developer** tab and turn on **Allow JavaScript from Apple Events**.

> **Before you turn that on:** it lets any app you have allowed to control Safari run scripts inside your web pages,
> including sites you are signed in to. Turn it off again whenever you don't need the like button.

### Liking a video

1. Play a video on YouTube.
2. Move your pointer to the notch.
3. If macOS asks whether Perch may control Safari, click **Allow**.
4. Click the **thumbs-up** on the left. It turns white when the video is liked.
5. Click it again to remove the like.

<img src="screenshots/player.png" width="500" alt="The thumbs-up button is at the bottom left of the player">

### If it doesn't work

| What you see | What to do |
|---|---|
| A grey star instead of the thumbs-up | **System Settings → Privacy & Security → Automation → Perch**, turn on **Safari** |
| "Safari ▸ Developer: allow JavaScript from Apple Events" | Do step 3 of the setup |
| "Could not find YouTube's like button" | Reload the video page. If it stays, YouTube has changed its layout |
| "The video's Safari tab is gone" | The tab was closed. Open the video again |

## Now Playing

While something plays, the closed notch widens to show its artwork and sound bars.

<img src="screenshots/notch.png" width="265" alt="The closed island with artwork and sound bars">

Open the island to pause, skip, or click the progress bar to seek. For music that isn't a YouTube video, the **star**
saves the track's link to your File Tray. The **share** button sends the link by AirDrop.

Turn **Music** off in Settings to keep the notch plain until you point at it.

## AirPods

When your AirPods or other Bluetooth headphones connect, a capsule drops out of the notch with their name and battery for a few seconds.

<img src="screenshots/airpods.png" width="300" alt="The AirPods notice with the device name and a battery ring">

## Live activities

A small capsule drops out of the notch to tell you what your Mac is doing. Each has its own switch in Settings:

<img src="screenshots/activities.png" width="600" alt="Live activities for AirPods, battery, volume, brightness, keyboard, calendar, File Tray, updates and unlocking">

- **Battery:** plugging in, and reaching 100%.
- **Volume and brightness:** when you change them.
- **Keyboard or mouse:** when one connects over Bluetooth.
- **Calendar:** a countdown from 10 minutes before an event. Needs calendar access.
- **File Tray:** how many items it holds, after you drop files in.
- **Updates and unlocking:** when a new Perch is out, and when you unlock your Mac.

## File Tray

<img src="screenshots/tray.png" width="500" alt="The File Tray with a text file, a folder and the AirDrop tile">

- Drag files onto the notch to keep them at hand, and drag them out whenever you need them.
- Drag one file onto another to make a folder.
- Right-click a file to rename, zip, unzip, compress, AirDrop or move it to the Trash.
- Drop files on **AirDrop** to send them straight away.

Perch keeps copies, so your original files stay where they are.

## Calendar

<img src="screenshots/calendar.png" width="500" alt="The calendar with a large day number and the month">

Click **Allow calendar access** once. Then click any day to see its events, or click the big number to open Calendar.

## Translate

<img src="screenshots/translate.png" width="500" alt="Translating an English sentence into Spanish">

English, Chinese, Spanish and Russian. Pick a language, type or paste your text and press **Return**.
The first time, macOS asks you to download the languages. Requires macOS 15 or later.

## Settings

<img src="screenshots/settings.png" width="500" alt="The settings switches">

| Switch | What it does |
|---|---|
| Live activities | One switch each for music, AirPods, charging, full battery, volume, brightness, keyboard and mouse, calendar, File Tray, updates and unlock |
| Girl Mode :) | Adds a little bow to the open island |
| Hide from Dock | Removes the Dock icon. The menu bar icon stays |
| Keep Awake | Stops the display from sleeping |
| Clipboard History | Lists your last 5 copied texts in the menu bar menu |

## Updates

<img src="screenshots/updates.png" width="500" alt="The Updates tab">

Open the **down-arrow** tab. When a new version is out, click **Install** and Perch restarts with it.
Only updates signed by the developer are accepted. macOS may ask for permissions again afterwards.

## Privacy

- Your files, calendar and clipboard stay on your Mac. Translation happens on your Mac too.
- Perch connects to the internet to fetch YouTube thumbnails and to check GitHub for updates.
- AirDrop sends something only when you pick who receives it.

## Good to know

Perch reads what's playing and presses the like button in ways Apple and YouTube don't officially support,
so a future update of macOS or YouTube may break them.
