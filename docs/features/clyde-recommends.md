---
title: Clyde Recommends
icon: material/star-shooting
---

# Clyde Recommends

Clyde Recommends gives each person you pick their own row of up to 20 titles that are already in your library and that they haven't watched yet. The picks come from that person's own watch history. People with no history yet get what's popular on your server. Added in 0.9.8.

Nothing is downloaded: every pick is something you already have.

| Media server | What each person gets |
|---|---|
| **Plex** | A collection on each library's **Recommended** tab, right below **Recently Added**, that only they can see |
| **Jellyfin / Emby** | A playlist called **Clyde Recommends** in their own account |
| **Silo** | Not supported (the settings card is hidden) |

---

## Setup

Open **Settings → Media Server → Clyde Recommends**.

| Setting | Default | Description |
|---|---|---|
| **Make Clyde Recommends rows for the people ticked below** | Off | Turns the feature on |
| **People** | None ticked | One checkbox per viewer. "(no history yet)" marks people who will get popular titles instead |
| **Run Now** | | Refreshes every row now. Save first if you changed who is ticked |

Click **Save Settings**. Saving starts a refresh, and the status line under the list shows the last run and how many titles each person got.

**Who's in the list:** on Plex, every user on your plex.tv account (friends and Home users) once Plex is connected. On Jellyfin and Emby, users appear after the watch history has synced.

---

## How picks are made

- Clyde takes TMDB's recommendations for the titles the person has watched and keeps only the ones already in your library that they haven't watched yet.
- A show counts as watched once they've seen about 90% of its episodes in your library. Partly watched shows can stay in the row.
- Watched titles drop off at the next refresh. Unticking someone removes their row at the next refresh.
- Someone with no watch history yet gets the titles that are most popular on your server.

Watch history comes from the **Viewer history for recommendations** task on the [Automation](automation.md) page (every 6 hours; it needs a media server and a TMDB API key). It's the same history [Curtain Call](curtain-call.md) uses, including plays recorded before Plex recreated a title.

---

## Privacy on Plex

Each person's row is a collection with its own label. Clyde hides it from everyone else by adding an exclude-label restriction to their Plex sharing settings: friends and Home users alike. It adds and removes these restrictions itself and keeps any restrictions you already set.

- **As the server owner you see every row** under each library's Collections tab. Your shared users only see their own.
- **If anyone can't be given that restriction, no Plex rows are made at all**, so nobody sees another person's row. That happens with:
    - a managed Home user on a kids' restriction preset
    - existing restrictions that use OR instead of AND

The status line says when this blocks the run.

---

## Schedule

The **Clyde Recommends** task on the [Automation](automation.md) page refreshes the rows daily. It follows the setting above: it's on only while Clyde Recommends is switched on. Rows also refresh when you save and when you click **Run Now**.
