# Playlists

TempoBox has two playlist kinds. Both show up in the Playlists tab and both exist on disk as playlist files.

## Static playlists

An ordered track list you manage by hand.

- **Create / add**: use "Add to playlist" on any track, album, artist, genre or selection (3-dot menu, the default right-swipe, or a Now Playing corner button). Pick an existing playlist or type a new name.
- **Order**: tracks keep the order they were added in (imported playlists keep their file order). Using the sort menu in the detail view only changes how the list is displayed, never what is saved.
- **Reorder**: drag a row by the grip at its start. The new order is saved to the playlist and its `.m3u8` file when you let go. The grip shows while the detail view is sorted by "Playlist order" (ascending) with no search active.
- **Import**: any `.m3u` / `.m3u8` file found in your library folders is imported automatically after a scan. Entries that don't match a library track are skipped. Old playlists with legacy encodings (Latin-1 `.m3u` from desktop players) are read correctly, and Windows-style backslash paths and relative paths are handled.

## Auto (smart) playlists

A smart playlist stores a rule, not a track list, and always reflects the current library: rescans, tag edits and rating changes update it instantly. You can't hand-add tracks to one.

- **Create**: "Create auto playlist" on any artist, album, genre or track seeds a rule from that item (swiping a genre seeds "Genre is X"); you can also bind it to a swipe direction. The rule builder then lets you grow the rule.
- **Rule fields**: Title, Artist, Album Artist, Album, Genre (text; operators *is*, *is not*, *contains*, case-insensitive) and Year, Rating, Track number, Disc number (numbers; *is*, *is not*, *<*, *>*).
- **Combinations**: conditions combine with AND or OR inside a group, and the builder's **Add group** button adds more groups, themselves combined with AND or OR. "(Genre is Rock OR Genre is Metal) AND Year > 1990 AND Rating > 3" is three groups combined with AND.
- Tracks in a smart playlist are listed in album order (album artist, album, disc, track).

## Files on disk

- Everything TempoBox creates or modifies is written as UTF-8 **`.m3u8`**, whatever it was imported as. An imported `.m3u` is upgraded to `.m3u8` the first time you change it; `.m3u` playlists you never touch are left as they are.
- Playlists created in the app are written to a `Playlists/` folder inside your first library location, so other apps can see them and they survive uninstalling TempoBox.
- Smart playlists are exported as a snapshot `.m3u8` (for car stereos and other players that can't evaluate rules) and the file is refreshed automatically as the library changes.
- If a stored rule ever fails to load (for example after downgrading past a rule-format change), the playlist says so in its row and on its detail screen instead of showing up empty. The stored rule is kept as-is; recreating the playlist replaces it.
- Paths inside a playlist file are written relative when the tracks live under the playlist's folder, so a copied `Music/` tree keeps its playlists working on a new phone.
- When a track is permanently deleted, in the app or outside it (noticed by the folder watcher or the next scan), every playlist `.m3u8` that listed it is rewritten without it. "Remove from library" leaves playlist files untouched.

## Deleting a playlist

- **Remove a single entry**: inside a static playlist, open a track row's 3-dot menu and pick **Remove from playlist**. If the same track appears more than once, entries are removed one copy at a time. Auto (smart) playlists have no such entry, since their content comes from the rule.
- **Remove from library**: drops it from TempoBox but keeps the playlist file on disk, whichever extension it has (a future scan would re-import it).
- **Delete permanently**: removes the file too.
