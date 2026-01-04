Frontend Interfaces
===================

This project includes HTML files for visualizing the input data.

Keyboard Monitor (keyboard_monitor.html)
----------------------------------------

The primary visualizer designed to be loaded as a Browser Source in OBS.

* **Function**: Receives keyboard events from the Python script and broadcasts them.
* **Events**: Listens for ``keyboard_event``.
* **Channels**: Broadcasts on ``keyboard_event`` channel.

Keyboard Listener (keyboard_listener.html)
------------------------------------------

A diagnostic or secondary display tool.

* **Function**: Listens for broadcasted events from the Monitor and logs them.
* **Usage**: Open in a separate browser window to debug or monitor events externally.
