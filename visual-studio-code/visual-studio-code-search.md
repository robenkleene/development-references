# Visual Studio Code Search

Bindings that work everywhere.

- `⇧⌘F`: Project-wide search
- `⇧⌘E`: Clear search results (by switching to the explorer)
- `⇧F4` / `F4`: Previous / next search result

## Search

Bindings that work with the search field active.

- `⇧⌘J`: Toggle search details (e.g., `Files to include`)
- `⌘↑` / `⌘↓`: Next / previous search field (also moves to, and through, search results)
- `⌥⌘R`: Toggle regular expressions
- `⌘↩`: Open Search Editor

## Search Editor

Bindings that work in the Search Editor.

- `⎋`: Focus search box
- `⌥-` / `⌥=`: Decrease / increase the amount of context.
- `⌥⌘L`: Toggle context lines
- `⌥F12`: Peek result
- `⌥12`: Jump to result
- `⇧⌘⌫`: Delete search result
- `⇧⌘R`: Re-run search (e.g., if too many search results were deleted)

## Notes

- The icon next to `files to include` (use `⇧⌘F` to search all, then open the disclosure triangle for more options), is `Search only in Open Editors`

## Multiple Cursors

- `⌥↩`: Enter multiple cursors for each search match (if this isn't working, it's usually because the search isn't setup correctly, it's a good practice to use `⌥E` then `⌥G` to check that it iterates through the expected matches).
- To limit the matches just to the current selection, toggle on `Find in selection` (`⌥⌘L`).

## Workspace

If multiple workspaces are included, to only search one use `files to include`) (show search details with `⇧⌘J`), and specifying `./<root-directory-of-project-to-search>/**`