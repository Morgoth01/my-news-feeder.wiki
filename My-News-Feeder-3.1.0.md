> Version status: This page documents My News Feeder 3.1.0.

# My News Feeder Wiki

Welcome to the My News Feeder Wiki.

In this wiki you will find a complete guide to help you discover features, configure the app, and get the best reading experience.

## Table of Contents

- [My News Feeder Wiki](#my-news-feeder-wiki)
  - [Table of Contents](#table-of-contents)
  - [1. Requirements](#1-requirements)
  - [2. Installation](#2-installation)
  - [3. First Run](#3-first-run)
  - [4. Main UI Overview](#4-main-ui-overview)
    - [Left side explained](#left-side-explained)
  - [5. Feed Management](#5-feed-management)
    - [You can:](#you-can)
    - [Recommended workflow](#recommended-workflow)
  - [6. Refresh Modes](#6-refresh-modes)
    - [Manual refresh](#manual-refresh)
    - [Auto refresh (interval-based)](#auto-refresh-interval-based)
    - [Live refresh (short interval)](#live-refresh-short-interval)
  - [7. Reading Articles](#7-reading-articles)
    - [Standard view](#standard-view)
    - [Show Content](#show-content)
    - [Reader Mode](#reader-mode)
    - [Open article in separate window](#open-article-in-separate-window)
    - [Article actions](#article-actions)
  - [8. Library, Show All, and Archive](#8-library-show-all-and-archive)
    - [Library](#library)
    - [Show All](#show-all)
    - [Archive retention and cleanup](#archive-retention-and-cleanup)
  - [9. Important Feeds and Notifications](#9-important-feeds-and-notifications)
    - [Latest Important Feeds window](#latest-important-feeds-window)
    - [Retention and cleanup](#retention-and-cleanup)
  - [10. Settings](#10-settings)
    - [General](#general)
    - [Refresh](#refresh)
    - [Feed Settings](#feed-settings)
    - [Adblocker](#adblocker)
      - [What it does](#what-it-does)
      - [Filter lists used](#filter-lists-used)
      - [Update and caching behavior](#update-and-caching-behavior)
      - [Custom local block list](#custom-local-block-list)
      - [Important scope and limitations](#important-scope-and-limitations)
    - [Filtering and Notifications](#filtering-and-notifications)
      - [A) Hide advertisement articles (keyword-based feed filtering)](#a-hide-advertisement-articles-keyword-based-feed-filtering)
      - [B) Desktop notifications for important items](#b-desktop-notifications-for-important-items)
    - [Tools](#tools)
  - [11. Keyboard Shortcuts](#11-keyboard-shortcuts)
  - [12. Data, Backup, and Migration](#12-data-backup-and-migration)
    - [Import and Export Feed Configurations (OPML / JSON)](#import-and-export-feed-configurations-opml--json)
    - [Export](#export)
    - [Import](#import)
    - [Format Guidance](#format-guidance)
    - [Example OPML File (Generic)](#example-opml-file-generic)
    - [Example JSON File (Generic)](#example-json-file-generic)
    - [OPML and JSON Import Behavior](#opml-and-json-import-behavior)
    - [Backup Strategy (Recommended)](#backup-strategy-recommended)
  - [13. Performance Tips](#13-performance-tips)
  - [14. Uninstall and Full Cleanup](#14-uninstall-and-full-cleanup)
  - [15. Troubleshooting](#15-troubleshooting)
    - [Slow refresh spikes](#slow-refresh-spikes)
    - [Reader Mode shows limited content](#reader-mode-shows-limited-content)
    - [Notifications not opening article](#notifications-not-opening-article)

## 1. Requirements

- Windows 10/11 (x64)
- .NET 9 Desktop Runtime ([Download for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/9.0))
- Microsoft Edge WebView2 Runtime (normally already available on Windows 10/11)

## 2. Installation

1. Download the latest release package ([Download latest release](https://github.com/Morgoth01/my-news-feeder/releases))
2. Extract the ZIP.
3. Run `MyNewsFeeder.exe`.

## 3. First Run

On first start, configure your feed list in **Manage Feeds**:

1. Add one or more feed URLs (RSS or Atom).
2. Optionally create categories.
3. Mark selected feeds as **Important** if you want desktop notifications for them.
4. Activate desktop notifications in the app settings if needed.
5. Click **Refresh** to load articles.

## 4. Main UI Overview

The main window is built for quick scanning and quick article handling:

- **Top bar**
  - `Manage Feeds`
  - `Help` menu (`Help`, keyboard shortcuts, update check, about)
  - `Settings`
  - keyword filter
  - `Refresh`
  - important-notifications bell icon
- **Left side**
  - navigation tiles such as `My Feeds`
  - `Library` access for saved article workspaces like `Pinned`, `Read Later`, and `Archive`
  - `Show All` for opening a per-feed browsing window with all currently available items from that feed
- **Center**
  - the current article list for the selected feed, category, or `All Articles` view
- **Right side**
  - article content panel for feed summary, reader mode, or integrated web content

The main window is effectively a three-column workspace:

- **Feeds column**
  - category and feed navigation
  - can be collapsed with the chevron in the column header
- **Article list column**
  - shows the articles for the current selection
  - can also be collapsed with its own chevron
- **Preview/content column**
  - shows summary, `Reader Mode`, or `Show Content`

### Left side explained

- **My Feeds**
  - Your normal working view with category and feed navigation on the left.
  - The article list in the center updates based on the selected feed or category.
- **Library**
  - Opens a dedicated saved-article workspace with modes for:
  - `Pinned`
  - `Read Later`
  - `Archive`
- **Show All**
  - Opens a separate window for one feed at a time.
  - Useful when you want to browse all currently available items from that feed without leaving the main window.

## 5. Feed Management

Open **Manage Feeds** to manage all sources.

### You can:

- Add feed URLs
- Edit feed name, URL, and category
- Enable/disable feeds
- Mark feeds as **Important**
- Remove feeds
- Add/remove categories
- Reorder feeds
- Import and export feed configurations (`OPML` / `JSON`)

### Recommended workflow

- Keep only active, reliable feeds enabled.
- Use categories to structure high-volume feed sets.
- Mark only high-value feeds as Important to reduce alert noise.

## 6. Refresh Modes

### Manual refresh

- Click **Refresh** or use `Ctrl+R` / `F5`.

### Auto refresh (interval-based)

- Configure periodic refresh in Settings (minutes-based).

### Live refresh (short interval)

Live mode supports short intervals:

- `60s`: recommended baseline
- `30s`: aggressive
- `10s`: higher load and higher timeout/rate-limit risk

Live refresh runs updates in the background to reduce UI disruption.

## 7. Reading Articles

### Standard view

- Select an article to load its summary/preview.
- Use keyword search to narrow results.
- In `All Articles`, items are ordered by category order, then feed order, then published date descending inside each feed.

### Show Content

`Show Content` opens the original article inside the app using the integrated browser.

- Lets you stay inside the app instead of switching to your external browser
- The first `Show Content` load after app start can be a bit slower than later loads
- Some sites with custom embedded video players may require `Allow Media`
- `Allow Media` relaxes media blocking only for the current page and does not enable autoplay
- `F11` enters fullscreen for reading views, and `Esc` or `Exit Fullscreen` leaves fullscreen again

### Reader Mode

Reader Mode extracts cleaner article text and reduces page clutter.

- Toggle Reader Mode from article actions
- Works in the main window, `Show All`, and in separate article windows
- Some sites with strong cookie walls may provide partial extraction only

### Open article in separate window

- Double click on an article to open it in a separate article window.
- The separate article window provides:
  - `Show Content`
  - `Reader Mode`
  - `Refresh`

### Article actions

Common article actions include:

- Pin
- Read Later
- Archive
- Mark Unread
- Copy Link
- Open article in separate window

## 8. Library, Show All, and Archive

### Library

The Library is the saved-article workspace of the app.

It is used for:

- `Pinned` articles
- `Read Later` articles
- `Archive` articles

In the Library you can:

- Browse saved items in a dedicated window
- Use filters and grouping
- Sort from the top controls or by clicking supported table headers
- Select multiple articles with the left checkbox column
- Open items with double click
- Use the preview panel on the right
- Open links externally
- Copy links
- Mark articles as unread
- Switch between `Pinned`, `Read Later`, and `Archive`

Library also supports:

- labels with reusable colors
- private notes
- saved views for recurring filter/sort setups
- `Show Content`, `Reader Mode`, fullscreen, and `Allow Media` in reading views

### Show All

`Show All` opens a separate browsing window for the currently loaded feed content.

You can open `Show All` in two ways:

- use the `Show All` button on the left side of the main window
- right-click a feed in the main window and choose `Show All`

It is useful when you want to:

- review many loaded items in one list
- inspect articles without staying in the main grouped view
- switch to another feed from the built-in feed dropdown
- use `Show Content`, `Reader Mode`, `Refresh Page`, fullscreen, and `Allow Media` in a separate window
- use `Ctrl+PageUp` / `Ctrl+PageDown` to switch to the previous or next feed

`Show All` is not the same as the Archive:

- `Show All` works with currently loaded feed items
- `Archive` is your long-term saved storage for archived articles

### Archive retention and cleanup

The Archive includes a retention area for automatic or manual cleanup.

- Available retention periods:
  - `7 days`
  - `30 days`
  - `90 days`
  - `180 days`
  - `365 days`
- Older archived items are deleted from the Archive according to the selected retention period
- You can run cleanup manually with `Apply Cleanup Now`
- Manual cleanup asks for confirmation before deleting archived items

## 9. Important Feeds and Notifications

Important notifications are generated for new items that match your important criteria:

- Feed is marked as **Important**, or
- item matches configured important keywords

Desktop notifications are triggered for newly detected important items during refresh.

Important keyword notifications are based on the configured important keywords in `Settings`, not on the main-window keyword search field.

Live Refresh is recommended if you want near-real-time notifications.

### Latest Important Feeds window

You can open this window:

- from the header bell icon
- from the tray icon context menu
- via shortcut `Ctrl+I`

Capabilities:

- list latest important entries
- open article
- copy link
- clear one entry
- clear all entries
- use actions such as `Pin`, `Read Later` or `Archive`

### Retention and cleanup

- Retention options: `24 hours`, `3 days`, `7 days`, `Never`
- Maximum stored entries: `200`
- Entries are persisted across app restarts

## 10. Settings

The Settings window is organized by topics.

### General

- Dark Mode
- Show Content Always-On

### Refresh

- Auto refresh enable/disable
- Refresh interval
- Live refresh behavior options

### Feed Settings

- Max articles per feed
- Feed display and related feed-loading behavior

### Adblocker

The AdBlocker is applied to in-app web content (`WebView2`). It blocks ad/tracker requests before content is rendered.

#### What it does

- Intercepts web requests from the embedded browser
- Blocks known ad/tracker domains and URL patterns
- Suppresses many popup-style requests/new windows
- Uses local cache for filter lists and updates them automatically

#### Filter lists used

My News Feeder combines multiple sources:

- `EasyList`
- `EasyPrivacy`
- `FanboysAnnoyance`
- `StevenBlackHosts`
- `AdGuardBase`
- `UBlockOriginFilters`

These lists cover typical ad servers, tracking scripts, annoyance widgets, and known telemetry endpoints.

#### Update and caching behavior

- Filter list files are stored in the local `FilterLists` folder
- Lists are refreshed automatically about every 24 hours
- You can trigger a manual update from **AdBlocker Settings**
- If an online list cannot be downloaded, cached/local rules continue to work

#### Custom local block list

The app also uses `adblocker_hosts.txt`:

- If the file does not exist, My News Feeder creates a default one
- You can add custom domains manually (one per line, hosts format supported)
- Useful for site-specific ad/tracker endpoints that are not covered yet

#### Important scope and limitations

- AdBlocker affects browser/web requests, not RSS metadata itself
- `Hide advertisement articles` is a separate feed-level keyword filter in **Filtering and Notifications**
- Some websites may still show placeholders or partial sponsor blocks when core page scripts must load

### Filtering and Notifications

This topic combines two independent systems:

- feed-level filtering (`Hide advertisement articles`)
- desktop-alert routing (`Desktop notifications for important items`)

#### A) Hide advertisement articles (keyword-based feed filtering)

When enabled, My News Feeder tries to classify feed entries as ad-like and remove them from `My Feeds`.

How matching works:

- Matching is case-insensitive
- Keywords are de-duplicated automatically
- Keywords can be entered line-by-line
- Comma-separated and semicolon-separated input is also supported

The app checks multiple fields:

- article title
- article description/summary
- HTML-decoded description/content
- article link and host
- feed name
- feed categories (if provided by feed metadata)

Default advertisement keywords include:

- `advertisement`
- `anzeige`
- `sponsored`
- `werbung`
- `promotion`
- `download`
- `advertorial`

Fill behavior:

- To keep the configured article count per feed as stable as possible, the app over-fetches candidates when ad filtering is active
- Matched ad-like entries are removed afterward
- Result: you usually still get up to your configured per-feed limit of non-ad items, if enough non-ad entries are available

#### B) Desktop notifications for important items

When enabled, an item is considered **important** if one of these matches:

- the source feed is marked as **Important** in Manage Feeds, or
- one of your **Important keywords** matches

Important keyword matching checks:

- title
- description
- feed name
- link

When notifications are triggered:

- only for genuinely new items
- only after the initial baseline refresh is complete
- based on the currently visible `My Feeds` list

Rate-limiting and limits:

- cooldown between notification bursts: about `10 seconds`
- max sent per refresh cycle: `3 items`

Storage and follow-up:

- triggered important items are added to **Latest Important Feeds**
- history persists across restarts
- cleanup/retention is configurable (`24 hours`, `3 days`, `7 days`, `Never`)
- list capacity is capped at `200` entries

### Tools

- Utility actions such as browser cache cleanup

## 11. Keyboard Shortcuts

- `Ctrl+R` / `F5`: Refresh feeds
- `Ctrl+F`: Focus keyword search
- `Ctrl+M`: Open Manage Feeds
- `Ctrl+H`: Open Help
- `Ctrl+,`: Open/close Settings popup
- `Ctrl+D`: Toggle dark mode
- `Ctrl+L`: Toggle Show Content
- `F11`: Toggle fullscreen for integrated article content in the main window, `Library`, `Show All`, and the separate article window
- `Ctrl+Alt+A`: Open Archive
- `Ctrl+Alt+P`: Open Pinned
- `Ctrl+Alt+L`: Open Read Later
- `Ctrl+Shift+R`: Toggle Reader Mode
- `Ctrl+Shift+P`: Pin selected article
- `Ctrl+Shift+L`: Add selected article to Read Later
- `Ctrl+Shift+X`: Archive selected article
- `Ctrl+Shift+U`: Mark selected article as unread
- `Ctrl+Shift+C`: Copy selected article link
- `Ctrl+O`: Open selected article in a new window
- `Ctrl+I`: Open Latest Important Feeds
- `Up` / `Down`: Move article selection
- `PageUp` / `PageDown`: Jump 5 articles up or down in the current article list
- `Ctrl+PageUp` / `Ctrl+PageDown`: Switch to the previous or next feed in the main window and in `Show All`
- `Esc`: Exit content fullscreen or close Settings popup

## 12. Data, Backup, and Migration

To migrate to a new release or another machine, keep your configuration files:

- `settings.json`
- `feeds.json`
- optionally `adblocker_hosts.txt` if you use custom local blocking rules

Copy them next to the new `MyNewsFeeder.exe`.

### Import and Export Feed Configurations (OPML / JSON)

Use **Manage Feeds** to import or export your feed list.

### Export

1. Open **Manage Feeds**.
2. Click **Export**.
3. Choose a format:
   - **JSON**: best for full My News Feeder feed configuration backup
   - **OPML**: best for interoperability and migration between readers
4. Choose file location and save.

### Import

1. Open **Manage Feeds**.
2. Click **Import**.
3. Select an `OPML` or `JSON` file.
4. Confirm import and refresh feeds.

### Format Guidance

- Use **JSON** when:
  - you restore a previous My News Feeder setup
  - you want the closest possible match of your existing configuration
- Use **OPML** when:
  - you migrate feeds from another RSS reader into My News Feeder
  - you export from My News Feeder to import into another RSS app
  - you need a universal feed format

### Example OPML File (Generic)

```xml
<?xml version="1.0" encoding="utf-8"?>
<opml version="2.0">
  <head>
    <title>Example Feeds</title>
    <dateCreated>Tue, 03 Mar 2026 10:00:00 GMT</dateCreated>
    <ownerName>Example User</ownerName>
  </head>
  <body>
    <outline text="Technology" title="Technology">
      <outline type="rss" text="Tech Feed A" title="Tech Feed A"
               xmlUrl="https://example.com/tech-a.xml"
               category="Technology" isEnabled="true" isImportant="false" />
      <outline type="rss" text="Tech Feed B" title="Tech Feed B"
               xmlUrl="https://example.com/tech-b.xml"
               category="Technology" isEnabled="true" isImportant="true" />
    </outline>
    <outline text="News" title="News">
      <outline type="rss" text="Daily News" title="Daily News"
               xmlUrl="https://example.com/news.xml"
               category="News" isEnabled="true" isImportant="false" />
    </outline>
  </body>
</opml>
```

OPML notes:

- Standard readers usually provide `xmlUrl`, `text`, and `title`
- My News Feeder also understands optional attributes like `category`, `isEnabled`, and `isImportant`
- If those optional attributes are missing, import still works with defaults

### Example JSON File (Generic)

```json
[
  {
    "name": "Tech Feed A",
    "url": "https://example.com/tech-a.xml",
    "isEnabled": true,
    "isImportant": false,
    "category": "Technology"
  },
  {
    "name": "Daily News",
    "url": "https://example.com/news.xml",
    "isEnabled": true,
    "isImportant": true,
    "category": "News"
  }
]
```

JSON notes:

- JSON is ideal for My News Feeder to My News Feeder migration
- Field names are case-insensitive on import
- Each item should include at least a valid `url`

### OPML and JSON Import Behavior

- Duplicate feeds (same URL) are skipped
- Invalid or blocked feed URLs are ignored
- Imported categories are created/used automatically as needed
- After import, run a refresh to fetch the latest articles

### Backup Strategy (Recommended)

For reliable recovery, keep both:

- exported feed file (`.json` or `.opml`)
- local runtime config files (`settings.json`, `feeds.json`)
- optionally `adblocker_hosts.txt`

This gives you both a portable feed list and a local app-state backup.

## 13. Performance Tips

- Keep the number of enabled feeds reasonable
- Use longer intervals if many feeds are slow or unstable
- Use `60s` live refresh before trying `30s` or `10s`
- Reduce max articles per feed if rendering is heavy
- Prefer Reader Mode for cleaner pages with less dynamic content

## 14. Uninstall and Full Cleanup

If you want to remove My News Feeder completely, use these steps.

1. Close My News Feeder (including tray icon).
2. Delete the app folder (where `MyNewsFeeder.exe` is located).
3. Optionally remove local app data and cache.

Typical locations to remove:

- App folder content (portable install location):
  - `MyNewsFeeder.exe`
  - `settings.json`
  - `feeds.json`
  - `adblocker_hosts.txt`
  - `FilterLists\`
- Local app data:
  - `%LocalAppData%\MyNewsFeeder\WebView2Cache`
  - `%LocalAppData%\MyNewsFeeder\logs`
  - `%LocalAppData%\MyNewsFeeder\toast-identity.ico`
- Temporary files:
  - `%TEMP%\MyNewsFeeder`
- Toast shortcut entries:
  - `%AppData%\Microsoft\Windows\Start Menu\Programs\My News Feeder.lnk`
  - `%AppData%\Microsoft\Windows\Start Menu\My News Feeder.lnk`
- Registry (optional, advanced):
  - `HKEY_CURRENT_USER\Software\Classes\AppUserModelId\MyNewsFeeder`

Notes:

- Keep `settings.json`, `feeds.json`, and optionally `adblocker_hosts.txt` before deletion if you want to restore your setup later
- If notifications were pinned in Windows Notification Center, clear them there manually

## 15. Troubleshooting

### Slow refresh spikes

- Usually caused by a few slow feeds
- Increase refresh interval or disable problematic feeds
- Keep Live Refresh at `60s` for stable operation

### Reader Mode shows limited content

- Some websites block extraction behind cookie/consent walls
- Use **Show Content** to read the original page inside the app
- If needed, use the available link actions to open the page externally in your default browser

### Notifications not opening article

- Ensure **Desktop notifications for important items** is enabled in app **Settings**
- Check Windows notifications are enabled for the app
- Verify app identity/shortcut was created by launching from your normal app folder
- Restart the app once after updates if toast behavior looks inconsistent
- On some Windows 10 systems, clicking a toast may not always open the article directly
- Fallback: open **Latest Important Feeds** with `Ctrl+I` and open the article from there
