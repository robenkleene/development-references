# Visual Studio Code Window Management

## Focus

- `⌘1` Focus editor
- `⌘0`: Focus currently active sidebar

## Editor

- `⇧⌘[` / `⇧⌘]`: Switch tabs and splits

### Preview

- `⌘K ↩` / `View: Keep Editor`: Exit preview mode
- Filenames in italics in tabs are in preview mode (which means clicking another file in the `Explorer` while this tab is selected will open that file *in the same tab*, whereas normally it opens the file in a new tab [note that preview tabs will be also be used *by other tabs*, e.g., if you click a new file in a non-preview mode tab, with a preview mode tab open, the new file will open in the preview mode in the preview mode tab])
- To quickly preview lots of files from the sidebar, use `␣` to preserve the focus while previewing a file.
- `⌃-` / `⇧⌃-`: Go to previous / next location (e.g., `⌃-` to return to reference after jump to definition, this will also go to the previous file in preview mode)

### Tabs

- `⌘K ⌘W`: Close all tabs
- `⌥⌘T`: Close all tabs except this one
- `⌃⇥`/ `⇧⌃⇥`: Cycle forward / backward through open tabs
- `⇧⌘T`: Re-open last closed tab
- `⌃⌘↑` / `⌃⌘↓`: Switch between header and source files

### Splits

#### Opening & Closing

- `⌘\`: Split the editor vertically (the new split will have focus)
- `⌘K ⌘\`: Split editor horizontally (the new split *will not* have focus)
- `⌘W`: Close current split
- `⌘\` `⌘N`: Make a new split, then open a new empty text file (in the `Editor Group` for the split)
- `⌃⌘←` / `⌃⌘→`: Move split to next / previous window group (e.g., move the current tab into / out of a split)

#### Navigating

- `⌘K ⌘←` / `⌘K ⌘↑` / `⌘K ⌘→` / `⌘K ⌘↓`: Focus left / top / bottom / right editor group (split)
- `View: Maximize Editor Group`: Zoom into a single split
- `View: Close Editors in Other Groups`: Close all other splits

#### Moving

- `⌘⌥0`: Toggle layout between horizontal and vertical splits
- `^⌘←` / `^⌘→`: Move a split into the tab group to the left / right (creates a new tab group if one doesn't already exist)
- `⌘K ←` / `⌘K ↑` / `⌘K →` / `⌘K ↓`: Move the entire tab group to the left / up / down / right

#### Untitled Documents

- To get an untitled window in a split, first use `⌘N` to create a new untitled file, then use `Move Editor into Below Group` to move it to a horizontal split.

## Sidebar

- `⌘B`: Toggle left sidebar
- `⌥⌘B`: Toggle right sidebar 

### Sidebar Tabs

- `⇧⌘E`: Focus Explorer (files)
    - There's a `File: Reveal Active File in Sidebar` command, but there's no default shortcut for it
- `⇧⌃G`: Source control
- `⇧⌘D`: Run and Debug
- `⇧⌘X`: Extensions
- `⌃backtick`: Focus terminal

### Explorer

- `⌃↩`: Open file in a split
- `␣`: Open file
- `⌘K E`: Focus open editors
- `⌘K ⌘0`: Collapse folders in sidebar (note that this will not collapse search results unfortunately)
- `⌘-click`: Select a file without opening it, or select a directory without expanding it
- To quickly preview files in succession, when the Explorer has focus use `␣` to open the file. The Explorer will maintain focus and you can go to the next file with the arrow keys, and hit `␣` to open a different file.

## Bottom Panel

- `⌘J`: Toggle bottom panel
- `⌃backtick`: Toggle terminal
- `⇧⌘M`: Show Problems (issues)
- `⇧⌘Y`: Show Debug Console
- `View: Toggle Maximized Panel`: Maximize the panel

### Terminal

- `⌃backtick`: Toggle terminal
- `⇧^backtick`: Make new terminal
- `⌘\`: Split terminal
- `⇧⌘[` / `⇧⌘]`: Switch terminals
- Right-click directory and choose `Open in Integrated Terminal`

## Quick Open

After using `⌘P` to fuzzy open a file:

- `↩`: Opens in a new tab
- `⌘↩`: Opens in a new vertical split
- `⌥↩`: Opens in a new vertical split
- `⌃↩`: Opens in a new vertical split

There does not appear to be a way to open a file from Quick Open in a horizontal split, as a workaround, first open the file in vertical split and then use `⌘⌥0` to swap the layout.

## Workspace

- `⌘K F` (`File > Close Folder`): Close folder in workspace (e.g., if there's only one open folder this will result in an empty document)
- To open the directory of the current file, just use `⌘O`, which will default to the directory of the current file (although this will close all the other open files)
- To add multiple directories to a single workspace, choose `File > Add Folder to Workspace...`
- Workspaces can be saved as a `.code-workspace` with `File > Save Workspace As...`