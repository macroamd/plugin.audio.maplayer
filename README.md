# MaPlayer for Kodi

**plugin.audio.maplayer**

A native Kodi reimplementation of [MaPlayerWeb](#), bringing local music playback, online radio, and online TV together in one addon — using Kodi's own player, equalizer, and visualisations.

---

## Features

### 🎵 Local library
- Browse your local music folder and play any track, or queue and play an entire folder at once.
- Automatic cover art: extracts embedded ID3 artwork from MP3 files (via a bundled, trimmed copy of [Mutagen](https://github.com/quodlibet/mutagen)), preferring the standard "Cover (front)" picture when a track has several embedded images.
- Falls back to a `cover.jpg` / `folder.jpg` / `front.jpg` / `albumart.jpg` in the same folder when a track has no usable embedded art.
- Covers are cached on disk after the first read, so browsing stays fast.

### 📻 Radio & 📺 TV — kept as two separate sections
- Add stations/channels manually (name + stream URL), or search Radio-Browser directly from the Radio section.
- **Import / export** your list as **M3U** (the universal format — works with VLC, Kodi's own playlists, and most other apps) or as JSON (a MaPlayer-specific backup format).
- Delete one entry or clear the whole list, independently for Radio and for TV.
- Cover art / channel logos are fetched and cached **one at a time, only when you actually play something** — never in bulk on import or on opening the list — to keep things light and avoid flooding your connection or Kodi's thumbnail cache.
- Automatic HLS (`.m3u8`) / DASH (`.mpd`) handling via `inputstream.adaptive` when it's installed, plus automatic `Referer`/`Origin`/`User-Agent` headers derived from the stream's own domain — the same thing a browser does silently, needed by several broadcasters (e.g. RTVE) to allow playback at all.

### 📃 Playlists
- Build playlists mixing local tracks, radio stations, and TV channels.
- Play the whole playlist back-to-back, or tap a single entry to play just that one.

### 🎨 Look & feel
- Custom icon and poster artwork per section (Local, Radio, TV, Playlists, About), designed to match MaPlayerWeb's dark/cyan visual identity.
- A translucent-logo fanart background applied throughout the addon.
- Content types are set so skins that support Icon Wall / Poster views (e.g. Estuary) offer them instead of defaulting to plain List.

### ℹ️ About
- An "About" entry in the main menu showing the addon name, current version (read live from `addon.xml`), description, and contact info.

---

## Requirements

- Kodi **19 (Matrix)** or newer (Python 3 addon API).
- Optional but recommended: the **InputStream Adaptive** addon (`inputstream.adaptive`), for reliable HLS/DASH live TV and radio playback. Install it from Kodi's official repository: *Add-ons → Install from repository → VideoPlayer InputStream add-ons → InputStream Adaptive*.

No other dependencies are required — everything else (including the trimmed Mutagen copy used for cover-art extraction) ships bundled inside the addon.

---

## Installation

1. Download the latest `plugin.audio.maplayer-x.y.z.zip` from the [Releases](../../releases) page (or build one yourself — see below).
2. In Kodi: **Add-ons → Install from zip file** → select the downloaded zip.
3. Find it under **Add-ons → Music add-ons → MaPlayer** (it also appears under Video add-ons, since TV channels are video streams).

On first use, you'll be prompted to pick your local music folder — this is remembered afterwards and can be changed anytime from the addon's own **Settings**.

---

## Building the zip yourself

The repository *is* the addon folder (`plugin.audio.maplayer/`), so packaging it is just zipping the folder as-is, keeping that folder name at the root of the zip:

```bash
zip -r plugin.audio.maplayer-x.y.z.zip plugin.audio.maplayer \
  -x "plugin.audio.maplayer/**/__pycache__/*"
```

Kodi expects `addon.xml` to be directly inside the top-level `plugin.audio.maplayer/` folder within the zip.

---

## Project structure

```
plugin.audio.maplayer/
├── addon.xml                  # Addon manifest (id, version, metadata)
├── default.py                 # Entry point: routing + all screen/action handlers
├── fanart.jpg                 # Addon background art
├── resources/
│   ├── icon.png               # Addon icon
│   ├── settings.xml           # Add-on settings (music folder, Radio-Browser toggle)
│   ├── language/
│   │   ├── resource.language.en_gb/strings.po
│   │   └── resource.language.es_es/strings.po
│   ├── media/                 # Custom section icons/illustrations
│   └── lib/
│       ├── storage.py         # JSON persistence (stations, playlists) + cover-art cache
│       ├── radiobrowser.py    # Radio-Browser (api.radio-browser.info) client
│       ├── id3cover.py        # Dependency-free ID3v2 cover-art parser (fallback path)
│       └── mutagen/           # Trimmed, vendored Mutagen subset (ID3 reading only)
```

---

## Notes on design decisions

- **Radio and TV are separate content types internally** (`li.setInfo('music', ...)` vs `li.setInfo('video', ...)`, `xbmcplugin.setContent('albums')` vs `('videos')`), so Kodi picks the right player path per stream instead of guessing.
- **Multi-item playback** (playing a whole folder or a whole playlist) is built with a real `xbmc.PlayList` + `xbmc.Player().play()`, called as a plain (non-resolved) addon action — never mixed with `xbmcplugin.setResolvedUrl()` in the same invocation, and never routed through an intermediate `.m3u` file. Both of those turned out to be unreliable/unsafe in practice.
- Every action that opens a dialog is guarded against being triggered twice in quick succession (e.g. double-tapping a menu entry), which previously could open two overlapping modal dialogs and destabilise Kodi.

---

## License

This addon is licensed under the **GNU General Public License v2.0 or later (GPL-2.0-or-later)**, since it bundles a subset of [Mutagen](https://github.com/quodlibet/mutagen) (GPLv2). See `resources/lib/mutagen/COPYING` for the full license text of the vendored code.

## Credits

- [Mutagen](https://github.com/quodlibet/mutagen) — ID3 tag reading.
- [Radio-Browser](https://www.radio-browser.info/) — the free, community-maintained radio station directory used for search and metadata.
- Ported and maintained by **[macroamd](https://github.com/macroamd/plugin.audio.maplayer)**.
