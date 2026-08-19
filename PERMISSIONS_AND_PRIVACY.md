# Multi-Pane Sync — Privacy tab answers

## Permission justifications

### `windows`
Required to create, position, minimize, restore, and close the browser windows that make up a multi-pane session.

### `tabs`
Required to identify and track the tabs belonging to each pane, observe tab changes, display pane status, and send synchronization commands to the correct pane tabs.

### `storage`
Stores the active session layout, pane/window/tab identifiers, synchronization settings, window bounds, overlay positions, and the optional default start URL so the session can recover after Manifest V3 service-worker suspension.

### Host access / content script on `<all_urls>`
Multi-Pane Sync is designed to synchronize scrolling on arbitrary user-selected web pages. The content script detects the document or nested scroll container and applies user-requested synchronized scroll positions. It does not scrape or store page text.

## Remote code
**No.** All executable code is packaged with the extension. Multi-Pane Sync does not download or execute remote JavaScript or WebAssembly.

## Recommended user-data disclosures
The extension handles a limited amount of browsing/session data locally. Recommended categories to disclose in the current dashboard if presented:
- Web browsing activity (URLs/titles of tabs participating in the active multi-pane session)
- Website content and resources (in-page DOM/layout information is inspected only to locate scrollable containers; page text is not collected or stored)

No data is sent to a developer-operated server.

## Data-use certification
All handled data is used only to create the user's pane workspace and synchronize scrolling. It is not sold, used for advertising, or used for profiling.
