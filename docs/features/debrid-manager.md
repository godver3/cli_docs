---
title: Debrid Manager
icon: material/cloud-download
---

# Debrid Manager

The Debrid Manager gives you full visibility and control over your debrid account — active downloads, your torrent library, backup management, and integrity audits.

!!! tip "Regex supported"
    All text filter inputs across every tab support regex patterns.

---

## Active

Shows all currently active downloads with live status. Auto-refreshes continuously — a poll indicator shows when updates are running.

**Filters:**

| Filter | Options |
|---|---|
| **Name / Hash** | Text or regex search |
| **Status** | All, Downloading, Error, No Files Selected |

**Columns:** Filename, Progress, Status, Size, Actions

Select items and use **Delete Selected** for bulk removal, or delete individual items per row.

![Active tab](../assets/screenshots/features/debrid-manager-active.png)

---

## Torrents

Your full debrid torrent library with pagination.

**Filters:**

| Filter | Options |
|---|---|
| **Search** | Text or regex on filename or hash |
| **Type** | All, Movies, TV Shows, Others |
| **Dupes** | By Hash, By Title Match |
| **Plex Trash** | Show only items in Plex's trash |

**Per-item actions:** Delete, Reinsert (re-add to debrid with file selection)

**Bulk actions:** Delete Selected, Delete All Dupes, Reinsert All, Reload Library

Multi-page selection is supported — use **Select all N matching** to select across pages.

![Torrents tab](../assets/screenshots/features/debrid-manager-torrents.png)

---

## Tracker

A chronological log of every torrent submitted through Clyde.

**Columns:** Added (timestamp), Title, Trigger, Rationale, Status

Filter by title, hash, or trigger using text/regex search.

Click any row to open the full detail modal — includes item snapshot, selected files, debrid info, and trigger details.

![Tracker tab](../assets/screenshots/features/debrid-manager-tracker.png)

---

## Maintenance

### Debrid Backup

!!! info "Scheduled task"
    Runs automatically every **24 hours** by default. Turn it on, adjust the interval or run it now on the [Automation](automation.md) page (Library & Upgrades group).

Automatically backs up your debrid torrent library on a rotating schedule.

| Slot | Default retention |
|---|---|
| **Daily** | 24 hours |
| **3-day** | 72 hours |
| **7-day** | 168 hours |

Retention hours are configurable per slot. Click **Run Now** to trigger an immediate backup. Click **Restore** on any slot to re-add missing torrents — additive only, won't remove existing ones.

You can also restore a backup file to a different provider: pick the target provider and the backup file, and use **Dry Run** first to see what would be added. **Cached torrents only** skips torrents the provider doesn't have cached, so nothing starts downloading. Debrid-Link can't check its cache without adding a torrent, so each one is added, and removed again straight away if it isn't ready; the result shows how many weren't cached (0.9.8).

An activity log on the right shows recent backup events.

### Debrid Cleanup

!!! info "Scheduled task"
    Runs automatically every **24 hours** by default. Turn it on, adjust the interval or run it now on the [Automation](automation.md) page (Library & Upgrades group).

Automatically removes problematic torrents based on configurable rules:

| Rule | Description |
|---|---|
| **Delete Errored** | Remove torrents with error, dead, or virus status |
| **Delete Duplicates** | Remove duplicate hashes, keeping the most recent |
| **Delete Stalled** | Remove torrents stuck at 0% for longer than N days (1–30, default 3) |

Click **Run Now** to trigger cleanup immediately. Configure the cleanup schedule on the [Automation](automation.md) page (linked in the scheduler notice).

![Maintenance tab](../assets/screenshots/features/debrid-manager-maintenance.png)

---

## Plex Trash

!!! note
    Only visible when Plex is configured.

Shows items that have been removed from Plex but may still exist in debrid, split into two groups:

**Still in debrid** — items Plex trashed that are still in your debrid account:

