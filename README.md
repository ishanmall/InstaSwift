# InstaSwift

**InstaSwift** is a Chrome extension for downloading Instagram photos and videos. It adds download controls directly to Instagram and provides a popup dashboard for monitoring profile scans and download progress.

The extension combines profile-media scanning, Reel discovery, carousel expansion, duplicate detection, and a background download queue to organise media into a consistent folder structure.

## ✨ Features

- **Full profile media download** — scan a public Instagram profile and queue its available posts and media for download.
- **Posts and Reels scanning** — collect profile grid posts and Reels in separate scan stages.
- **Three-room media organisation** — separates results into:
  - **Room 1 — Grid (G):** media found in the profile post grid.
  - **Room 2 — Reels (R \ G):** Reels not already present in the grid set.
  - **Room 3 — Duplicates (G ∩ R):** media detected in both sets.
- **Duplicate detection** — compares media identifiers, shortcodes, fingerprints, and normalised CDN paths to reduce duplicate downloads.
- **Carousel expansion** — resolves carousel items and handles individual image or video slides.
- **Multiple download entry points** — download a full profile, a particular post or Reel, or stories from the story tray.
- **Single-item download** — provides a dedicated action for the currently opened post or Reel.
- **Story download controls** — offers controls for the current story and stories available in a tray.
- **Multi-stage scanning** — uses Instagram page data and captured request patterns, with pagination and DOM-based scrolling/observer collection as fallback paths.
- **Background download queue** — downloads media through the Chrome Downloads API while the extension manages queued and active tasks.
- **Adaptive download scheduling** — adjusts concurrent downloads and request spacing based on observed download performance and failures.
- **Retry handling** — retries failed downloads with backoff and tracks failures.
- **Organised file paths** — saves files under `Instagram/<username>/` and sanitises filenames for filesystem compatibility.
- **Live progress dashboard** — displays Grid, Reels, duplicate, queued, saved, and download-velocity counters.
- **Manual stop control** — lets the user stop an active profile scan/download session.

## 🧭 How It Works

1. Open Instagram in Chrome and navigate to a public profile.
2. Use the **Download All** control added to the profile page, or open the InstaSwift extension popup and start a profile download.
3. InstaSwift scans profile posts and Reels, expands supported carousel media, and compares the collected sets.
4. Unique media items are added to the background download queue.
5. The popup dashboard displays scan counts and download progress.

For an individual post or Reel, open its Instagram page and use the dedicated download action. Story controls are shown when a supported story tray is available.

> **Note:** Instagram's website and internal endpoints can change. Availability and completeness may vary with account visibility, login state, Instagram changes, and browser restrictions. Private profiles are not supported by the profile scanner.

## 📊 Popup Dashboard

The extension popup provides live session information:

| Counter | Description |
|---|---|
| Grid | Media collected from the profile grid |
| Reels | Reels found outside the grid set |
| Duplicates | Items identified in both collections |
| Unique Queued | Unique media items queued for download |
| Saved | Successfully downloaded files |
| Velocity | Current estimated download completion rate |

## 🗂️ Download Organisation

Downloaded files are organised by Instagram username:

```text
Downloads/
└── Instagram/
    └── username/
        ├── shortcode.jpg
        ├── shortcode.mp4
        └── carousel_shortcode_2.jpg
```

If a filename already exists, Chrome's download conflict handling creates a unique filename rather than overwriting the existing file.

## 🛠️ Technology

- JavaScript
- Chrome Extensions Manifest V3
- Chrome Extensions APIs:
  - Downloads API
  - Tabs API
  - Runtime Messaging
  - Alarms API
  - Offscreen Documents API
- Content scripts and page-world request interception
- Instagram web page data and request-response handling
- GraphQL pagination support and DOM/IntersectionObserver-based collection
- Background service worker and asynchronous download queue

## 📦 Installation (Developer Mode)

1. Download or clone this repository:

   ```bash
   git clone https://github.com/ishanmall/InstaSwift.git
   ```

2. Open Chrome and visit:

   ```text
   chrome://extensions
   ```

3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the cloned `InstaSwift` project folder containing `manifest.json`.
6. Open Instagram in Chrome and use the extension controls.

## 📁 Project Structure

```text
InstaSwift/
├── manifest.json       # Manifest V3 configuration and permissions
├── background.js       # Download queue, scheduling, retries, and statistics
├── content.js          # Instagram page controls and content collection
├── interceptor.js      # Page-world request interception and data retrieval
├── popup.html          # Extension popup interface
├── popup.js            # Popup actions and live statistics
├── style.css           # Styles for injected Instagram controls
├── offscreen.html      # Offscreen document
└── offscreen.js        # Background heartbeat and offscreen lifecycle support
```

## 🔐 Permissions and Privacy

InstaSwift requests browser permissions required to communicate between its extension components, inspect the active Instagram tab, and save files through Chrome's download manager.

- Instagram page access is used to collect media information from the page and its requests.
- The Downloads permission is used to save files locally.
- The extension does not require a separate InstaSwift account or a project-owned cloud backend to perform its download workflow.

Use the extension only for content you own or have permission to download. Respect creators' rights, Instagram's terms, and applicable laws. Do not use downloaded content to violate privacy or redistribute copyrighted material without permission.

## 👨‍💻 Developer

**Ishan Mall**

- GitHub: [github.com/ishanmall](https://github.com/ishanmall)
- Portfolio: [portfolio-b1973.web.app](https://portfolio-b1973.web.app/)

---

*InstaSwift — an Instagram media downloader built as a Chrome extension.*
