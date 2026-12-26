# Simple Image Player

**Point it at a folder of images and it plays them like a video, with the frame rate set anywhere from 1 to 1,000.** Written in C++17 with Qt 6 and OpenCV.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Qt 6](https://img.shields.io/badge/Qt-6-41CD52?logo=qt&logoColor=white)
![OpenCV 4](https://img.shields.io/badge/OpenCV-4-5C3EE8?logo=opencv&logoColor=white)

![The player stepping through a folder of generated road frames, with an FPS box and Load Folder and Play buttons below the picture](docs/images/player.gif)

*Playing a folder of generated sample frames.*

Datasets, simulator output and camera dumps often arrive as thousands of numbered images. This opens them directly, so there is no need to encode a video first.

- **Reads whole folder trees:** `.jpg`, `.jpeg`, `.png` and `.bmp`, sorted by path
- **Changes speed while playing,** and loops at the end
- **Light on memory:** each frame is decoded when it is shown, never all at once

## Build and run

**Ubuntu / Debian**

```bash
sudo apt install cmake g++ qt6-base-dev libopencv-dev

git clone https://github.com/Baraa-Rj/VideoReader
cd VideoReader
cmake -S . -B build
cmake --build build -j"$(nproc)"
./build/src/SimpleImagePlayer
```

Click **Load Folder**, choose a folder, and press **Play**.

## How it is put together

```mermaid
flowchart LR
    UI[UIController<br/>widgets] -- signals --> M[MainWindow<br/>connects the parts]
    M --> I[ImageProcessor<br/>finds and decodes images]
    M --> P[PlaybackController<br/>timing thread]
    P -- next frame --> M
```

The three parts do not know about each other. `MainWindow` connects them through Qt signals, so each one can be tested alone. The reasoning is in [`docs/LOW_COUPLING_ARCHITECTURE.md`](docs/LOW_COUPLING_ARCHITECTURE.md).

## Reliability audit

The code went through a focused audit, and [`README_AUDIT.md`](README_AUDIT.md) records how each defect was reproduced. Among those fixed:

- a **use-after-free** when the window was closed after playback, because a component being destroyed still sent a signal to one already gone
- a **data race** on the frame rate and position, shared by the timing thread and the window
- a **CMake build** that produced no binary

## Tests

```bash
ctest --test-dir build --output-on-failure
```

Three Qt Test suites cover image loading, playback timing and the controls.

## Limitation

Frames are never skipped. If reading and drawing a frame takes longer than the interval you set, the picture lags behind.
