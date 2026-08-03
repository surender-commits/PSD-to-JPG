# PSD to JPG

A lightweight Windows utility that adds a **"To JPG"** option to the right-click menu for Photoshop (.PSD) files, allowing instant conversion to JPG using ImageMagick.

Perfect for users who want a fast PSD-to-JPG workflow without opening Adobe Photoshop.

---

## Screenshots

<img src="https://github.com/surender-commits/PSD-to-JPG/blob/main/PSD-to-JPG.jpg"  width="auto" height="auto" >

## Features

* Convert PSD files directly from Windows Explorer
* High-quality JPG output (300 DPI, Quality 100)
* Preserves transparency with white background flattening
* Output saved alongside the original PSD
* Lightweight and portable
* No Photoshop required
* No internet connection required

---

## Project Structure

```text
PSD-to-JPG/
│
├── Add To JPG.reg
├── Remove To JPG.reg
│
└── C/
    └── PSD to JPG/
        │
        ├── psd-to-jpg.bat
        │
        └── ImageMagick/*.*
```

---

## Installation

### Step 1

Copy the project folder to:

```text
C:\PSD to JPG\
```

Required structure:

```text
C:\PSD to JPG\
│
├── psd-to-jpg.bat
│
└── ImageMagick\*.*
```

### Step 2

Run:

```text
Add To JPG.reg
```

### Step 3

Accept the Windows Registry prompt.

### Step 4

Right-click any PSD file.

You should now see:

```text
To JPG
```

in the context menu.

---

## Usage

1. Locate a PSD file.
2. Right-click the file.
3. Click:

```text
To JPG
```

4. Wait for the conversion to complete.
5. The JPG file will be created in the same folder.

### Example

```text
Banner.psd
      ↓
Banner.jpg
```

---

## How It Works

```text
PSD File
    ↓
Context Menu
    ↓
Batch Script
    ↓
ImageMagick
    ↓
JPG Output
```

The script:

1. Receives the selected PSD file.
2. Loads the first PSD layer/artboard.
3. Applies a white background.
4. Renders at 300 DPI.
5. Exports a JPG file.

---

## Conversion Settings

```text
magick.exe input.psd[0] ^
-background white ^
-flatten ^
-density 300 ^
-quality 100 ^
output.jpg
```

| Setting       | Value           |
| ------------- | --------------- |
| Density       | 300 DPI         |
| Quality       | 100             |
| Background    | White           |
| Layer Used    | First PSD Layer |
| Output Format | JPG             |

---

## Requirements

* Windows 10 or Windows 11
* ImageMagick (included in the project)
* PSD files

---

## Uninstallation

Run:

```text
Remove To JPG.reg
```

Then delete:

```text
C:\PSD to JPG\
```

---
