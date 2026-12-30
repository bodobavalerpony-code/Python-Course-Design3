# Turtle Clock (`Timer clock.py`)

**Author:** Bodoba III Adjaboule Satougle Valerpony Evrard (李德)
**Project File:** `Timer clock.py`  
**Language:** Python 3  
**Dependencies:** `turtle`, `time` (both Python Standard Library modules)  
**Version:** 1.0

---

## 1. Project Overview

The **Digital Turtle Clock** is a real-time digital clock application written in Python using the built-in `turtle` graphics library and the `time` module. It renders the current system time (`HH-MM=SS+`) using 7-segment display logic, redrawing the digits every second to keep the display synchronized with the system clock.

Each digit is constructed from seven individual line segments drawn with the turtle. Time separator characters (`-`, `=`, `+`) are replaced with colored colon (`:`) text rendered via `turtle.write()`, and the pen color changes for each time unit (hours in red, minutes in green, seconds in blue/yellow). The screen is cleared and redrawn in an infinite loop every second.

This project is an excellent educational example of:
- 7-segment display encoding
- Real-time loop scheduling
- Turtle graphics primitives (`penup`, `pendown`, `fd`, `right`, `left`, `write`, `pencolor`)
- String formatting with `time.strftime()`
- Screen animation control with `tracer()`

---

## 2. Features

- **Real-Time Clock:** Displays the current local time (`HH:MM:SS`) updated every second.
- **7-Segment Digit Encoding:** Draws digits `0`–`9` using boolean segment mapping lists.
- **Colored Time Units:**
  - Hours: `red`
  - Minutes separator: `green`
  - Seconds separator: `blue`
  - Final separator: `yellow`
- **Automatic Screen Refresh:** Uses `turtle.clear()` and re-initialization every loop iteration.
- **Fast Rendering:** Uses `tracer(30, 0)` to batch screen updates and avoid flickering.
- **No External Dependencies:** Runs on any standard Python 3 installation with Tk support.
- **Large 1920×1080 Canvas:** Configured for full-HD displays (configurable in `init()`).

---

## 3. Prerequisites

- **Python 3.x** (tested with Python 3.6+).
- **Tkinter / Tcl-Tk** (required by `turtle` for the GUI window). Usually bundled with standard Python on Windows/macOS; on Linux:
  ```bash
  sudo apt-get install python3-tk
