# VisionMark — Privacy tab answers

## Permission justifications

### `storage`
Stores annotations, notes, drawing data, page metadata, thumbnails, interface preferences, sync preferences, and diagnostics locally in the browser.

### `unlimitedStorage`
VisionMark can store user-created notes, drawings, thumbnails, and attachments that may exceed the small default extension-storage quota. This permission prevents user-created annotation data from being truncated by the normal quota.

### `tabs`
Used to open VisionMark internal pages, navigate from the Library back to annotated pages, inspect the active tab when requested by the user, coordinate capture, and notify/open tabs that contain VisionMark annotations.

### `activeTab`
Used when the user explicitly invokes VisionMark on the current tab, especially for tabs that were already open before the extension was installed/reloaded.

### `scripting`
Used only for user-initiated fallback injection of VisionMark's local content script/CSS into the current eligible tab when the normal declared content script is not already present.

### `downloads`
Used only when the user explicitly exports or downloads a page capture or VisionMark data/diagnostic file.

### `identity`
Used for the optional Google Drive sign-in and OAuth flow when the user chooses to enable Drive synchronization.

### Host access: `http://*/*`, `https://*/*`, `file:///*` / `<all_urls>`
VisionMark is a general-purpose web-page annotation tool and must be able to place, restore, edit, and navigate annotations on the pages the user chooses to annotate. Access is used only for the extension's visible annotation and capture features.

### `https://www.googleapis.com/*`
Used only for the optional Google Drive `appDataFolder` synchronization feature.

### `https://accounts.google.com/*`
Used only to complete the user-initiated Google OAuth sign-in flow for optional Drive synchronization.

## Remote code
**No.** VisionMark does not execute remotely hosted JavaScript, WebAssembly, or other remote executable code. All executable extension code is packaged with the extension. Network access to Google is data/API traffic only.

## Recommended user-data disclosures
VisionMark handles user data because it operates on web pages, stores page URLs/annotation records, and optionally synchronizes user-created data. Recommended categories to disclose in the current dashboard if presented:
- Website content and resources
- Web browsing activity (page URLs associated with annotations/library records)
- User-generated content (notes, text, highlights, drawings, annotation metadata)
- Authentication information (Google OAuth access token handled locally when Drive sync is enabled)

VisionMark does **not** use user data for advertising, profiling, creditworthiness, or sale to third parties.

## Data-use certification
All handled data is used only to provide the extension's stated annotation, capture, library, export/import, and optional synchronization features. Data is not sold and is not used for personalized advertising.
