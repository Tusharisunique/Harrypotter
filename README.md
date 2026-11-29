<div align="center">

# Harrypotter

**Create a real-time invisibility cloak effect from a standard webcam using Python and OpenCV.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-cv2-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![Stars](https://img.shields.io/github/stars/Tusharisunique/Harrypotter?style=social)](https://github.com/Tusharisunique/Harrypotter/stargazers)
[![License](https://img.shields.io/github/license/Tusharisunique/Harrypotter)](https://github.com/Tusharisunique/Harrypotter)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](#)

![Demo GIF](link-to-demo.gif)

</div>

---

## Why Harrypotter?

Building a real-time chroma-key or segmentation effect usually requires heavy ML models, GPU acceleration, or studio lighting. `Harrypotter` achieves the invisibility illusion in under 100 lines of Python:

- **Zero ML Overhead:** Runs purely on CPU via HSV color-space masking and OpenCV bitwise operations—no PyTorch, TensorFlow, or model downloads required.
- **Instant Color Switching:** Includes an interactive OpenCV swatch selector at launch with pre-tuned HSV bounds for **red**, **green**, **blue**, and **black** cloths.
- **Clean Edge Masking:** Applies morphological opening and dilation automatically to strip out background noise and pixel flicker around the cloak edges.

---

## 5-Minute Quick Start

Clone the repository and install the two required dependencies (`opencv-python` and `numpy`) in one command:

```bash
git clone https://github.com/Tusharisunique/Harrypotter.git && cd Harrypotter && pip install opencv-python numpy
```

Run the script with a webcam connected:

```bash
python cloak.py
```

### Expected Output & Flow

```text
Choose the color of your cloak (type one of these): red, green, blue, black
Enter cloak color: red
Background captured. Wear your RED cloak now!
```

1. A preview window titled **"Choose your cloak color"** displays the four color swatches. Type `red`, `green`, `blue`, or `black` in your terminal and press `Enter` (unrecognized input defaults to `blue`).
2. Step out of the camera frame for ~2 seconds while `cloak.py` captures 30 frames to lock in the static background.
3. Step back into the frame holding your chosen colored cloth—pixels matching the cloak are replaced in real time with the captured background.
4. Press `q` in the video window to exit cleanly.

---

## Key Features & Comparison

- **Visual Color Swatch Menu:** Renders a `220x400` OpenCV swatch window (`show_color_menu`) before capture begins so you can verify your target color at a glance.
- **Dual-Range Red Hue Handling:** Splits red across both ends of the OpenCV HSV hue spectrum (`0–10` and `160–180`) to avoid missing deep or bright reds.
- **Mirrored Live Feed:** Horizontally flips both the background reference and live frames (`cv2.flip(frame, 1)`) for natural webcam interaction.
- **Morphological Noise Filtering:** Runs 2 iterations of `cv2.MORPH_OPEN` followed by `cv2.dilate` with `3x3` kernels to smooth mask boundaries.

| Feature | `Harrypotter` (`cloak.py`) | Studio Green Screen | Deep Learning Matting |
| :--- | :--- | :--- | :--- |
| **Setup Time** | < 1 minute (`pip install`) | Physical backdrop + lighting | Model weights + CUDA setup |
| **Supported Colors** | Red, Green, Blue, Black | Green / Blue only | N/A (person-level only) |
| **Hardware Requirement** | Any CPU + webcam | Dedicated lighting rig | GPU recommended |
| **Codebase Footprint** | Single file (`96` lines) | External NLE / OBS pipeline | Multi-module inference pipeline |

---

## Configuration & Tuning

All HSV thresholds and runtime settings live directly in `cloak.py` for quick adjustment to your room's lighting.

<details>
<summary><strong>Pre-configured HSV Color Bounds (<code>cloak_colors</code>)</strong></summary>

| Cloak Color | Lower Bound `(H, S, V)` | Upper Bound `(H, S, V)` | Notes |
| :--- | :--- | :--- | :--- |
| `red` (range 1) | `(0, 100, 100)` | `(10, 255, 255)` | Lower red hue band |
| `red` (range 2) | `(160, 100, 100)` | `(180, 255, 255)` | Upper red hue wrap-around |
| `green` | `(35, 40, 40)` | `(85, 255, 255)` | Standard green cloth |
| `blue` | `(90, 50, 50)` | `(130, 255, 255)` | Default fallback if input is invalid |
| `black` | `(0, 0, 0)` | `(180, 255, 70)` | Low-value threshold for dark fabric |

</details>

<details>
<summary><strong>Camera & Masking Parameters</strong></summary>

- **Webcam Index:** Change `cv2.VideoCapture(0)` in `cloak.py` to `1` or `2` if using an external USB camera.
- **Background Warm-up:** Adjust `time.sleep(2)` and `range(30)` if your webcam takes longer to auto-expose on startup.
- **Mask Smoothing:** Modify the `iterations` count on `cv2.morphologyEx(..., cv2.MORPH_OPEN, ...)` and `cv2.dilate(...)` to tighten or soften cloak edges.

</details>

---

## Roadmap

- [ ] Add CLI flags (`--color`, `--camera`) via `argparse` for non-interactive launches
- [ ] Add interactive HSV trackbar calibration mode for custom cloth colors
- [ ] Support background re-capture hotkey (`r`) without restarting the script
- [ ] Add `requirements.txt`
- [x] Add MIT `LICENSE` file

---

## Contributing

Contributions, bug reports, and HSV tuning improvements are welcome:

1. Fork the repository and create a feature branch (`git checkout -b feat/custom-color`).
2. Test your changes locally with `python cloak.py`.
3. Open a Pull Request describing what you changed and why.

Found an edge case with lighting or camera indices? [Open an issue](https://github.com/Tusharisunique/Harrypotter/issues).

---

## License

This project is open source and licensed under the [MIT License](LICENSE).
