# WebPow

macOS desktop utility that batch-converts images to WebP. Drag image files into the window, pick a quality, optionally cap the output size, and convert them in one pass.

## Features

- Drag and drop multiple images, or use File > Add Files. The file list supports right-click Remove Selected and Remove All.
- Quality slider from 0 to 100, default 80.
- Optional Resize Output with maximum width and maximum height; aspect ratio is kept and the image is thumbnailed to fit.
- Conversion runs off the UI thread in a Qt thread pool. Each output file is written next to its source with `.webp` appended to the full filename.
- The Convert button and quality slider are disabled while a batch runs.

## Requirements

- Python 3 with PySide2 and Pillow, as pinned in `requirements.txt` (Pillow 5.2.0, PySide2 5.11.0a1 dev build, PyInstaller dev build).
- macOS for the PyInstaller packaging script; the app itself is a Qt desktop window.

## Running

```sh
pip install -r requirements.txt
python3 webpow.py
```

`webpow.py` is a single-file app. `MyWidget` builds the window, file list, quality slider, and resize controls; `Converter` is the QRunnable that opens each image with Pillow and saves WebP with the selected quality and `method=6` using `Image.open` and `img.save`.

## Packaging

`build.sh` runs PyInstaller with a macOS bundle identifier, the icon, and a spec file:

```sh
pyinstaller --clean -y --windowed --osx-bundle-identifier app.webpow.webpow -i icons.ics webpow.spec
```

`webpow.spec` is not checked in, and the script's icon path is `icons.ics` while the repo contains `icons.icns`, so those paths need correcting before the script can run.

## Layout

| Path | Purpose |
| --- | --- |
| `webpow.py` | Qt window, drag and drop, quality and resize controls, conversion logic |
| `requirements.txt` | Python dependencies |
| `build.sh` | PyInstaller packaging command |
| `icons.icns` | App icon |
| `assets/` | Sketch source and PNG artwork |
