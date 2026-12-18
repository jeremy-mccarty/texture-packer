# Texture Packer

Pack and unpack RGBA texture channels. Desktop app for Linux, Windows and macOS.

[![Python](https://img.shields.io/badge/python-3.12-blue)](https://www.python.org/) [![Latest Release](https://img.shields.io/github/v/release/jeremy-mccarty/texture-packer?logo=github&label=Release&color=blue)](https://github.com/jeremy-mccarty/texture-packer/releases/latest) [![Build](https://github.com/jeremy-mccarty/texture-packer/actions/workflows/build.yml/badge.svg)](https://github.com/jeremy-mccarty/texture-packer/actions/workflows/build.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

![Texture Packer screenshot](assets/screenshot.png)

## Download

Grab the latest build for your OS from the [Releases page](https://github.com/jeremy-mccarty/texture-packer/releases/latest): Linux, Windows or macOS. No Python needed.

## Features

- Split an RGBA texture into separate R, G, B and A grayscale images.
- Merge four grayscale images into one RGBA texture.
- Drag and drop on every input field.
- Checks image dimensions before packing.
- Timestamped, color-coded output log.
- Dark UI built with CustomTkinter and Pillow.

## Usage

**Unpack**

1. Click **Select Input** or drop a `.png` onto the field.
2. Click **Unpack Channels** and choose an output folder.
3. The R, G, B and A images are saved individually.

**Pack**

1. Click **Browse** or drop a `.png` onto each of the R, G, B and A fields.
2. Click **Pack into RGBA** and choose an output folder.
3. The merged texture is saved as a `.png`.

## Run from source

Requires Python 3.12.

```bash
git clone https://github.com/jeremy-mccarty/texture-packer.git
cd texture-packer
python -m venv venv
source venv/bin/activate        # Windows (PowerShell): .\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m app.main
```

## Build

Make a standalone executable with PyInstaller. The result lands in `dist/`.

```bash
pyinstaller --noconfirm --onefile --name TexturePacker app/main.py
```

Pushing a version tag such as `v1.0.0` makes GitHub Actions build Windows, macOS and Linux executables and attach them to a new release.

## License

MIT. See [LICENSE](LICENSE).
