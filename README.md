# Convert to sRGB JPEG
This is a macOS Quick Action that converts images to sRGB and exports them as JPEG. I make most of my research figures in Keynote, and my typical workflow involves pasting a figure from Keynote into Preview using the Cmd+N shortcut (new from clipboard), saving as a PNG with alpha turned off, and optionally compressing it to jpeg before uploading to overleaf. For some reason, the colors always looked more washed out on overleaf than on my laptop, and I only recently found out that preview wasn't injecting the right image metadata into the saved png. The easy fix is to save as pdf instead, but this can still have big file sizes. Alternatively, use this macos quick action. 

![Screenshot](docs/screenshot.png)

## Install

1. Double-click `Convert to sRGB JPEG.workflow` (installs to `~/Library/Services`).
2. Open it in Automator and press ⌘S once to register it.
3. Enable it under System Settings → Extensions → Finder.

## Use

Right-click any image in Finder → **Quick Actions → Convert to sRGB JPEG**.
A `.jpg` is written next to the original (quality 85, originals untouched).
