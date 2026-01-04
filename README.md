# Python Keyboard Input for OBS

Real-time keyboard input visualization and logging for OBS Studio using Python and Web Technologies.

[**Full Documentation**](http://uuoocl.github.io/python_keyboard_input)

## Usage

This project provides two main ways to display keyboard input in OBS:

### 1. Browser Source (Recommended)
Use `keyboard_monitor_browserSource.py` to send keyboard events to an interactive HTML overlay.

1.  Add `keyboard_monitor.html` as a **Browser Source** in OBS.
2.  Go to `Tools` -> `Scripts` in OBS.
3.  Add `keyboard_monitor_browserSource.py`.
4.  In the script settings:
    *   Select the **Browser Source** you just created.
    *   (Optional) Change the **Event Name** (default is `keyboard_event`).
5.  All hotkeys registered by OBS will now trigger updates in the overlay.

### 2. Text Source
Use `keyboard_monitor_textSource.py` to directly update an OBS Text source.

1.  Add a **Text (GDI+)** or **Text (FreeType 2)** source in OBS.
2.  Add `keyboard_monitor_textSource.py` to your OBS Scripts.
3.  In the script settings, select your **Text Source**.

## Developer Overview

### Architecture
The project follows a decoupled architecture to allow for flexible visualization:

1.  **Input Capture (OBS Python API)**:
    The Python scripts (`keyboard_monitor_*.py`) use the OBS API to register a wide range of keyboard combinations as hotkeys. When a key is pressed, OBS triggers a callback.

2.  **Communication**:
    *   **Browser Source Path**: The script calls `javascript_event` on the target Browser Source, passing a JSON payload (e.g., `{"key": "Ctrl+C"}`).
    *   **Text Source Path**: The script directly updates the settings of the selected OBS text source.

3.  **Visualization (`keyboard_monitor.html`)**:
    The monitor page listens for the custom `keyboard_event`. Once received, it:
    *   Updates the UI with the new key.
    *   Re-broadcasts the event via the **Broadcast Channel API**.

4.  **External Monitoring (`keyboard_listener.html`)**:
    Because the monitor re-broadcasts events, you can open `keyboard_listener.html` in a standard browser window (outside of OBS) to see a live log of all keyboard activity captured by OBS, provided they share the same origin.

### Documentation
The technical documentation is built using Sphinx and can be found at [http://uuoocl.github.io/python_keyboard_input](http://uuoocl.github.io/python_keyboard_input).