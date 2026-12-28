EUFYVIEWER 0.5
A never-ending live view of your eufy cameras.

WHAT IT IS
----------
EufyViewer is a small program that runs on your own computer and shows your
eufy security camera live in your browser, for as long as you want. The eufy
phone app cuts live view off after a few minutes; this does not. There is no
timer, no "live view ended" screen, and no cloud service in the middle beyond
the login that eufy itself requires.

The goal is simple: to give you a never-ending live view of your cameras.

WHAT IT CAN DO
--------------
- Unlimited live video. Leave it open all day and it keeps playing. If the
  camera goes to sleep and the stream stops, it asks for the stream again by
  itself.
- Pan and tilt. Arrow buttons to move the camera, plus a fine slider that
  nudges it a little at a time instead of a full step.
- Sound from the camera's microphone, played in the browser tab.
- Spotlight on and off, with the button showing what the camera is really set
  to, not what you last clicked.
- Snapshot: grabs the newest live frame.
- 16:9 picture that fills the window by default, with a button to make one
  camera truly full-window.
- Works with cameras that have no RTSP / NAS option, because it goes over
  eufy's own peer-to-peer connection.
- Everything stays on your computer. Nothing is uploaded anywhere.

WHAT YOU NEED
-------------
1. A eufy camera. Developed and tested on the eufy Outdoor Cam S3 PTZ (solar),
   model T8170. Other eufy cameras may work; cameras with an RTSP / NAS option
   can be added as plain RTSP streams instead.
2. Windows with Python 3.9 or newer.
3. Node.js 24 or newer, which runs eufy-security-ws (the piece that logs in to
   eufy and carries the video).
4. ffmpeg, which turns the camera's video into something the browser can play.
5. Your eufy account email and password.

STEP 1: INSTALL THE THREE PIECES OF SOFTWARE
--------------------------------------------
Open a terminal (press the Windows key, type "terminal", press Enter) and run:

    winget install Python.Python.3.12
    winget install OpenJS.NodeJS.LTS
    winget install ffmpeg

If you already have them, skip this. To check, run "python --version",
"node --version" and "ffmpeg -version" - each should print a version number.
Close and reopen the terminal after installing so it can find them.

Node 24 or newer is needed. If "node --version" shows something older, install
it from https://nodejs.org using the LTS installer.

STEP 2: GET THE FILES
---------------------
Download this repository (green Code button, then Download ZIP) and unzip it
somewhere simple, for example C:\eufy-viewer.

STEP 3: MAKE YOUR CONFIG FILE FOR EUFY
--------------------------------------
In the folder, copy ws-config.example.json and rename the copy to
ws-config.json. Open it in Notepad and fill in your own details:

    {
      "username": "you@example.com",
      "password": "your-eufy-password",
      "country": "US",
      "language": "en",
      "trustedDeviceName": "eufy-viewer-pc",
      "persistentDir": "./ws-data"
    }

username and password are your eufy account. country is your two-letter
country code (US, GB, DE and so on). Save the file.

Keep ws-config.json to yourself. It is already listed in .gitignore so it will
not be uploaded if you push this project to GitHub.

STEP 4: START EUFY-SECURITY-WS
------------------------------
In a terminal, go to the folder and run:

    cd C:\eufy-viewer
    npx --yes -p eufy-security-ws@latest eufy-security-server --config ws-config.json --port 3000

The first time, eufy will ask for a two-factor code. Two ways to give it:

  a) Approve the new trusted device in the eufy phone app when it pops up, or
  b) Run this in a second terminal with the code eufy sent you:
     python bridge.py --verify-code 123456

When it is logged in, the terminal prints the devices it found, including each
camera's serial number. Note that serial number down, you need it in step 5.

Leave this terminal window open while you watch your camera. It is the
connection to eufy.

Important: while this is running you cannot be logged in to the eufy phone app
at the same time - opening the app signs this session out. If that happens,
close the app and start step 4 again.

STEP 5: ADD YOUR CAMERA
-----------------------
Open a second terminal and run:

    cd C:\eufy-viewer
    python server.py

Now open http://127.0.0.1:8765 in your browser.

The page will offer to add a camera. Choose "eufy camera (no RTSP)", pick your
camera from the list, and press "Use this camera". If your camera is not listed,
copy its serial number into config.json instead:

    {
      "cameras": [
        {
          "name": "Front Door",
          "fps": 8,
          "kind": "p2p",
          "serial": "YOUR_CAMERA_SERIAL",
          "station": "YOUR_CAMERA_SERIAL",
          "model": "T8170"
        }
      ]
    }

