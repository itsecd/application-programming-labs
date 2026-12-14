# Lab Work No. 3. Working with Multidimensional Arrays

> **Ten minutes:** load a file from lab work No. 2 (a cover or a sound), apply the three transformations of your variant, show before/after on a plot, and save the result.

## What you get

- a new image or audio file with the transformations applied;
- a matplotlib plot with the original and the result;
- a terminal command: input path, output path and variant parameters.

## How it works

An image is an array of pixels: width, height, channels (1 = grey, 3 = RGB, 4 = RGB + alpha).
Audio is an array of samples (1D = mono, 2D = stereo) with values from `-1.0` to `1.0`; duration = samples / sample rate (44100 Hz = CD).

`numpy` operates on those arrays, `opencv-python` and `soundfile` read/write files, `matplotlib` draws the plot.

## Task

1. Load an image or audio file from lab work No. 2.
2. Print its size (W×H for an image, samples and rate for audio).
3. Apply the three transformations of your variant.
4. Plot the original and the result with axis labels and a title.
5. Save the result to a new file.

Paths and variant parameters go through command-line arguments.

## Style rules

1. PEP8. 2. Functions/classes, one job per function. 3. Type hints and docstrings. 4. Separate modules. 5. Entry point under `if __name__ == "__main__":`. 6. Exception handling.

Details with examples: [lab_guide.md](lab_guide.md).

## Transformations

These are building blocks, not variants — a variant is three numbers from this list.

Images (1-15)

| # | Does |
|---|---|
| 1 | Crops from the top-left to given size |
| 2 | Resizes to given size |
| 3 | Sticks two images together |
| 4 | Rotates by a given angle |
| 5 | Inverts colours |
| 6 | Converts to greyscale |
| 7 | Converts to binary |
| 8 | Swaps channels |
| 9 | Mirrors the image |
| 10 | Overlays a second image, semi-transparent |
| 11 | Makes a puzzle: cuts into n parts, reassembles randomly |
| 12 | Overlays white noise |
| 13 | Overlays a frame (drawn or provided) |
| 14 | Makes it circular (outside the circle = black/white/transparent) |
| 15 | Adds a gradient (one side gets lighter) |

Audio (16-29)

| # | Does |
|---|---|
| 16 | Lowers sample amplitude by a given amount |
| 17 | Raises sample amplitude by a given amount |
| 18 | Trims length to a given range |
| 19 | Concatenates two audio files |
| 20 | Plays audio backwards |
| 21 | Silence filter: removes parts below a threshold |
| 22 | Mixes two audio files |
| 23 | Echo: adds a delayed copy |
| 24 | Speeds up by a given factor |
| 25 | Slows down by a given factor |
| 26 | Adds white noise |
| 27 | Caps values above a threshold |
| 28 | Smooths with `numpy.convolve` |
| 29 | Boosts high frequencies: original minus smoothed |

## Variants

| # | Transformations |
|---|---|
| 1 | 1, 4, 10 — crop, rotate, semi-transparent overlay |
| 2 | 2, 6, 9 — resize, greyscale, mirror |
| 3 | 3, 5, 6 — combine, invert, greyscale |
| 4 | 4, 7, 9 — rotate, binary, mirror |
| 5 | 5, 11, 12 — invert, puzzle, noise |
| 6 | 6, 14, 15 — greyscale, circular, gradient |
| 7 | 7, 2, 13 — binary, resize, frame |
| 8 | 8, 3, 12 — swap channels, combine, noise |
| 9 | 9, 13, 8 — mirror, frame, swap channels |
| 10 | 3, 7, 11 — combine, binary, puzzle |
| 11 | 16, 23, 26 — quieter, echo, noise |
| 12 | 17, 18, 20 — louder, trim, reversed |
| 13 | 18, 21, 25 — trim, silence filter, slow |
| 14 | 19, 26, 28 — concat, noise, smooth |
| 15 | 20, 21, 22 — reversed, silence filter, mix |
| 16 | 21, 24, 28 — silence filter, speed up, smooth |
| 17 | 22, 23, 29 — mix, echo, high frequencies |
| 18 | 23, 25, 27 — echo, slow, cap |
| 19 | 24, 19, 29 — speed up, concat, high frequencies |
| 20 | 25, 26, 28 — slow, noise, smooth |

## How to check it works

- The plot has two images/audio and labels (requirement 4).
- The result size matches the variant parameters.
- The output file opens: `cv2.imread` must not return `None`.

## Useful links

- [numpy (doc)](https://numpy.org/doc/stable/index.html)
- [OpenCV (doc)](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html)
- [scikit-image](https://scikit-image.org/docs/stable/)
- [SoundFile (doc)](https://python-soundfile.readthedocs.io/en/latest/)
- [matplotlib](https://matplotlib.org/stable/index.html)
