# ShotMantle 1.0.3 CLI Reference

Run these commands with the Windows x64 Portable executable. Put paths with spaces in quotes. Without arguments, ShotMantle opens the Viewer. Media and session paths also work as positional arguments. This page is the flag reference for 1.0.3, which has no `--help` switch.

## Maya Optional Flags

In **Maya → Preferences → Applications → Sequence Viewing Applications**, select `shotmantle.exe` as the executable. Put the following in **Optional Flags**:

```text
-maya %f -r %r -start_end %s %e
```

![Maya Preferences showing the Image Sequence executable and Optional Flags fields under Sequence Viewing Applications](images/maya-optional-flags.png)

Use the red outline to locate the two fields. In **Image Sequence**, browse to the executable in your extracted ShotMantle folder. In **Optional Flags**, copy the full line above, including `-maya` at the beginning.

Maya supplies `%f` (media filename or sequence pattern), `%r` (FPS), `%s` (first frame), and `%e` (last frame). These placeholders belong in Maya. Pass actual values when running from a shell.

| Flag | Accepted values | Default | Conditions and behavior |
| --- | --- | --- | --- |
| `-maya` | Media path or numbered sequence pattern | — | Starts Maya-compatible mode; put the path immediately after the flag. A single trailing `#` matches the sequence's padding; multiple hashes specify the number of digits. |
| `-r` | FPS from 1 through 240, for example `24`, `23.976`, or `24000/1001` | Source/project Viewer rate | Optional in Maya mode; image sequences use the supplied rate. Movies retain source timestamps; the supplied rate can set the In–Out duration. |
| `-start_end` | Two integers `FIRST LAST`, inclusive | Existing/default playback range | Optional in Maya mode. `LAST` must be at least `FIRST`. |

```powershell
& "C:\Tools\ShotMantle\shotmantle.exe" -maya "C:\Review\playblast.#.png" -r 24000/1001 -start_end 1001 1025
```

## Open or forward a review

Use `--review PATH` to open a review in the running Viewer for the same settings file, or start one if needed. Supply these options at most once each, after the A path.

| Flag | Accepted values | Default | Conditions and behavior |
| --- | --- | --- | --- |
| `--review` | Path to source A or a sequence pattern | — | Starts review mode. The A path is required. |
| `--compare` | Path to source B or a sequence pattern | Single-source review | B must be a different source from A. |
| `--mode` | `a`, `b`, `wipe`, `overlay`, `difference`, `butterfly`, `vertical`, `tile` | `wipe` with B, otherwise `a` | Modes other than `a` require B. Comparison availability depends on the media. |
| `--fps` | FPS from 1 through 240, decimal or numerator/denominator | Source/project Viewer rate | Sets A's image-sequence rate. Movies retain source timestamps; the supplied rate can set the In–Out duration. |
| `--in-out` | Two integers `FIRST LAST`, inclusive | Existing/default playback range | `LAST` must be at least `FIRST`. For images, use original source-frame numbers. For movies, the first timestamp maps to FIRST and the specified span determines duration. |
| `--sequence-range` | Nonnegative integers `FIRST LAST`, inclusive | Discover sequence extent from disk | A must resolve to a numbered image. Range length is 1–1,000,000 frames. Missing frames can be included. |
| `--seek-frame` | Integer source-frame number | In if supplied, otherwise current or initial position | Use original numbered image frames or one-based movie frame numbers. Mutually exclusive with `--seek-seconds`. Can seek outside In–Out. |
| `--seek-seconds` | Finite number, 0 or greater | Current or initial position | Movie source time in seconds. Mutually exclusive with `--seek-frame`. |
| `--offset-seconds` | Finite seconds, −86400 through +86400 | `0` | A nonzero offset requires B. Adjusts B alignment. |
| `--offset-frames` | Signed 32-bit integer | `0` | A nonzero offset requires B. Can be combined with the seconds offset. |
| `--ocio-config` | Local config path or built-in `ocio://` identifier | Keep the Viewer config | Required when supplying Input, Display, or View flags. |
| `--input-a` | Input color-space name from the chosen config | Automatic input rules when loading a config | Requires `--ocio-config`. |
| `--input-b` | Input color-space name from the chosen config | Automatic input rules when loading a config | Requires B and `--ocio-config`. |
| `--display` | Display name from the chosen config | Config's default display | Requires `--ocio-config`. |
| `--view` | View name for the selected display | Config's default view, or first view when explicitly setting the display | Requires `--ocio-config`. |
| `--lut` | Local LUT path | Keep the Viewer LUT | Supplies and enables the LUT. |
| `--lut-order` | `pre-config` or `post-config` | `post-config` for a supplied LUT | Requires `--lut`. |

