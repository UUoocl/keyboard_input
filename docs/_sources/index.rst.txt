.. Python Keyboard Input documentation master file.

Welcome to Python Keyboard Input's documentation!
=================================================

.. toctree::
   :maxdepth: 2
   :caption: Contents:

   backend
   frontend

Project Overview
================

This project enables real-time keyboard input visualization within OBS Studio using Python scripting and Browser Sources.

Architecture
------------

1. **Python Script (Backend)**: Runs inside OBS. Hooks into input events and dispatches them to a Browser Source via `javascript_event`.
2. **Browser Source (Monitor)**: An HTML/JS page loaded in OBS. It receives the event, displays the key, and re-broadcasts it using the Broadcast Channel API.
3. **External Listeners**: Other browser windows can subscribe to the Broadcast Channel to receive the same input data in real-time.

Commentary
----------

This setup decouples the input capture (handled by OBS's Python API) from the visualization (handled by standard Web Technologies). This allows for highly customizable skins using CSS and HTML without modifying the backend logic.

Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`