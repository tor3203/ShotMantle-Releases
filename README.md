<img width="583" height="441" alt="image" src="https://github.com/user-attachments/assets/9a9e441e-066c-4a8e-82d2-7598b88d9bb3" />

# ShotMantle for Windows

ShotMantle is a review player for still images, image sequences and movies. Use it to compare versions, review layered compositions and leave frame-specific notes.

## Download and run

1. Open the [latest stable release](https://github.com/tor3203/ShotMantle-Releases/releases/latest) and download the **Portable Windows x64 ZIP** under **Assets**.
2. In File Explorer, right-click the ZIP and choose **Extract All…**. Open the extracted **ShotMantle** folder and run **shotmantle.exe**. Keep the folders beside the executable together.
3. Choose **Open Media…** on the welcome screen, or drag an EXR frame or movie into the Viewer. For a numbered image sequence, open any one frame.

OpenColorIO, its Python runtime and NumPy are included. For MP4/MOV playback and movie export, install [FFmpeg](https://ffmpeg.org/download.html), add the folder containing both `ffmpeg.exe` and `ffprobe.exe` to your Windows user PATH, and restart ShotMantle. If Windows reports a missing Visual C++ runtime DLL, install the [Microsoft Visual C++ Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

## First review

- **Source View** plays individual clips and sequences. Press **Space** to play or pause, **J/K/L** for reverse, pause and forward, and **I/O** to mark the playback range.
- **Compare → Open B…** opens a second source. Choose **Wipe** to compare versions side by side across a movable divider.
- **Color (F4)** opens the color controls. For an EXR review, enable **OCIO** and choose the config, input, display and view your project uses.
- **Composition** arranges clips as layers. The blue timeline bar and **Cached x / y** show which frames are ready. For repeat playback, let the cache fill before pressing Play.
- **Notes** adds frame notes and editable annotations. Use **File → Save Session As…** to save a `.shotmantle` file. Keep the original media accessible when reopening the session.

Disk Cache is optional. To enable it, choose an SSD folder and a size limit in Settings. Use **Help → Check for Updates** to check the Stable channel.

<img width="843" height="1032" alt="image" src="https://github.com/user-attachments/assets/b49cf965-9404-442f-b8d6-8b4e01bcd0c9" />


## See ShotMantle in action

These screenshots are from ShotMantle 1.0.3 Portable on Windows with demo media.

### Compare two versions with A/B Wipe
![ShotMantle Wipe comparing cool and warm versions of a coastal frame](docs/screenshots/1.0.3/source-view-wipe.png)

**1** A and B media tabs. **2** Drag the divider to change the split. **3** The transport identifies the displayed frames.

### Set up color in F4
![ShotMantle Color panel showing the resolved source input, display transform and LUT order](docs/screenshots/1.0.3/color-controls.png)

**1** Check the resolved source input. **2** Choose the display and view. **3** Set the LUT order to run before or after the config.

### Review a Composition and watch its cache
![ShotMantle Composition with two image layers, a blue cache bar and a marked In–Out range](docs/screenshots/1.0.3/composition-timeline.png)

**1** Layer rows. **2** The blue bar shows cached frames. **3** The yellow handles define the review range.

### Leave frame Notes and draw callouts
![ShotMantle notes panel and a text callout pointing at mist highlights](docs/screenshots/1.0.3/timeline-notes.png)

**1** A Note tied to the source frame. **2** A visible callout pointing at the area under review.

### Approve a still requested through MCP
![Frozen A/B preview with Save PNG and Cancel controls while the Viewer is on later frames](docs/screenshots/1.0.3/mcp-save.png)

**1** Check the frozen frame pair and requested settings. **2** The live Viewer can move to another frame. **3** Choose **Save PNG…** or **Cancel** in ShotMantle.

## Verify the ZIP or upgrade

Download the matching **SHA-256** file from the release. In PowerShell, run `Get-FileHash .\ShotMantle-1.0.2-Portable-Windows-x64.zip -Algorithm SHA256` and compare the hash with the one in the downloaded file.

Extract updates into a new folder and launch the new executable. Users on **1.0.0-rc.3** or **1.0.0** need to download from this repository manually once to move to the public update channel.
