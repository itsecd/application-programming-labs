# Lab Work No. 5. GUI

> **Twenty minutes:** build a window that opens the dataset from lab work No. 2 and lets you flip through the covers with buttons. Every record comes from the iterator; images are drawn with `QPixmap`.

## What you get

- `main_window.py` — an application window with buttons;
- choosing a dataset folder or an annotation file;
- a "next" button that gets the next path through the iterator and shows that file;
- variants 1-10: an image; variants 11-20: a composition with playback.

## How it works

The app is a window (`QMainWindow`) with widgets:

1. The user picks an annotation file or a folder (`QFileDialog`).
2. The app opens the annotation and creates the iterator over it (from lab work No. 2).
3. "Next" calls `next(iterator)` — the iterator returns a path.
4. The path becomes a `QPixmap` and is drawn in the window.

| Class | Role |
|---|---|
| `QApplication` | manages the app; one per program |
| `QMainWindow` | window with menus and a status bar |
| `QLabel` | text and image |
| `QPushButton` | button |
| `QFileDialog` | pick a file or a folder |
| `QVBoxLayout` / `QHBoxLayout` | widget layout |
| signals and slots | `button.clicked.connect(func)` |
| `QMessageBox` | errors and confirmations |
| `QPixmap` | the image in memory |

```py
import sys
from PyQt5.QtWidgets import QApplication, QMainWindow

app = QApplication(sys.argv)
window = QMainWindow()
window.show()
sys.exit(app.exec_())
```

`QPixmap("file.jpg")` loads the image; `pixmap.scaled(w, h, Qt.KeepAspectRatio)` shrinks it without distortion.

## Task

1. Create `main_window.py` with the GUI.
2. Import the image iterator from the lab work No. 2 files.
3. Let the user pick a dataset folder or an annotation file (which one depends on your iterator).
4. Add a "next" button: get the next path through the iterator and show the next file.
5. Variants 1-10: show the image at its original or a smaller size, keeping proportions (`QPixmap`).
6. Variants 11-20: show the composition title, duration and a play/stop button; switching compositions must stop the previous one (`QMediaPlayer` or equivalent).

Qt Designer may be used (not required).

## Style rules

1. PEP8. 2. Functions/classes, one job per function. 3. Type hints and docstrings. 4. Separate modules. 5. Entry point under `if __name__ == "__main__":`. 6. Exception handling.

Details with examples: [lab_guide.md](lab_guide.md).

## Variants

1-10 — images: show the image at its original size or smaller, preserving proportions (no distortion), drawn with `QPixmap`.

11-20 — audio: show the composition title, duration and a play/stop button; the previous composition must stop when switching to the next one. Use `QMediaPlayer` or a compatible library.

## Optional

- change the dataset from the app (add, remove, edit);
- features from labs 2-4;
- better presentation and data handling: zoom, a playback track, a pause button;
- anything related to your data.

Core functionality must keep working and stay clear.

## How to check it works

- Open the annotation: the first file is shown, and its path is in the status bar.
- "Next" always shows a different file; "Previous" goes back.
- The image is not distorted: proportions match the original.
- Switching compositions stops the old sound.
- A missing file shows a clear message instead of closing the window.

## Useful links

- [PyQt (doc)](https://doc.qt.io/qtforpython-5/contents.html)
- [Qt Designer](https://doc.qt.io/qt-6/qtdesigner-manual.html)
