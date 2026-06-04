# Tab Manager for Chrome Dev Docs

A small Chrome extension that helps you manage open tabs for the Chrome Developer Documentation site.

## What it does

- Lists open Chrome tabs matching `developer.chrome.com/docs/webstore/*` and `developer.chrome.com/docs/extensions/*`
- Displays each tab with title and docs pathname
- Lets you click a tab entry to make that tab active and focused
- Groups all matching tabs into a Chrome tab group named `DOCS`

## Installation

1. Open `chrome://extensions/`
2. Enable **Developer mode**
3. Click **Load unpacked**
4. Select this repository folder

## Usage

1. Click the extension icon to open the popup
2. Review the list of currently open Chrome Dev Docs tabs
3. Click any entry to focus that tab
4. Click **Group Tabs** to collect all matching tabs into a single group named `DOCS`

## Files

- `manifest.json` - Chrome extension manifest (Manifest V3)
- `popup.html` - Popup HTML UI
- `popup.css` - Popup styling
- `popup.js` - Logic for querying, focusing, and grouping tabs
- `images/` - Extension icon files

## Permissions

- `tabGroups` for creating and updating Chrome tab groups
- `host_permissions` for `https://developer.chrome.com/*` to query and manage matching documentation tabs

## Notes

This extension is focused on Chrome Developer Docs and will only show and group tabs with matching URLs.
