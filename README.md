# Tab to QR

A browser extension that converts the current tab's URL into a QR code.

## Status

Functional.

## Requirements

- Browser supporting Manifest V3 extensions (e.g., Chrome, Chromium).

## Installation

1. Clone this repository.
2. Open your browser's extensions page (e.g., `chrome://extensions/`).
3. Enable "Developer mode".
4. Click "Load unpacked" and select the repository directory.

## Run

Click the extension icon in the browser toolbar to display the QR code for the active tab.

## Layout

- `manifest.json`: extension configuration
- `popup.html`: extension popup interface
- `popup.js`: script for URL retrieval and QR generation
