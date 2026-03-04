> Version status: This page documents My News Feeder 3.0 (pre-release, not yet publicly released).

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
  - [5. Feed Management](#5-feed-management)
    - [You can:](#you-can)
    - [Recommended workflow](#recommended-workflow)
  - [6. Refresh Modes](#6-refresh-modes)
    - [Manual refresh](#manual-refresh)
    - [Auto refresh (interval-based)](#auto-refresh-interval-based)
    - [Live refresh (short interval)](#live-refresh-short-interval)
  - [7. Reading Articles](#7-reading-articles)
    - [Standard view](#standard-view)
    - [Reader Mode](#reader-mode)
    - [Open article in separate window](#open-article-in-separate-window)
    - [Article actions](#article-actions)
  - [8. Important Feeds and Notifications](#8-important-feeds-and-notifications)
    - [Latest Important Feeds window](#latest-important-feeds-window)
    - [Retention and cleanup](#retention-and-cleanup)
  - [9. Settings](#9-settings)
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
  - [10. Keyboard Shortcuts](#10-keyboard-shortcuts)
  - [11. Data, Backup, and Migration](#11-data-backup-and-migration)
    - [Import and Export Feed Configurations (OPML / JSON)](#import-and-export-feed-configurations-opml--json)
    - [Export](#export)
    - [Import](#import)
    - [Format Guidance](#format-guidance)
    - [Example OPML File (Generic)](#example-opml-file-generic)
    - [Example JSON File (Generic)](#example-json-file-generic)
    - [OPML and JSON Import Behavior](#opml-and-json-import-behavior)
    - [Backup Strategy (Recommended)](#backup-strategy-recommended)
  - [12. Performance Tips](#12-performance-tips)
  - [13. Uninstall and Full Cleanup](#13-uninstall-and-full-cleanup)
  - [14. Troubleshooting](#14-troubleshooting)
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
3. Mark selected feeds as **Important** if you want desktop notifications for them. (Don't forget to activate notifications in the app settings (see [Desktop notifications for important items](#b-desktop-notifications-for-important-items)).
4. Click **Refresh** to load articles.

## 4. Main UI Overview

The main window is built for quick scanning:

- **Top bar**
  - `Manage Feeds`
  - `Help` menu (content (Help), Keyboard shortcuts, update check, about)
  - `Settings`
  - keyword filter
  - `Refresh`
  - important-notifications bell icon
- **Left side**
  - section/filter navigation (`My Feeds`, `Pinned`, `Read Later`, etc.)
- **Center**
  - grouped feed/article list
- **Right side**
  - article content panel (browser preview / web content)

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
- Import and export feed configurations (OPML / JSON)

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

Live mode supports short intervals (for example 60s, 30s, 10s):

- 60s: recommended baseline
- 30s: aggressive
- 10s: higher load and higher timeout/rate-limit risk

**Notifications only work with Live Refresh**

Live refresh runs updates in the background to reduce UI disruption.

## 7. Reading Articles

### Standard view

- Select an article to load its content/preview.
- Use keyword search to narrow results.

### Reader Mode

Reader Mode extracts cleaner article text and reduces page clutter.

- Toggle Reader Mode from article actions.
- Works in main window and in separate article windows.
- Some sites with strong cookie walls may provide partial extraction only.

### Open article in separate window

- Double click on an article to open it in a separate window.

### Article actions

Context actions include:

- Pin
- Read Later
- Mark Unread
- Copy Link

## 8. Important Feeds and Notifications

Important notifications are generated for new items that match your important criteria:

- Feed is marked as **Important**, or
- item matches configured important keywords.

**Notifications only work with Live Refresh**

### Latest Important Feeds window

You can open this window:

- from the header bell icon, or
- via shortcut `Ctrl+I`

Capabilities:

- List latest important entries
- Open article
- Copy link
- Clear one entry
- Clear all entries
- Context menu actions (for example Pin / Read Later / Clear)

### Retention and cleanup

- Retention options: `24 hours`, `3 days`, `7 days`, `Never`
- Maximum stored entries: `200`
- Entries are persisted across app restarts

## 9. Settings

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

The AdBlocker is applied to in-app web content (WebView2). It blocks ad/tracker requests before content is rendered.

#### What it does

- Intercepts web requests from the embedded browser.
- Blocks known ad/tracker domains and URL patterns.
- Suppresses many popup-style requests/new windows.
- Uses local cache for filter lists and updates them automatically.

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

- Filter list files are stored in the local `FilterLists` folder.
- Lists are refreshed automatically about every 24 hours.
- You can trigger a manual update from **AdBlocker Settings**.
- If an online list cannot be downloaded, cached/local rules continue to work.

#### Custom local block list

The app also uses `adblocker_hosts.txt`:

- If the file does not exist, My News Feeder creates a default one.
- You can add custom domains manually (one per line, hosts format supported).
- Useful for site-specific ad/tracker endpoints that are not covered yet.

#### Important scope and limitations

- AdBlocker affects browser/web requests, not RSS metadata itself.
- It does not replace Reader Mode extraction.
- “Hide advertisement articles” is a separate feed-level keyword filter in **Filtering and Notifications**.
- Some websites may still show placeholders or partial sponsor blocks when core page scripts must load.

### Filtering and Notifications

This topic combines two independent systems:

- feed-level filtering (`Hide advertisement articles`)
- desktop-alert routing (`Desktop notifications for important items`)

#### A) Hide advertisement articles (keyword-based feed filtering)

When enabled, My News Feeder tries to classify feed entries as ad-like and remove them from `My Feeds`.

How matching works:

- Matching is case-insensitive.
- Keywords are de-duplicated automatically.
- Keywords can be entered line-by-line (also supports comma/semicolon-separated input).
- The app checks multiple fields, not only title:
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

- To keep the configured article count per feed as stable as possible, the app over-fetches candidates when ad filtering is active, then removes matched ad-like items.
- Result: you usually still get up to your per-feed limit of non-ad items, if enough non-ad entries are available.

#### B) Desktop notifications for important items

When enabled, an item is considered **important** if one of these matches:

- the source feed is marked as **Important** in Manage Feeds, or
- one of your **Important keywords** matches (case-insensitive substring check).

Important keyword matching checks:

- title
- description
- feed name
- link

When notifications are triggered:

- only for genuinely new items (already-known links are ignored)
- only after the initial baseline refresh is complete
- based on the currently visible `My Feeds` list

Rate-limiting and limits:

- cooldown between notification bursts: ~10 seconds
- max sent per refresh cycle: 3 items

Storage and follow-up:

- triggered important items are added to **Latest Important Feeds**
- history persists across restarts
- cleanup/retention is configurable (`24 hours`, `3 days`, `7 days`, `Never`)
- list capacity is capped at `200` entries

### Tools

- Utility actions such as browser cache cleanup

## 10. Keyboard Shortcuts

- `Ctrl+R` / `F5`: Refresh feeds
- `Ctrl+F`: Focus keyword search
- `Ctrl+M`: Open Manage Feeds
- `Ctrl+H`: Open Help
- `Ctrl+,`: Open/close Settings popup
- `Ctrl+D`: Toggle dark mode
- `Ctrl+L`: Toggle Show Content
- `Ctrl+Shift+R`: Toggle Reader Mode
- `Ctrl+Shift+P`: Pin selected article
- `Ctrl+Shift+L`: Add selected article to Read Later
- `Ctrl+Shift+U`: Mark selected article as unread
- `Ctrl+Shift+C`: Copy selected article link
- `Ctrl+O`: Open selected article in a new window
- `Ctrl+I`: Open Latest Important Feeds
- `Up` / `Down`: Move article selection
- `PageUp` / `PageDown`: Jump to previous/next feed
- `Esc`: Close settings popup

## 11. Data, Backup, and Migration

To migrate to a new release or another machine, keep your configuration files:

- `settings.json`
- `feeds.json`

Copy them next to the new `MyNewsFeeder.exe`.

### Import and Export Feed Configurations (OPML / JSON)

Use **Manage Feeds** to import or export your feed list.

### Export

1. Open **Manage Feeds**.
2. Click **Export**.
3. Choose a format:
   - **JSON**: best for full My News Feeder backup (preserves app-specific feed fields).
   - **OPML**: best for interoperability and migration between readers.
4. Choose file location and save.

### Import

1. Open **Manage Feeds**.
2. Click **Import**.
3. Select an **OPML** or **JSON** file.
4. Confirm import and refresh feeds.

### Format Guidance

- Use **JSON** when:
  - you restore a previous My News Feeder setup,
  - you want the closest possible match of your existing configuration.
- Use **OPML** when:
  - you migrate feeds from another RSS reader into My News Feeder,
  - you export from My News Feeder to import into another RSS app,
  - you need a universal feed format.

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

- Standard readers usually provide `xmlUrl`, `text`, and `title`.
- My News Feeder also understands optional attributes like `category`, `isEnabled`, and `isImportant`.
- If those optional attributes are missing (common in third-party exports), import still works with defaults.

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

- JSON is ideal for My News Feeder to My News Feeder migration.
- Field names are case-insensitive on import.
- Each item should include at least a valid `url`; the app validates and normalizes URLs during import.

### OPML and JSON Import Behavior

- Duplicate feeds (same URL) are skipped.
- Invalid or blocked feed URLs are ignored.
- Imported categories are created/used automatically as needed.
- After import, run a refresh to fetch the latest articles.

### Backup Strategy (Recommended)

For reliable recovery, keep both:

- exported feed file (`.json` or `.opml`)
- local runtime config files (`settings.json`, `feeds.json`)

This gives you both a portable feed list and a full local app-state backup.

## 12. Performance Tips

- Keep the number of enabled feeds reasonable.
- Use longer intervals if many feeds are slow or unstable.
- Use 60s live refresh before trying 30s/10s.
- Reduce max articles per feed if rendering is heavy.
- Prefer Reader Mode for cleaner pages with less dynamic content.

## 13. Uninstall and Full Cleanup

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
  - `FilterLists\` (downloaded adblock lists)
- Local app data:
  - `%LocalAppData%\MyNewsFeeder\WebView2Cache`
  - `%LocalAppData%\MyNewsFeeder\logs`
  - `%LocalAppData%\MyNewsFeeder\toast-identity.ico`
- Temporary files:
  - `%TEMP%\MyNewsFeeder`
- Toast shortcut entries (optional cleanup):
  - `%AppData%\Microsoft\Windows\Start Menu\Programs\My News Feeder.lnk`
  - `%AppData%\Microsoft\Windows\Start Menu\My News Feeder.lnk`
- Registry (optional, advanced):
  - `HKEY_CURRENT_USER\Software\Classes\AppUserModelId\MyNewsFeeder`

Notes:

- Keep `settings.json` / `feeds.json` before deletion if you want to restore your setup later.
- If notifications were pinned in Windows Notification Center, clear them there manually.

## 14. Troubleshooting

### Slow refresh spikes

- Usually caused by a few slow feeds.
- Increase refresh interval or disable problematic feeds.
- Keep Live Refresh at 60s for stable operation.

### Reader Mode incomplete content

- Some websites block extraction behind cookie/consent walls.
- You can use **Show Content** to read the page inside the app instead of opening your default external browser.
- Or use **Open Original** if reader extraction is limited.(will open your default external browser)

### Notifications missing or not opening article

- Ensure **Desktop notifications for important items** is enabled in app **Settings**.
- Check Windows notifications are enabled for the app.
- Verify app identity/shortcut was created by launching from your normal app folder.
- Restart app once after updates if toast behavior looks inconsistent.
- On some Windows 10 systems, clicking a toast may not always open the article directly.
- Fallback: open **Latest Important Feeds** with **Ctrl+I** and open the article from there.