| Action | Description |
|---|---|
| **Scan All** | Trigger a Plex directory scan for these items |
| **Reinsert All Good** | Re-add torrents that have a known match |
| **Delete All Bad** | Remove orphaned or unmatched files |
| **Delete All Good** | Remove matched files from debrid |

**Not in debrid** — orphaned Plex items with no matching debrid torrent:

| Action | Description |
|---|---|
| **Reinsert All** | Re-add torrents using known magnet hash |
| **Delete All** | Permanently remove from Plex |

Use the **↺ Refresh** button to force a fresh Plex trash scan.

---

## Usage

Live account statistics from your debrid provider.

| Section | Shows |
|---|---|
| **Account** | Username, premium status, points/space/limits (provider-dependent) |
| **Downloads** | Active slots, all-time downloaded, daily reset timer |
| **Today's Usage** | Usage bar and daily usage amount |
| **Traffic Details** | Traffic history (Real-Debrid) |
| **Live** | Download/upload rate, peers connected (Debrid-Link only) |
| **Limits** | Per-day and per-30-day data and torrent limits (Debrid-Link only) |

---

## Health & Repair

!!! info "Requires cli_mount or the built-in mount"
    Shown when cli_mount is set up under **Settings → Required Settings → Usenet Mount**, or when you use the [built-in mount](../integrations/builtin-mount.md) for debrid only (usenet off).

Health checks and repair for **debrid** torrents served through the mount.

