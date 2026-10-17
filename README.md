# Browser Photo Booth

A browser-based photo booth built with HTML, CSS, and vanilla JavaScript. It uses the webcam and Canvas API to capture a sequence of four photos, apply visual filters, and compose a downloadable PNG photo strip.

[Open the GitHub Pages demo](https://aimanrosman.github.io/Photo-Booth/)

## Features

- Mirrored live camera preview.
- No filter, grayscale, dark, vintage, and ethereal effects.
- A three-second countdown before each of four captures.
- A photo strip preview with date and time.
- PNG download and controls to start a new set of photos.
- A responsive layout that stacks the camera and preview on smaller screens.

## Run locally

The project is contained in [index.html](index.html) and has no package installation or build step. Serve the folder with a local static server, or use the hosted HTTPS demo.

For example, if Python is installed:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://localhost:8000/`, grant camera access, choose a filter, and select **Start**. Wait for all four captures, then select **Download Photos**. Camera access requires browser permission and a supported secure context such as HTTPS or localhost.

## Implementation

`navigator.mediaDevices.getUserMedia()` supplies the preview stream. Each capture is drawn to a 400 × 300 canvas, transformed to match the mirrored preview, filtered, and stored as a PNG data URL in memory. A second canvas arranges the photos into a vertical strip for download. Markup, styles, and application logic live in one file.

## Privacy and current limitations

Photo capture, preview, and PNG composition run in the browser. The current page has no persistent photo store. Closing or refreshing the page clears its in-memory photo list; downloaded files remain wherever the user saves them.

The **Send to Email** control posts the email address and photo strip to `/send-email`, but this repository includes no server implementation for that endpoint. Email delivery is therefore unavailable on GitHub Pages. Use the download feature; any future email service needs its own consent, validation, retention, and abuse controls.

Camera access starts when the page loads after permission is granted. **Reset** clears the photo sequence and filter but does not stop the camera stream; close the tab or revoke permission to end access. The background image is hosted externally and generates a request to that provider.

This is a front-end prototype. Capture readiness checks, cancellation during a countdown, reliable image loading before strip export, and an explicit camera stop control are areas for improvement. Automated browser tests are not included. Confirm permission to redistribute the external background asset before reusing it.
