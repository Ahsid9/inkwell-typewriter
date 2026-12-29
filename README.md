# Inkwell Typewriter

A quiet, vintage writing desk for Windows. Type on an old typewriter, watch the
paper roll up, and stack your finished pages in a rainy study.


## Features

- Typewriter sounds, typebar strikes, carriage return and margin bell
- Close-up writing view (click the typewriter, press Esc to leave)
- A4 pages in Courier New 12, on cream or white paper
- Separate manuscripts, each in Classic mode (no erasing) or Modern mode
- Finished-page stack, and a wastebasket you can restore pages from
- Autosave, and export to Word or PDF
- Lamp, rain, and a sound mixer (rain, clock, thunder, fireplace, birds)


## Install

1. Download `Inkwell-Setup.exe` from the **Releases** page of this repository.
2. Run it. The app is not code-signed yet, so Windows SmartScreen may warn you.
   If you trust this download, choose **More info**, then **Run anyway**.

Your writing is stored on your own computer, in `Documents\Typewriter`.
Uninstalling the app does not delete it.

## Shortcuts

| Keys | Action |
|---|---|
| Ctrl+Enter | Finish page |
| Ctrl+M | Menu |
| Ctrl+E | Export |
| Ctrl+L | Lamp |
| F11 | Full screen |

## Run from source

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install PySide6 python-docx Pillow pyinstaller
python src/main.py
python -m unittest discover -s tests -v
```

To build the app, run `python build_app.py`, then compile `installer.iss`
with Inno Setup.

## Built with

Python, [PySide6 / Qt](https://doc.qt.io/qtforpython-6/) (used under the LGPL),
SQLite, [python-docx](https://python-docx.readthedocs.io/), Pillow,
PyInstaller and Inno Setup.

Artwork was created with an AI image generator.

## Version history

- **1.1.0**: room scene, lighting, sound mixer, journal menu, deleting
  manuscripts, remembered settings, PDF export