| Part | What it does |
|---|---|
| **Scan** | Run a health scan: **Partial** checks only files not checked yet, **Full** checks every file |
| **Stats** | Healthy, Broken and Unknown torrents, and how many were re-inserted or replaced in the last 30 days |
| **View Broken** | Lists the broken torrents with the reason and broken file count, with a repair action per torrent |
| **Version** | Which version to use when searching for a replacement (default: the item's own version) |
| **Repair Activity Log** | Every repair attempt, filterable by outcome |

A torrent missing its provider link is re-inserted. Otherwise only the item whose file is broken goes back to Wanted, and the torrent is deleted only when nothing else (such as the rest of a season pack) still uses it.

!!! info "Scheduled task"
    **Repair broken debrid files** runs every 6 hours. Change it on the [Automation](automation.md) page (Usenet & Mount group). With a [repair window](../configuration/library-files.md#repairs) set, the nightly scan replaces it and broken debrid files wait for the window; see [Nightly Repair Scan](#nightly-repair-scan).

---

## cli_mount

!!! info "Requires a Usenet mount"
    Shown when a Usenet mount (cli_mount, NzbDAV or Zurg) is configured in **Settings → Required Settings → Usenet Mount**.

Shows the health of your Usenet NZB library and controls the repair engine. Debrid torrents are on the [Health & Repair](#health-repair) tab instead.

### Stats

| Stat | Description |
|---|---|
| **Healthy** | NZBs confirmed intact by the Usenet provider's repair API |
| **Broken** | NZBs with missing or corrupt segments |
| **Unknown** | NZBs not yet health-checked |
| **Repaired** | Items the repair engine has successfully replaced |
| **Not Found** | Items the repair engine couldn't find a replacement for |

### Currently Broken

Click **View Broken** to expand a list of all broken entries, showing title and broken file count.

### Controls

| Button | Description |
|---|---|
| **Run Health Scan** | Trigger the Usenet provider's health scan immediately |
| **View Broken** | Show/hide the currently broken list |
| **Version dropdown** | Select a version filter for replacement NZB searches |
| **Fix Broken** | Run the repair engine immediately |

!!! info "Scheduled tasks"
    Everyday repairs happen within about 5 minutes through **Watch usenet downloads**. **Scheduled repair scan** re-checks every file once a month to catch articles that have expired since. Both are on the [Automation](automation.md) page (Usenet & Mount group) and on by default. With a [repair window](../configuration/library-files.md#repairs) set, the [nightly scan](#nightly-repair-scan) replaces the monthly scan.

### Repair Activity Log

A chronological log of all repair attempts. Filter by outcome using the dropdown. Loads more entries with the **Load More** button.

---

## Nightly Repair Scan

When a [repair window](../configuration/library-files.md#repairs) is set, the **cli_mount** (usenet) and **Health & Repair** (debrid) tabs show a **Nightly Repair Scan** section. On the usenet tab it sits above In-Flight Repairs; on the debrid tab, above the Repair Activity Log. Added in 0.9.6.

| Part | What it shows |
|---|---|
| **Window** | Your repair window, and whether a scan is running now |
| **Library coverage** | How much of the library the scan has checked so far, and the date of the oldest check |
| **History** | One row per night: start and end, files checked, how many were broken, how many are left, and how it ended (window closed, whole library checked, paused, skipped, stopped, or error) |

### Pause or skip a night

| Button | What it does |
|---|---|
| **Pause tonight** | Stops the scan after the file it's on. Nothing else in Clyde is paused |
| **Resume** | Carries on from the same spot while the window is still open. If the window ends while paused, the scan simply continues the next night |
| **Skip tonight** / **Skip next window** | Skips that one night. Before the window opens you can undo it. The next night runs as usual |

A pause or skip survives a Clyde restart. The buttons act on the window shown on the page: if the window changed since you opened it, Clyde asks you to refresh instead of skipping the wrong night.

!!! note "cli_mount's own repair page"
    cli_mount's repair page only lists full scans, so the nightly checks never appear there. This section is where to look. It works the same for the built-in mount and cli_mount.

---

## Audit

Library integrity auditing across your debrid account, database, and media server.

!!! warning "Beta feature"
    The Audit tab is in beta. Report issues in the Discord.

The stats header shows counts across: debrid torrents, database items, Plex/Jellyfin files, rclone files.

### Reconcile sub-tabs

| Tab | Badges | Description |
|---|---|---|
| **Not in Media Server** | RD✓ DB✓ Plex✗ | Items in debrid and database but not found in Plex/Jellyfin |
| **Torrent Gone** | RD✗ DB✓ Plex✓ | Items in database and Plex but whose torrent no longer exists in debrid |
| **Lost** | RD✗ DB✓ Plex✗ | Items in database only — torrent gone and not in Plex |
| **Untracked** | RD✓ DB✗ | Torrents in debrid with no matching database entry |
| **NAS** | FS± | Collected items stored on NAS / network drives rather than your debrid mount. Detection uses configured NAS path prefixes (see **Settings → Library & Files → Library Management → NAS / Network Drive Paths**) if set, otherwise falls back to smart detection by comparing path roots against known debrid mount prefixes. |

Each sub-tab supports bulk actions (Reinsert All, Re-queue All, Delete All, Scan All) and text/type filters.

### Symlinks

For Symlinked/Local mode. Run a scan to check:

| Check | Description |
|---|---|
| **Broken Symlinks** | Symlinks pointing to non-existent files |
| **Unlinked rclone files** | rclone files with no symlink pointing to them |
| **Multi-episode mismatch** | Multi-episode files where the symlink structure doesn't match |

A health pill shows overall symlink health. A stale badge appears when the last scan is outdated.

### Battery

Checks the metadata battery database for consistency:

| Check | Description |
|---|---|
| **Orphaned** | Battery metadata entries with no matching library item — safe to delete |
| **Missing** | Library items with no battery metadata — fetch to populate |
| **Stale** | Battery entries not refreshed within the expected window — refresh to update |
| **TVDB** | TVDB→IMDB mappings pointing to unknown IMDB IDs |
| **TMDB** | TMDB→IMDB mappings pointing to unknown IMDB IDs |
| **No IMDB ID** | Collected items missing an IMDB ID — use Auto Fill to resolve |

Use **Sync to Main DB** to push battery metadata back to the main database.

![Audit tab](../assets/screenshots/features/debrid-manager-audit.png)
