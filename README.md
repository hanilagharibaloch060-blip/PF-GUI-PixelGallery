# 🏮 Pixel Art Gallery Card: Coastal Lighthouse at Dusk

A 24×24 color-by-number pixel art gallery card built with **C++ and OpenGL** (Win32). The artwork is stored in a 2D array, drawn cell by cell inside a five-box card layout, and shown next to a color legend with live pixel counts.

**Made by Umme Hani Baloch**
Roll No: 260201048 | Section: BSCS-7B
Course: Programming Fundamentals Lab (GUI Project)

![Pixel Art Gallery Card](screenshot.jpg)

## ✨ Features

- 24×24 grid (576 cells) drawn from a 2D integer array
- 10 distinct colors (codes 0–9) mapped with a `switch-case` function
- Five-box card layout: outer frame, header, pixel canvas, color legend and stats, footer
- Dynamic counting of pixels per color, artwork pixels and colors used, done with nested loops and never hardcoded
- Color legend with swatches, names (1D string array) and live pixel counts
- Sharp text using OpenGL bitmap fonts (Consolas) and a DPI-aware window
- Press **ESC** or close the window to exit

## 🎨 Color Palette

| Code | Color | Used for |
|------|-------|----------|
| 0 | Midnight Sky | Background sky |
| 1 | Tower White | Lighthouse body, clouds |
| 2 | Crimson Red | Roof and stripes |
| 3 | Beacon Gold | Light beam |
| 4 | Moon Cream | Moon, stars |
| 5 | Deep Ocean | Sea |
| 6 | Wave Cyan | Foam and waves |
| 7 | Cliff Slate | Cliff, gallery rail |
| 8 | Dark Stone | Windows, door, rocks |
| 9 | Pine Green | Pine tree, grass |

**Stats:** 576 total cells, 300 artwork pixels, 10 colors used

## 🧠 Programming Concepts Used

Variables and constants, `string`, 1D arrays (color names and counts), 2D arrays (pixel grid), nested `for` loops, `if/else`, `switch-case`, and simple functions. No classes, structs, pointers, recursion or STL containers.

## 🛠️ Requirements

- Windows
- MinGW **g++** (C++17) on your PATH
- OpenGL (`opengl32`, included with Windows)

## ▶️ Build and Run

**Option 1: one click**

Double-click `build_and_run.bat`.

**Option 2: manual**

```bash
g++ -std=c++17 -O2 -Wall -Wextra main.cpp -o pixel_gallery.exe -lopengl32 -lgdi32 -luser32 -mwindows -static
pixel_gallery.exe
```

## 📁 Project Structure

```
PF-GUI-PixelGallery/
├── main.cpp            # Full source code
├── build_and_run.bat   # Compile and launch script
├── pixel_gallery.exe   # Prebuilt executable
├── screenshot.jpg      # Preview image
└── README.md
```

## ✏️ Customize

Edit the details near the top of `main.cpp`:

```cpp
string ART_TITLE    = "COASTAL LIGHTHOUSE AT DUSK";
string STUDENT_NAME = "UMME HANI BALOCH";
string ROLL_NO      = "260201048";
string SECTION      = "BSCS-7B";
```

To change the artwork, edit the `pixelGrid` array (values 0–9). The legend counts update automatically.

## 👩‍💻 Author

**Umme Hani Baloch**, BSCS-7B
