# Virtual Hand-Controlled Mouse

This project transforms your hand gestures into precise mouse actions using your webcam. Built on **Python**, it utilizes computer vision to track your hand and enables seamless control of your desktop cursor, clicks, and scrolling.

A key innovation is the inclusion of a robust **superpixel-based hand region isolation** module, designed to filter out background noise and common vision artifacts (like textured surfaces or "fingerprint-like" noise on the hand itself), ensuring cleaner gesture recognition.

---

## Features & Capabilities

* **Cursor Control:** Move the cursor using the position of your **index fingertip**.
* **Left Click:** Execute a left click with a **thumb-to-index finger pinch**.
* **Right Click:** Perform a right click using an **index-to-middle finger pinch**.
* **Scrolling:** Control vertical scrolling speed and direction by changing the **distance between your index and middle fingers**.
* **Zoom (In/Out):** Utilize a **two-hand gesture** where dynamically stretching or closing the distance between the hands controls the zoom level.
* **Enhanced Stability:** Incorporates a **moving average filter** for smooth, predictable pointer movement, reducing jitter.

### Advanced Hand Region Isolation

To maximize accuracy, the system employs **Superpixel Segmentation (SLIC)** to isolate the hand region:

1.  Frame is converted to the **LAB colorspace**.
2.  **SLIC** is applied, generating clean, color-consistent clusters (superpixels).
3.  Superpixels overlapping the MediaPipe hand landmarks are identified and used to create a **refined binary mask**.
4.  The mask extracts a clean hand region, effectively **removing background noise** and improving gesture recognition reliability.

---

## Tech Stack

* **Python 3.x**
* **OpenCV:** Core computer vision tasks.
* **MediaPipe:** Real-time, high-accuracy hand landmark detection.
* **PyAutoGUI:** OS-level control for simulating mouse and keyboard inputs.
* **scikit-image:** Utilized specifically for **SLIC superpixel segmentation**.
* **NumPy:** Efficient array and vector operations.

---

## Setup and Installation

### Project Structure

```bash
virtual-mouse/
│
├── main.py                 # Core control loop and gesture detection
├── hand_segment.py         # Superpixel isolation logic
├── utils.py                # Smoothing filters and distance calculations
├── requirements.txt        # Project dependencies
└── README.md               # Documentation
````

### Steps

1.  **Environment Setup**
    It is highly recommended to use a virtual environment:

    ```bash
    conda create -n vmouse python=3.10
    conda activate vmouse
    ```

2.  **Install Dependencies**
    Install all necessary libraries:

    ```bash
    pip install opencv-python mediapipe pyautogui scikit-image numpy
    ```

### Running the Application

Ensure your webcam is enabled and run the main script:

```bash
python main.py
```

-----

## Gesture Quick Reference

| Gesture | Action | Description |
| :--- | :--- | :--- |
| **Index Finger Up** | Move Cursor | Index fingertip drives the pointer. |
| **Thumb + Index Pinch** | Left Click | A simple 'pinch' motion. |
| **Index + Middle Pinch** | Right Click | A 'two-finger pinch' motion. |
| **Finger Gap Change** | Scroll | Varying the distance between index and middle fingers. |
| **Two-Hand Stretch** | Zoom In/Out | Moving two hands closer/further apart. |

-----

## Challenges and Future Roadmap

### Known Issues

  * **System Latency:** On older or low-power systems, PyAutoGUI operations can introduce minor input delays.
  * **Lighting Sensitivity:** MediaPipe's landmark detection accuracy is highly dependent on good, consistent lighting.
  * **Zoom Jitter:** The two-hand zoom gesture can occasionally be unstable if the hands are very close to the camera.

### Next Steps & Improvements

  * Implement **Kalman filtering** for *ultra-smooth* and predictive cursor movement.
  * Explore GPU acceleration for the superpixel segmentation process.
  * Introduce **multi-mode gestures** (e.g., a "mode switch" gesture) to expand functionality.
  * Integrate sophisticated background subtraction techniques for high-contrast, unstable environments.

-----

## License

This project is licensed under the **MIT License**.
