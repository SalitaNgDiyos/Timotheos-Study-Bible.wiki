# Desktop — Getting Started & Interface

## Getting started

  - Install Timotheos with its installer (Windows) or its package (Linux: a `.deb`, or the `.AppImage`) and start it. On Windows, SmartScreen may warn the first time because the program is not code-signed: choose *More info → Run anyway*.

  - Timotheos comes with one Bible, *Ang Malayang Biblia* (New Testament). When Internet access is enabled in *Options → Internet & Privacy*, it can check for live translation updates on startup and update itself silently in-place. Bring in your own modules in either of two ways:
    

      - **Import** (toolbar, *File → Modules → Import…*, `Ctrl+I`), or drag module files onto the window. Timotheos checks each file and copies the ones it can use into its own library. A report then says, for every file, what it was recognised as, or why it was not imported. `.zip` and theWord `.twzip` files are unpacked.

      - **Options → Modules → Add folder…** (`Ctrl+O`) reads modules where they already are, in any folder you choose, without copying them. Sub-folders across nested levels (including OS links, Windows `.lnk` shortcuts and `.timotheos-link` folder links) are searched too, and sub-folders or links whose name or target starts with `-` or `.` are skipped (a folder meant to be ignored).

    

  - Each Bible is read in a **Bible view** of its own. Click the Bible's name at the top of a view to choose another Bible; **Panels → Bible View** opens one more view.

  - The **tour** shows the main buttons the first time you start: the screen dims, the real button glows and a bubble explains it (reading and switching Bibles, getting modules, Search, My Study and My Topical Verses). You can click the glowing button, go *Back* or *Next*, or press **Skip** at any time. *Don't show tours again* turns tours off, and so does the switch in *Options → Skin* (*Tours*). *Help → Start the Tour* plays it again. After an update, a short tour shows what is new in that version.

## The screen

