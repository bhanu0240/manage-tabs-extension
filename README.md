# Manage Tabs — Google Dev Docs Tab Manager

## Overview

`manage-tabs` is a small Chrome extension that helps you find, focus, group, and ungroup open tabs that point to Google Chrome developer documentation (`developer.chrome.com`). It lists matching tabs in the extension popup and lets you create a tab group named "Google Dev Docs".

## Features

- Lists open tabs matching `https://developer.chrome.com/docs/webstore/*` and `https://developer.chrome.com/docs/extensions/*`.
- Click a list item to focus that tab and its window.
- Group all matching tabs into a `Google Dev Docs` tab group.
- Ungroup the matching tabs.

## Installation

1. Open a Chromium-based browser and go to `chrome://extensions`.
2. Enable *Developer mode*.
3. Click **Load unpacked** and select the `manage-tabs` directory.

## Usage

- Click the extension toolbar icon to open the popup.
- The popup displays a sorted list of matching Chrome Dev Docs tabs.
- Click a list item to switch to that tab and focus its window.
- Use the **Group Tabs** button to group all listed tabs into a tab group called `Google Dev Docs`.
- Use the **Ungroup Tabs** button to remove the tabs from their groups.

## Development

Key files:

- `manifest.json` — extension metadata, permissions, and popup entry ([manifest.json](manifest.json)).
- `popup/popup.html` — popup markup and template.
- `popup/popup.js` — popup logic: queries tabs, renders list, groups/ungroups tabs (`popup/popup.js`).
- `icons/` — extension icon assets.

Notes for developers:

- The popup queries tabs using `chrome.tabs.query()` with URL globs and requires the `tabGroups` permission declared in `manifest.json`.
- The file `popup/popup.js` focuses both the tab and its window when a list item is clicked.
- Listing and grouping only covers tabs whose URLs match the extension's intended doc routes.

## Permissions

This extension requests the following permissions (see `manifest.json`):

- `tabGroups` — to create and update tab groups.
- `host_permissions` for `https://developer.chrome.com/*` — to match tabs on the Dev Docs host.

## License

MIT