```powershell
$shotmantle = "C:\Tools\ShotMantle\shotmantle.exe"
& $shotmantle --review "C:\Review\current.#.exr" --compare "C:\Review\previous.#.exr" --mode wipe `
  --seek-frame 1003 --in-out 1001 1025 --offset-frames 2 `
  --ocio-config "ocio://cg-config-v4.0.0_aces-v2.0_ocio-v2.5" --input-a "ACEScg" --input-b "ACEScg" `
  --display "sRGB - Display" --view "ACES 2.0 - SDR 100 nits (Rec.709)" `
  --lut "C:\Review\Display.cube" --lut-order post-config
```

## Export a still

Start the Viewer first. The CLI exports the displayed picture area at Viewer pixel size. The destination directory must exist. It preserves existing files. Use Store Frame's Live mode. Success writes a JSON result to stdout and failure returns a nonzero exit status.

| Flag | Accepted values | Default | Conditions and behavior |
| --- | --- | --- | --- |
| `--export-still` | Destination path ending in `.png` | — | Put the path immediately after the flag. Relative CLI output paths resolve from the working directory. |
| `--color` | `viewer` or `bypass` | `viewer` | Uses Viewer color or Before color treatment. |
| `--annotations` | `off` or `viewer` | `off` | `viewer` includes visible saved Annotations. |

```powershell
& $shotmantle --export-still "C:\Review\still.png" --color viewer --annotations viewer
```

## MCP launch flags

Run `--mcp` as a separate process through a client's stdio server configuration. Put permission flags at the beginning of the **Viewer** command, before any media, session or review arguments. Permissions apply for that Viewer run. Restart the Viewer and refresh the MCP client's tool list after changing them.

| Flag | Accepted values | Default | Conditions and behavior |
| --- | --- | --- | --- |
| `--mcp` | Switch, no value | Off | Starts the separate stdio server. Configure only `["--mcp"]` as its args. |
| `--allow-mcp-read` | Switch, no value | Off | Enables Viewer state and Note markers. |
| `--allow-mcp-playback` | Switch, no value | Off | Enables Seek, Play, Pause, Reverse, Step and Loop. |
| `--mcp-allowlist` | Path to allowlist JSON | No allowlist | Enables opening approved aliases and applying approved color presets. Paths inside the JSON must be absolute. |
| `--allow-mcp-notes` | Switch, no value | Off | Grants separate access to Note text as entered. |
| `--allow-mcp-stills` | Switch, no value | Off | Enables requesting local still approval and reading its status. The user selects the PNG destination in ShotMantle. |

```powershell
& $shotmantle --allow-mcp-read --allow-mcp-playback --mcp-allowlist "C:\Review\approved.json" --allow-mcp-notes --allow-mcp-stills
```

If you use a custom settings file, give Viewer and MCP client processes the same `SHOTMANTLE_SETTINGS_FILE` environment variable.

## Benchmark

| Flag | Accepted values | Default | Conditions and behavior |
| --- | --- | --- | --- |
| `--benchmark` | `FILE [SECONDS] [WARMUP_SECONDS] [IN OUT]` | 5 seconds, 0 warmup, full range | Starts benchmark mode. Measurement is 1–120 seconds and warmup is 0–120 seconds. To supply In–Out, include both preceding durations. In–Out selects at least two image-sequence frames using inclusive zero-based indexes. |

```powershell
& $shotmantle --benchmark "C:\Review\current.1001.exr" 5 2 0 47
```