![Timotheos Desktop 9-Panel Study Workspace](https://raw.githubusercontent.com/wiki/SalitaNgDiyos/Timotheos-Study-Bible/images/shot-workspace-night.webp)
*Timotheos Desktop workspace: Word Search, Bible Tree, Library word lookup, dual Bible views, My Study, Book Modules, Commentary, and Parallel Bibles side by side.*

![Timotheos Greek Septuagint and Strong's Studio Workspace](https://raw.githubusercontent.com/wiki/SalitaNgDiyos/Timotheos-Study-Bible/images/shot-greek-studio.webp)
*Original-language study in Studio Hardware dark amber skin: Greek Septuagint (Rahlfs+) with Strong’s, Bible Tree verse grid, multi-dictionary lookup, Commentary, and Parallel Bibles.*

  - **Title bar**: the **File**, **View** and **Help** menus (`Alt+F`, `Alt+V`, `Alt+H`). It takes the colours of your skin.

  - **Toolbar**, from left to right:
    

      - **Import**.

      - **Layout & Panels** (View menu): show or hide panels, and choose a layout.

      - **Skin**.

      - **Options**.

    

    Words beside the icons can be hidden in *Options → Layout & toolbar*.

  - **Bible view** in the middle, with the book and chapter in its caption and **A− / A+** for the text size.

  - **Panels** around it: *Bible Tree*, *Commentary*, *Library*, *Book Module* (unlimited instances), *Bible search*, *Book search*, *My Study*, and *Parallel Bibles* (from *Layout & Panels*).

  - **Status bar** at the bottom: the current verse and how many modules are loaded. It can be turned off in Options.

## Moving and arranging panels

![Timotheos Dockable and Detachable Panels](https://raw.githubusercontent.com/SalitaNgDiyos/Timotheos-Study-Bible/Timotheos-XPC/app/renderer/guide-img/desktop-docking.svg)
*Dockable panels: zero-overlap side-by-side splits, compass drop targets, pop-out multi-monitor windows, and saved layouts.*

  - **One panel per space:** panels are never stacked as tabs. Each open panel has its own space, so none covers another. Panels that were tabbed together before are split into side-by-side spaces when Timotheos starts.

  - **Opening a closed panel:** when something needs a closed panel (a *Look up*, *Bible Search* with `Ctrl+F`, a book link, *Commentaries on this verse*…), Timotheos first asks **Add the … panel?** and shows a small map of your window. It suggests splitting the panel you are using (its right or lower half). Point at another panel to split it on that side, or click an empty space, then **Add panel**. **Cancel** (or `Esc`) leaves everything as it was.

  - **Drag** a panel by its caption. While you drag, arrow targets appear:
    

      - The three at the window edges dock the panel on the **left**, **right** or **bottom**.

      - Over another panel, a small compass lets you put it **above/below** (or left/right of) that panel, and that panel gives it half of its space (a panel too small to split takes no more panels).

      - A shaded box shows where it will go.

    

  - Drop a panel anywhere else to **float** it as a small window. Move a floating window by its caption (Edit Layout does not need to be on) and resize it from its bottom-right corner. It can go partly past the edges of the Timotheos window. Dragging only moves it; it never docks by itself: use its **Dock** button. When a panel floats, the place it left stays empty and no other panel grows or shrinks; **Dock** puts it back into that place.

  - **Pop out** (the button with the arrow out of a box on a panel's caption): the panel moves into a window of its own, which you can drag anywhere on your screen or onto another monitor. Its place in the main window stays empty. Close that window with its own close button and it is simply gone. Timotheos remembers the popped-out windows, with their place and size, and opens them again at the next start; closing the main window closes them all. A popped-out window reads from the main window, so notes, highlights and bookmarks you make in either one show in both. Changes to options made in a popped-out window last only in that window.

  - Caption buttons:
    

      - **A− / A+**: text size, on panels with Bible, commentary, dictionary or book text.

      - **Float / dock again**.

      - **Maximize**.

      - **Close**.

    

    Double-click a caption to float it or dock it again.

  - **Adding and moving panels (improved 0.6.95):** open *View → Layout & Panels…*, then **click, hold, and drag** any panel kind (Bible View, Book Module, Bible Tree, Commentary, Library, Bible search, Book search, My Study, or Parallel Bibles) onto an available empty space at least 1″ × 1″ in size. The menu stays on top while you drag and available empty spaces highlight with a green border. Only the dropped panel sizes itself into that space; other panels stay in place without moving or splitting. If no empty space is available yet, the menu shows a notice reminding you to enable **Edit Layout** and move or resize panels to open space.

  - **Edit Layout:** switch on **Edit Layout** in the *View → Layout & Panels…* window (or *Options → Layout & toolbar*) while arranging to pull any panel edge inward without stretching its neighbour—opening empty spaces between or around panels—and to keep a panel's old space open when you move or close it. Switch it off when done to return to linked dividers and automatic gap-filling.

  - **Closing a panel:** the panel closes and an **empty space** stays where it was; no other panel moves or grows. This is so for Bible views too: closing one Bible view leaves its own place empty, and the other views stay where they are. Fill the empty space by dragging a panel in from *View → Layout & Panels…*, or choose a layout there.

  - **Add Panel and Split Space:** every empty space (the one a closed panel leaves, or a place made with Split Space) shows two links: **Add Panel** lists every panel (Bible View, Book Module, Bible Tree, Commentary, Library, Bible search, Book search, My Study, Parallel Bibles); the one you pick fills exactly that space and no other panel moves or grows. **Split Space** opens the grid picker (rest the mouse to preview, click to choose how many columns × rows, only as many as fit) and divides the space into empty places, each with its own links. When a space is too small to split, only **Add Panel** shows. Both work with Edit Layout on or off; you can still drag a panel in too.

  - **Change grid…:** each block of empty places has its own **Change grid…** button at its top. The picker starts at the block's present grid; as the mouse moves over it, the block changes on screen at once, and a click keeps it. **Cancel** (or Esc) puts it back. Only that block changes; the open panels and other blocks stay. The small **×** beside it removes that block's empty places.

  - **Design your layout** (on an empty window, after *Close all panels*) now goes up to **6 × 3** panels when the window is wide enough; a narrower window offers fewer columns.

  - **Undo / redo:** the two arrows at the top of the *Layout & Panels* window (and in that window when it is popped out) undo and redo layout changes: closing, opening, moving and resizing panels, splitting, layouts chosen, and Bible views closed (they come back with their Bible). `Ctrl+Alt+Z` / `Ctrl+Alt+Y` work too, but only while the Layout & Panels window is open. Up to **10** steps back; changes made quickly one after another are one step. The history lasts until Timotheos is closed.

  - Drag the narrow gaps between the areas to make columns wider and rows taller. *Size of everything in this panel* in a panel's palette menu makes its fonts and controls smaller or larger.

  - **Panels** on the toolbar:
    

      - **Bible View** adds another Bible view, already showing a Bible. Closed panels are reopened here too.

      - Offers ready layouts (*Classic*, *Word study*, *Reading*; each panel in its own space) and your saved layouts, each shown with a live miniature thumbnail of its actual panel arrangement.

      - *Save current layout as…* keeps your own arrangement under a name.

    

  - **Reading focus** (`F11`, or *View → Reading Focus*) hides the docked panels; press it again to bring them back.

  - Your layout is remembered when you close Timotheos. **Reset Layout** in *View → Layout & Panels…* goes back to the classic layout.
