# EufyViewer

Watch your eufy camera live in your browser for as long as you want. The eufy phone app ends live view after a few minutes; this doesn't.

It runs on your own Windows PC and works with eufy cameras that have no RTSP option.

## Features

- Unlimited live view, which reconnects by itself if the stream drops
- Pan and tilt, with a slider for small nudges
- Camera sound
- Hold to talk through the camera's speaker
- Spotlight on and off
- Regular RTSP cameras too (video and snapshots only)

Tested on the eufy Outdoor Cam S3 PTZ (T8170) without a HomeBase. Other models may work.

## Privacy

- **Eufy gets your login and the requests needed to find and connect to your camera.** This is handled by eufy-security-ws, which also signs up for eufy's camera notifications.
- **The viewer never uploads your video or sound.** The stream can only be watched on the PC running the viewer. The page isn't available to other devices, even on your own network.
- The camera normally connects straight to your PC. If it can't, eufy's connection system may relay the stream.

## Setup

You need Windows and your eufy account email and password.

### 1. Install the required software

Open a terminal and run:

```
winget install -e --id Python.Python.3.12
winget install -e --id OpenJS.NodeJS.LTS
winget install -e --id Gyan.FFmpeg
```

Then close the terminal. If you already have them, you need Python 3.9 or newer and Node.js 24 or newer.

### 2. Download the viewer

Download [eufy-viewer-github.zip](https://github.com/Jawbreaker1001/Eufy-camera-live-view/raw/main/eufy-viewer-github.zip) and extract it to `C:\eufy-viewer`.

### 3. Add your eufy login

Open a new terminal and run:

```
cd C:\eufy-viewer
mkdir ws-data
copy ws-config.example.json ws-config.json
notepad ws-config.json
```

Change these lines and save:

- `username` and `password`: your eufy login
- `country`: your two-letter country code, such as `US` or `GB`
- `persistentDir`: `C:/eufy-viewer/ws-data`

> **Keep `ws-config.json` and the `ws-data` folder private.** They hold your eufy login details.

### 4. Start it

```
python start-viewer.py
```

This opens two windows, one for the eufy connection and one for the viewer, then opens http://127.0.0.1:8765 in your browser. Keep both windows open while you watch.

If eufy sends you a verification code, enter it from your first terminal:

```
python bridge.py --verify-code 123456
```

### 5. Add your camera

On the page, choose **eufy camera**, pick yours from the list and click **Use this camera**. The first picture can take a little while if the camera is asleep.

### 6. Make a desktop shortcut (optional)

```
powershell -NoProfile -ExecutionPolicy Bypass -File make-shortcut.ps1
```

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "eufy-security-ws is not running" | Run `python start-viewer.py` again. |
| No picture | Give the camera a minute to wake up, then click **Reload stream**. If it's still blank, look in `bridge.log` in the viewer folder. |
| Picture stops after you close a window | Run `python start-viewer.py` again. Both windows must stay open. |
| You get signed out of eufy | The phone app and the viewer can sign each other out if they use the same account. Close the app and start the viewer again. |
| Hold to talk does nothing | Allow the microphone in your browser and make sure the live video is playing. |

## How it works

[eufy-security-ws](https://github.com/bropat/eufy-security-ws) logs in to eufy and receives the camera's video. `bridge.py` passes it to ffmpeg, and `server.py` shows it in your browser.

## What's new in 0.6

- Sound works again
- Video and sound return after a dropped connection
- Camera buttons respond about 2 seconds faster
- Cameras can be removed and added again without a restart
- eufy and RTSP cameras work side by side
- Other websites can't control the viewer

## Credits

Coded with AbacusAI. Built on eufy-security-ws and eufy-security-client by bropat. This is an unofficial project, not connected to or endorsed by eufy or Anker.