The first time you watch a camera the viewer starts bridge.py by itself. The
picture can take up to about 40 seconds to appear while the camera wakes up.

STEP 6: ONE-CLICK LAUNCHER (OPTIONAL)
-------------------------------------
Run this once:

    powershell -NoProfile -ExecutionPolicy Bypass -File make-shortcut.ps1

That puts an "Eufy Viewer" shortcut on your desktop. Double-clicking it starts
eufy-security-ws, starts the viewer, and opens your browser, all in one go.
Running it again is safe - anything already running is left alone.

WHAT THE BUTTONS DO
-------------------
- Reload stream: asks for the video again.
- Snapshot: saves the newest live frame.
- Arrow pad: pans and tilts the camera one step per press.
- Fine slider: drag it a short way for a small nudge, then it springs back.
- Sound: turns the camera's microphone on or off in this tab.
- Hold to talk: hold it down to speak through the camera's speaker, let go to
  stop. Your browser will ask for microphone permission the first time.
- Spotlight: turns the camera's light on or off.
- The arrow button in the corner of the picture makes that one camera fill the
  window. Press it again (it turns into an X) to go back.

IF SOMETHING IS WRONG
---------------------
- "eufy-security-ws is not running" - start it again, step 4.
- No picture, spinner forever - look at the terminal running server.py. The
  lines starting with [bridge] say whether the login worked, whether the
  stream started, and whether ffmpeg was found. ffmpeg must be on PATH.
- Stream stops after a while - the camera went to sleep. The viewer asks for
  the stream again on its own.
- The picture is black or frozen - reload the page, then press Reload stream.
- Only one viewer tab - opening the page again closes the older viewer tab.
- Page stuck on "Starting live stream" - the camera is still waking up. Wait
  for it; the message shows which attempt it is on.
- Closing a command prompt window stops the viewer - eufy-security-ws and
  server.py each run in their own command prompt window. Close either one and
  the link to the camera is gone, so the picture stops. The page keeps trying
  and comes back by itself once you start them again (double-click the Eufy
  Viewer shortcut). Leave both windows open while you watch.

HOW IT WORKS (SHORT VERSION)
----------------------------
eufy-security-ws logs in to eufy and carries the camera's peer-to-peer video.
bridge.py receives that video and hands it to its own ffmpeg, which turns it
into JPEG frames and writes them to a Windows named pipe. server.py reads that
pipe and serves the frames to the browser at http://127.0.0.1:8765. Sound
travels over a named pipe of its own, which is why there is nothing extra to
install.

FILES
-----
server.py            the local web server on port 8765 and the frame feeds
bridge.py            the P2P bridge: eufy-security-ws -> ffmpeg
ws_client.py         a tiny pure-Python websocket client (no packages needed)
index.html           the viewer page
config.json          your cameras (names, serials, fps)
ws-config.json       your eufy login (not shared - listed in .gitignore)
start-viewer.py      the one-click launcher
make-shortcut.ps1    makes the desktop shortcut

VERSION AND TO DO
-----------------
This is version 0.6. Working: unlimited live view, pan/tilt with fine slider,
16:9 picture, camera sound, spotlight toggle, state sync with the camera,
snapshot, one-click launcher.

New in 0.6 (bug fixes): the Sound button works again; video and sound come
back after the eufy connection drops; video is no longer decoded twice; the
buttons answer about 2 seconds sooner; cameras can be removed and added again
without a restart; a removed RTSP camera really stops; RTSP and eufy cameras
work side by side; other websites can no longer reach the viewer.

New in 0.5: the controls are split into labelled Pan / tilt, Audio and Light
sections sitting side by side, and the arrow pad is a proper cross with up and
down centred over left and right.

Talkback: hold "Hold to talk" and speak through the camera's speaker. The
browser asks for the microphone the first time, and the live video must be
running. Tested on an Outdoor Cam S3 PTZ (T8170) connected without a HomeBase.

Credits
-------
Coded with AbacusAI
Built with eufy-security-ws (https://github.com/bropat/eufy-security-ws) by
bropat and the eufy-security-client project. EufyViewer is an unofficial
project and is not connected to or endorsed by eufy / Anker.
