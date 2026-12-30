# EufyViewer

Watch your eufy camera live in your browser for as long as you want. The eufy phone app ends live view after a few minutes; this doesn't.

It runs on your own Windows PC and works with eufy cameras that have no RTSP option.

## Features

- Unlimited live view, which reconnects by itself if the stream drops
- Pan and tilt, with a slider for small nudges
- Camera sound
- Hold to talk through the camera's speaker
- Spotlight on and off
- Camera battery level
- Regular RTSP cameras too (video and snapshots only)

Tested on the eufy Outdoor Cam S3 PTZ (T8170) without a HomeBase. Other models may work.

## Privacy

- **Eufy gets your login and the requests needed to find and connect to your camera.** This is handled by eufy-security-ws, which also signs up for eufy's camera notifications.
- **The viewer never uploads your video or sound.** The stream can only be watched on the PC running the viewer. The page isn't available to other devices, even on your own network.
- The camera normally connects straight to your PC. If it can't, eufy's connection system may relay the stream.

## Setup

**Everything needed is in the zip.** There is nothing else to install and no commands to type. You need 64-bit Windows 10 or 11 and your eufy account email and password.

1. **Download [EufyViewer.zip](https://github.com/Jawbreaker1001/Eufy-camera-live-view/releases/latest/download/EufyViewer.zip).**
2. **Right-click it and choose Extract All.** Don't run it from inside the zip.
3. **Open the extracted folder and double-click `Start Eufy Viewer`.** Windows may warn you because the file came from the internet.
4. **Type your eufy email, password and two-letter country code** (such as `US` or `GB`) in the window that opens. If eufy sends you a verification code, type it there too. You only sign in like this the first time.
5. **Add your camera.** The viewer opens in your browser. Choose **eufy camera**, pick yours and click **Use this camera**. The first picture can take a little while if the camera is asleep.

Keep the eufy and viewer windows open while you watch. For a desktop icon, double-click `Make desktop shortcut`.

> **Keep `ws-config.json` and the `ws-data` folder private.** They are created when you sign in and hold your eufy login details. Don't share your viewer folder after signing in.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "eufy-security-ws is not running" | Open `Start Eufy Viewer` again. |
| You typed the wrong email or password | Close the windows, delete `ws-config.json` from the viewer folder and open `Start Eufy Viewer` again. |
| No picture | Give the camera a minute to wake up, then click **Reload stream**. If it's still blank, look in `bridge.log` in the viewer folder. |
| Picture stops after you close a window | Open `Start Eufy Viewer` again. Both windows must stay open. |
| You get signed out of eufy | The phone app and the viewer can sign each other out if they use the same account. Close the app and start the viewer again. |
| Hold to talk does nothing | Allow the microphone in your browser and make sure the live video is playing. |

## How it works

[eufy-security-ws](https://github.com/bropat/eufy-security-ws) logs in to eufy and receives the camera's video. `bridge.py` passes it to ffmpeg, and `server.py` shows it in your browser.

The zip also contains [Python](https://www.python.org), [Node.js](https://nodejs.org) and [FFmpeg](https://ffmpeg.org) in the `runtime` folder. They run from there and are not installed on your PC.

If you already have Python 3.9+, Node.js 24+ and ffmpeg, `eufy-viewer-github.zip` in this repo has just the viewer's own files. Start it with `python start-viewer.py`.

## What's new in 0.7

- Everything needed is in one zip
- Sign in from the start window instead of editing a file
- Battery level next to the camera's name

## Credits

Coded with AbacusAI. Built on eufy-security-ws and eufy-security-client by bropat. This is an unofficial project, not connected to or endorsed by eufy or Anker.
