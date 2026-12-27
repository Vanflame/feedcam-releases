# FeedCam

Sends a picture or a video to a virtual camera on Windows, so apps that use a
webcam can show it. The camera appears in those apps as **FeedCam Camera**.

![FeedCam's main window](screenshots/dark.png)

| Loading screen | Light theme |
| --- | --- |
| ![The loading screen](screenshots/loading.png) | ![The light theme](screenshots/light.png) |

## Features

- Pictures and videos, with play, pause, seek, speed and loop
- 16:9, 4:3, 1:1 and 9:16 output, at 15, 30 or 60 fps
- Fit, Fill or Stretch, zoom, pan, rotate, mirror and flip
- Brightness, contrast and saturation
- Type an exact value for any slider
- Dark and light themes
- Start and stop the camera at any time
- Updates itself from this repository, when it opens
- Support and Repair buttons

## Install

1. Download `FeedCam-Setup-x.y.z.exe` from the
   [latest release](https://github.com/Vanflame/feedcam-releases/releases/latest).
2. Run it. The installer is not code signed, so Windows may show a warning.
3. On the first start, allow the Windows permission prompt, which adds the
   camera. Later updates do not ask.

If OBS Studio's virtual camera is already installed, FeedCam uses that one and
it keeps its own name.

## Licences

This repository holds releases only. The installer includes the OBS Studio
virtual camera filter and pyvirtualcam, both under the GNU GPL v2. Their source
links and the licence text are in [LICENSES.txt](LICENSES.txt).
