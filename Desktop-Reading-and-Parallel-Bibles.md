## Reading the Bible

### Going to a passage

- Press <kbd>Ctrl+G</kbd>, or click the verse reference at the top of a Bible view, and choose the book, chapter and verse. You can also type a reference in the box at the top of the *Bible Tree* panel, for example `Jn 3:16`, `Juan 3:16`, `Tob 5`, `Ecclus 24:3`, and press Enter.
- Or use the book and chapter lists, or click a chapter in the **Bible Tree** panel.
- Keys in the Bible text:

  - <kbd>←</kbd> <kbd>→</kbd>: chapter.
  - <kbd>Ctrl+←</kbd> <kbd>Ctrl+→</kbd>: book.
  - <kbd>↑</kbd> <kbd>↓</kbd>: verse.
  - Type a number to jump to that verse (<kbd>Shift</kbd>+number: chapter).
  - <kbd>Alt+←</kbd> <kbd>Alt+→</kbd> or <kbd>Backspace</kbd>: back and forward through the places you visited.

- Click a verse number to select the verse. The Commentary panel follows the selected verse.

### Bible views (several Bibles)

Each Bible is read in a **Bible view** of its own; the views stand side by side in the middle of the window.

- **Panels → Bible View** opens another view; click **×** in its caption to close it. theWord and e-Sword Bibles can be mixed.
- The **active view** (with the coloured border) is the one you last clicked: the toolbar, the arrow keys and the Commentary panel follow it.
- Click the Bible's name in a view's caption to choose another Bible for that view.
- The **link** button: views normally move together. Switch it off and that view reads on by itself (its caption then shows its own book and chapter); switch it on again and it rejoins the others.
- **A− / A+** in a view's caption make only that view's text smaller or larger (also <kbd>Ctrl</kbd> + mouse wheel over the view).
- The **side bar** of a view switches things for that view only: **S** Strong's numbers, **M** morphology, **F** footnotes, **H** headings, **J** words of Jesus in red, **I** added words in italics, **X** cross-references, **L** lemmas, **⫼** intralinear view, **#** verse numbers (in the text or hidden), **Aa** the font of the view, 🔊 read aloud and **⚙** more options.
- **⚙** in the side bar: footnote marks as 1 2 3, a b c or *, the footnotes listed under the chapter, which lines the intralinear view shows, and the Bible's **own switches** (some theWord Bibles define switches of their own, e.g. **V** for variant readings; a one-letter switch also works as a key).
- **Intralinear View** (<kbd>Alt+I</kbd>) puts each tagged word over its original Greek or Hebrew word, a transliteration, the Strong's number, the morphology and the lemma. Where the Bible gives no lemma, the original word comes from your Strong's dictionary. In an interlinear Bible the **English gloss** (the English word or phrase after each Greek or Hebrew word) is one of the lines, so it lines up with the codes. It is also shown raised, small and coloured when Intralinear View is off.
- *View → Side by side* (<kbd>Ctrl+H</kbd>) or *One under another* (<kbd>Ctrl+J</kbd>) arranges the views.
- *Panels → Mark differences* compares the first view with the others (those that move together) word by word.

### New in Timotheos XPC (0.6.189)

- **Bible view Paragraph mode toggle (0.6.189).** Each Bible view now has a **¶** button on its side bar (and a *Paragraph mode* option in its ☰ menu); turning Paragraph mode off inserts a line break at the end of every verse.
- **Pop-out window dragging, Book Module panels, & Bible Tree rename (0.6.189).** Fixed popped-out desktop panel windows so their title bar drags smoothly across monitors. Added unlimited multi-instance **Book Module** panels (pick any library book from the top title bar without categories, complete with Library tools plus font, colour, background, alignment, line spacing, highlighter, underline, text size, and drag-to-scroll buttons), removed the duplicate in-body topic/module header in Library and Book Module views, and renamed *Books & chapters* to *Bible Tree*.
- **Module Greek/Hebrew colours & automatic dark/light theme contrast (0.6.189).** Added colour pickers for module Greek and Hebrew text (including `build.greek.font` / `build.hebrew.font` runs) and an automatic dark/light brightness adjuster in *Options → Look & Feel* so inline colours stay readable in any theme.
- **Custom layout auto-save & Ctrl+Left Click word lookup (0.6.189).** Switching layouts automatically saves changes made to custom saved layouts (built-in presets are never overwritten; toggleable in *Options → Layout & toolbar*), and <kbd>Ctrl+Click</kbd> on a Bible word now looks it up in the Library (with the shortcut hint shown in the right-click menu).
- **Portable Mode archives & in-place updates (0.6.189).** Linux `.tar.gz` and Windows `_Portable.zip` archives unpack ready to run in Portable Mode with `portable.json` and an isolated `Timotheos Data` folder (plus `Start-Timotheos-XPC.sh` on Linux), letting regular `Neon` and `Timotheos XPC` run simultaneously side by side with completely separate configs while updating cleanly in place via *Check for updates*.
- **RichView book and commentary formatting (0.6.189).** Fixed nested bullet and numbered lists, hanging indents, bullet glyphs (solid `•` and hollow `○`), and paragraph spacing in theWord `.twm` books, commentaries, and dictionaries so they render cleanly like theWord.
- **Dedicated Timotheos-XPC track (0.6.189).** Builds from the `Timotheos-XPC` branch are titled **Timotheos XPC** (Linux and Windows) and check updates strictly from their own `timotheos-xpc` release so regular `Neon` and `Tablet-S` builds stay separate.
- **Parallel Bibles missing-Bible notice (0.6.189).** When a Bible in a parallel set is uninstalled or hidden in *Manage Modules*, Parallel Bibles now shows a slim bar distinguishing uninstalled vs. hidden modules with one-click **Remove from set** and **×** dismiss buttons (and *Change this set…* / *Delete this set* or *Single Bible* actions if all Bibles in the set are gone). Uninstalling a Bible in *Manage Modules* also removes it from saved parallel sets automatically.
- **Offline mode by default & Internet access toggle (0.6.189).** All Internet activity (startup app update checks, online module downloads, live module updates, and PC Cloud Sync) is disabled by default on fresh installs. A first-run notice and *Options → Internet & Privacy* let you keep Timotheos completely offline or turn Internet access on, with a security warning for users in restricted countries.
- **Bible view Parallel side-panel button (0.6.189).** Each Bible view's left icon bar includes a matching **Parallel** icon button so you can switch that same view between a single Bible and any Parallel Bible set without opening a second panel.
- **Layout tab strip (0.6.189).** Under *View → Layout Tab Strip* or *Options → Layout & toolbar*, display a compact tab strip along the left edge (vertical), top, or bottom (or keep it hidden) with **+** and **−** buttons to switch, save, or remove layouts with one click.
- **Bible tree auto-collapse (0.6.189).** A toggle button on the *Bible Tree* bar (and in *Options → Layout & toolbar*) collapses other expanded books whenever you open a new book in Tree mode.
- **Added words (italics) normal colour option (0.6.189).** In *Options → Skin & colours → Colours in the text*, tick *Show italicized (added) words in the normal text colour* (or pick a custom colour).
- **Click a word to open its dictionary topic (0.6.189).** Clicking a word in a Bible view now opens a matching dictionary topic in the docked Library panel (when enabled in Options).
- **Module `tw://` links & screen mode switching (0.6.189).** Fixed `tw://` hyperlinks targeting commentary/book IDs, verse keys, whole-chapter links, and `-0.0.0` suffixes, and added *View → Change Screen…* when running in Tablet Workbench / Quiet Reader mode.

### New in 0.6.188

- **Interactive tour (0.6.188).** A spotlight tour: the screen dims, the real button glows, a bubble explains it, and you can tap the real button. It shows on the first start (reading and switching Bibles, getting modules, Search, My Study and My Topical Verses) and, after an update, a short tour of what is new. Every step has **Skip** and *Don't show tours again*; *Options → Skin → Tours* switches both tours on or off; *Help → Start the Tour* (phone: *More → Start the tour*) plays the first tour again. Each new feature that has a place on the screen gets its own step in the tour of its version.
- **Phone: only Quiet Reader and Tablet Workbench (0.6.188).** Clear Tabs and Study Desk were retired. A phone that used one opens in Quiet Reader and is told once; phones start in Quiet Reader and tablets in the Tablet Workbench with no choice screen; *More → Change screen* still switches between the two.
- **Phone: a smaller Next chapter card (0.6.188).** The card at the end of a chapter is about half its former size.
- **Phone: Word Search results show again (0.6.188).** On the Search page, after you tapped Find, nothing appeared below the search box: the line with the number of verses and the verses themselves were squeezed to no height. They now show below the search box, and the page scrolls through them. Tested in the phone layout on Linux only, not on a real phone.
- **Check for updates asks GitHub every time (0.6.188).** It no longer answers from a copy saved at an earlier check, which could say *You have the newest version* while today's build was already out. Under the answer it now lists what GitHub gave (for example *0.6.187 · build 477, 0.6.188 · build 478 (today's build)*). If GitHub refuses because too many checks came from your internet address, the window says so and when to try again.

### New in 0.6.187

- **Switching to a Bible that lacks the book you are reading (0.6.187).** If you switch Bibles while reading a book the other Bible does not have (for example Wisdom of Solomon, then a Greek Bible without it), the view now stays on the Bible and verse you were reading and a message says which Bible has no such book. Before, it jumped to Genesis with the same chapter and verse number. Tested on Linux only.

### New in 0.6.182

- **Android Tablet Workbench UI (0.6.182).** Android tablets (600dp and wider, or chosen via *Change screen → Tablet Workbench*) now automatically open the full multi-pane desktop layout with touch-friendly 40–44 px buttons, scaled icons, finger-draggable panel splitters, tap-friendly menus and verse picker tiles, and long-press verse context menus.

### New in 0.6.181

- **Three Android APK editions (0.6.181).** Releases now ship a clean module-free Android APK (`Android.apk`), `Android_PinoyPackage.apk` (with AMB-NT and Pinoy starter modules), and `Android_LXX+Byz.apk` (with eBible.org’s latest Brenton English Septuagint and English Majority Text Version), and Android *Check for Updates* automatically updates each edition to its matching package.

### New in 0.6.180

- **One-swipe return to last-read book on Android (0.6.180).** Swipe inward from the right edge of the Bible screen (or tap the book shortcut in the navigation pill center `⋮` menu) to slide your last-read `.gbk` book or library module right back open at its exact topic and scroll position; swipe right to return to the Bible.

### New in 0.6.179

- **Deuterocanon in verse picker and compact Word Search Options tab (0.6.179).** Fixed the verse picker in Parallel Bibles and linked Bible Views so Deuterocanonical / Apocrypha books from any open Bible in the view or Parallel set appear reliably. Moved the Word Search Bible selector, book range, and search options into a dedicated **Options** toggle button next to *+ Syntax* so the verse hits list gets maximum vertical space.

### New in 0.6.178

- **Windows .exe installer with silent in-app auto-updates (0.6.178).** Replaced the Windows .zip package with a per-user Windows x64 `.exe` installer (Start Menu and Desktop shortcuts, no admin prompt), and wired Check for Updates to install updates silently in place and restart Timotheos automatically without an external wizard.

### New in 0.6.177

- **Update check rate-limit fix and desktop color palette swatch fix (0.6.177).** Combined update checks into a single GitHub API request with ETag/304 caching to prevent HTTP 403 rate-limit errors, and fixed invisible color swatches in the active verse background, highlighter, and underline palette popups on Navy & Paper Folder and other desktop UI styles.

### New in 0.6.175

- **Center options button on the phone navigation pill (0.6.175).** Added a vertical three-dots options button in the center of the floating phone navigation pill in a raised circular accent-ring hub, providing one-tap access to Show/Hide navigation bars, Reading view, Choose Bible, Go to verse, Search, Options, and Reset pill position.

### New in 0.6.174

- **Atomic single-tap phone navigation across Bible translations and verses (0.6.174).** Made phone back/forward navigation switch Bible translation, rebuild book navigation, and jump to the target verse in one atomic step, and stopped pushing empty missing-chapter screens onto the Back stack so one tap always lands directly on the previous or forward reading state.

### New in 0.6.173

- **Single-tap phone back/forward navigation pill (0.6.173).** Unified phone back/forward history snapshots across Bible translation switches and chapter jumps, automatically skipped stale or no-op history entries, and handled quick taps directly on touch release so the phone navigation arrows respond in a single tap.

### New in 0.6.172

- **Back and forward navigation across Bible translations (0.6.172).** Switching Bible translations now records a navigation step on both the phone floating back/forward pill and the desktop Back/Forward history buttons, so tapping Back returns to your previous Bible translation (and verse) and Forward switches back again.

### New in 0.6.171

- **Phone word correction patches for The Bible Maker (0.6.171).** Tap and hold any verse or selected word(s) on the phone and choose **Correct** to open the Word Correction dialogue. The top two sections show the **Lemma Definition** from TGBEL (GBL) and the **Morph Code** from PMAD/RMAC, followed by the target word(s), replacement word(s), and reason for change. Submitting opens your email app addressed to `malayangbiblia@gmail.com` with the verse, selected and replacement words, reason, and lemma/morph details in the message body.

### New in 0.6.166

- **Silent desktop updates, improved dark-backdrop dialog & panel icon contrast, and pop-out desktop dialog windows (0.6.166).** Removed the update channel dropdown and engine names from *Help → Check for Updates* so desktop builds automatically check desktop releases quietly. Redefined text and muted colours on dark dialog surfaces in *Navy & Paper Folder* so all dialogue text is light and readable while light cards stay dark, and brightened all panel label bar icons (`.dcap .dbtn`). Enabled dragging any popup or modal dialog past the edge of Timotheos (or clicking **↗**) to pop it out into a real standalone desktop OS window that moves freely anywhere across your screen with live settings sync.

### New in 0.6.165

- **Universal panel » button overflow, draggable popups & OS pop-out windows, and Navy & Paper Folder modal contrast fixes (0.6.165).** Extended horizontal **»** double-arrow button overflow to all desktop panels (Bible View, Parallel Bibles, Commentary, Library, Search, and My Study) so narrow panels never show horizontal scrollbars under toolbars. Made all in-app popup and modal dialogs (Options, Module Properties, Copy Verses, Check for Updates, Download Modules, About, and verse popups) draggable by their header bar, and enabled native OS pop-out windows in Electron so any panel can be dragged anywhere across the desktop or onto a second monitor. Fixed light-on-light text inside Copy Verses, Options, Download Modules, About, and Module Properties cards when using the *Navy & Paper Folder* skin.

### New in 0.6.164

- **Slimmer window controls, pinned Search controls with » overflow, and expanded Search verse context menu (0.6.164).** Reduced Electron’s top-right minimize, maximize, and close button overlay height from 36 px to 29 px so it sits flush inside the 30 px titlebar ribbon. Updated the Search panel so only the verse/book hits list scrolls vertically while the top controls stay pinned, and folded overflowing Search button rows into a clean **»** double-arrow menu instead of showing a horizontal scrollbar. Updated the right-click menu on Search verse hits to include **Copy all verses**, **Copy all verses to list**, **Send to Copy Verse Range…**, and **Send all to Copy Verse Range…** (replacing *Copy verse range…*).

### New in 0.6.162

- **Theme-adaptive taskbar & window icon (0.6.162).** Wired `TimotheosLogo` to dynamically update the desktop window and taskbar icon to match the closest color of your active UI skin (including all 5 new desktop skins) whenever you switch themes or click the top-left emblem, and installed all real Timotheos hicolor icon sizes (32×32 to 512×512) with `xdg-icon-resource forceupdate` in the Debian package.

### New in 0.6.161

- **Fix post-0.6.159 startup freeze and KDE Plasma Wayland taskbar icon (0.6.161).** Stopped Electron desktop startup from triggering background GitHub module-update scrapes and automatic module re-imports 7.5 seconds after launch (module update checks remain available on demand inside *File → Modules → Download…*), restored 0.6.158’s smooth Linux GPU defaults, and aligned Electron’s Linux `WM_CLASS` / Wayland `app_id` (`timotheos`) and system icon path so KDE Plasma displays the custom Timotheos icon in the Task Manager.

### New in 0.6.160

- **Fix nonstop update loop and Linux GPU blanking/VSync errors (0.6.160).** Stamped the GitHub Actions build number into `app/renderer/buildinfo.js` during Linux and Windows Electron builds, prevented build-0 copies from re-offering the same version, added IPv4-first DNS and a 15-second timeout to desktop update checks, and disabled Chromium hardware GPU acceleration by default on Linux to eliminate `GetVSyncParametersIfAvailable()` freezes and blank screens (set `TIMOTHEOS_ENABLE_GPU=1` to opt back in).

### New in 0.6.159

- **Electron PC auto-updater, Clean Command Bar Search redesign, and taskbar app icon fix (0.6.159).** Enabled built-in **Check for Updates**, startup auto-update checks, SHA-256 verification, and **Download Modules** in Electron desktop builds (with graphical `pkexec` installation on Debian/Ubuntu Linux and newest-asset selection on the `electron` channel). Redesigned the Search panel into a cleaner, uncluttered Command Bar layout with underline mode tabs, a compact target bar, a collapsible **+ Syntax** helper drawer, and clearly labeled *Bibles* and *Range* rows. Restored the custom Timotheos app icon in the Linux and Windows taskbar, Alt-Tab switcher, and Task Manager by setting the native window icon on all windows, installing the icon to `/usr/share/pixmaps`, and matching `StartupWMClass`.

### New in 0.6.158

- **Navy & Paper Folder contrast, sharper PC fonts and buttons, and restored dropdown menu delay (0.6.158).** Fixed dark-on-navy text contrast inside Options and modal dialogs when using the *Navy & Paper Folder* skin so labels, headings, helper text, and links are crisp and readable while light paper cards and controls keep dark text. Improved desktop font and button sharpness by enabling medium Chromium/Skia font hinting on Linux, using native regular font weight on buttons and tabs, and replacing blurred button drop-shadows with crisp 1 px borders and zero-blur hairline highlights. Restored the default 180 ms hover-leave delay on titlebar and panel dropdown menus so moving the pointer across menu items and submenus feels smooth and forgiving.

### New in 0.6.157

- **Electron stability, Debian packaging, Tauri data reuse, and custom working modules directory (0.6.157).** Fixed Debian `.deb` package permissions (`a+rX`) and added a post-install hook to refresh the desktop application menu and icon cache automatically. Electron desktop builds now automatically detect and reuse an existing `org.timotheos.bible` data folder when upgrading from Tauri so all modules, notes, highlights, and settings stay intact. Reduced random multi-second freezes on Linux by disabling Chromium VSync presentation stalls and `/dev/shm` exhaustion, removing per-database 128 MB SQLite memory-mapping, debouncing settings and module-cache writes, yielding between multi-module library scans, and fixing a startup error in `modules.js`. Added a **Working modules directory** setting under *Options → Modules* so you can choose any folder for imported, downloaded, and user-created modules (or reset back to default).

### New in 0.6.156

- **Electron desktop builds on Neon and keyboard shortcut fixes (0.6.156).** Switched Linux (Debian `.deb` and portable `.tar.gz`) and Windows (`.zip`) desktop builds on `Neon` to Electron 37 for sharper Chromium font rendering and consistent styling, while keeping Tauri 2 for Android phone builds. Fixed all five keyboard shortcut issues found in the audit: wired **Bible Verse Search** (<kbd>Ctrl+Shift+F</kbd>) and **Undo / Redo layout** (<kbd>Ctrl+Alt+Z</kbd> / <kbd>Ctrl+Alt+Y</kbd>) in the shortcut dispatcher, exposed **Developer Tools** (<kbd>Ctrl+Shift+I</kbd>) in *Options → Shortcuts*, allowed Shift-remapping on view toggles, updated the Keyboard Shortcuts help window and User Guide table; and added two selectable desktop update channels (**Electron** and **Tauri**) inside *Help → Check for Updates*.

### New in 0.6.155

- **Uniform Search panel button font sizes, instant unhover-close on all panel menus, and fixed Bible background textures (0.6.155).** Standardized all buttons in the **Search** panel (Word Search and Bible Verse Search) to one consistent font size; wired every panel dropdown and 3-dots (`⋯`) menu across docked panels, Parallel Bibles, Library, and vertical toolbars to close instantaneously when the mouse leaves the menu area; and fixed the *Options → Appearance → Texture* options (*Paper*, *Linen*, and *Soft edges*) so they render visibly on docked Bible views across all light and dark skins.

### New in 0.6.154

- **Fixed titlebar buttons, flat dropdown menus, and sharp native font rendering (0.6.154).** Fixed CSS specificity so the titlebar menu buttons (*File*, *View*, *Help*) and window controls stay genuinely flat and borderless across all skins and UI styles; removed the emboss effect from all dropdown menus, context menus, and select lists; and restored crisp native subpixel font rendering without grayscale blur or button text shadows.

### New in 0.6.153

- **Clean titlebar buttons, embossed navigation arrows, richer button sheen, and sharper fonts (0.6.153).** Made the titlebar menu buttons (*File*, *View*, *Help*) and window controls stay flat and borderless across all skins and UI styles like the Classic look; applied matching embossed button styling to the verse, chapter, book, and history navigation arrows in both Bible View and Parallel Bibles; enhanced the satin shine highlight on buttons across the desktop UI presets; and sharpened UI font rendering and label contrast.

### New in 0.6.152

- **Balanced button micro-embossing, updated Search shortcuts, and cleaner Bible View verse browser (0.6.152).** Added a subtle middle-ground button micro-emboss across the desktop UI presets for cleaner tactile depth on both light and dark skins. Remapped the Search keyboard shortcuts and View menu to match the unified Search panel: <kbd>Ctrl+F</kbd> for **Word Search (Bibles)**, <kbd>Ctrl+Shift+F</kbd> for **Bible Verse Search**, and <kbd>Ctrl+Alt+F</kbd> for **Word Search (Books & Modules)** (all customizable under *Options → Shortcuts*). Removed the redundant search box from the Bible View verse browser popover.

### New in 0.6.151

- **Sharper UI edges, reduced embossing, light-skin contrast fix, and clean Bible Verse Search checklist (0.6.151).** Refined all five desktop UI presets with sharper corners, crisp 1 px lines, richer color balance, and flatter, less embossed button styling; made every UI style adapt cleanly to both light and dark skins (fixing dark buttons on light skins in Options, menus, and toolbars); and aligned the **Choose the Bibles to show** checklist in Bible Verse Search into a clean vertical list.

### New in 0.6.150

- **Richer desktop UI themes, Bible picker in Bible Verse Search, and no pseudo phone updates on PC-only releases (0.6.150).** Deepened the contrast and surface styling of all five new desktop UI presets (**Studio Gunmetal & Amber**, **Angled Slate & Gold**, **Navy & Paper Folder**, **Frosted Slate Glass**, and **Drafting Silver Grid**) with sculpted keycap buttons, recessed input wells, styled solo Bible view tabs, and crisp corners. Added a full Bible selector to **Bible Verse Search** (*Open Bibles*, *Active Bible only*, *All installed Bibles*, and *The Bibles I tick below* with a searchable checklist). Updated *Check for updates* and release tagging so PC-only updates no longer build a pseudo Android release or prompt the phone app to update.

### New in 0.6.149

- **Five new desktop UI presets, live multi-verse Spotlight, and Search verse right-click menu (0.6.149).** Added five new desktop UI style and color presets under *Options → Appearance* (**Angled Slate & Gold**, **Navy & Paper Folder**, **Studio Gunmetal & Amber**, **Frosted Slate Glass**, and **Drafting Silver Grid**) with an independent **Tabs & buttons style** selector so you can combine any tab and button shape with any skin. Fixed **Bible Verse Search** so the live Spotlight book, chapter, and verse dropdown stays active after commas, semicolons, and new lines without flagging half-typed references in red. Right-clicking any verse hit in **Search** (both Word Search and Bible Verse Search) now opens a menu with **Add to verse lists**, **Add to My Topical Verses**, **Copy verse range…**, and **Copy selected verse**.

### New in 0.6.148

- **Fixed Word Search book scopes & cleaner Search panel (0.6.148).** Word Search category scopes (*History*, *Poetry & Wisdom*, *Major Prophets*, etc.) now use explicit book sets (including matching Deuterocanonical/Septuagint books) instead of order-dependent ranges, fixing 0-hit inverted ranges under Septuagint (LXX Rahlfs / NETS) and missing Psalms under Greek Orthodox; excluded Laodiceans from the Deuterocanonical scope; renamed scope labels to *Old Testament (Full)*, *Old Testament (39 books)*, and *Deuterocanonical books only*; and removed the redundant *Hits by book* bar chart above the results since the *By book* tab already shows the full breakdown.

### New in 0.6.147

- **Renamed Old Testament book order option (0.6.147).** In *Options → Modules*, replaced "Apocrypha and the order of the books" / "Place the Apocrypha" with **Order of Old Testament Books**, and renamed the KJV option to **Original KJV 1611**.

### New in 0.6.146

- **Fixed space and special-character dividers in Bible Verse Search (0.6.146).** Typing references with a space or special-character divider (such as `john 3 16`, `john 3 16-18`, or `psa 23/1`) in Bible Verse Search now resolves and displays the verses cleanly, matching the live Spotlight validation.

### New in 0.6.145

- **Unified Search panel with Word Search and Bible Verse Search (0.6.145).** Combined Bible Search and Book Search into one **Search** panel with two modes: **Word Search** (search in Bibles, Books & Modules, or All at once, with visual query-builder chips, a clickable hit distribution bar chart by book, instant result filtering, inline surrounding-verse context peek, and one-click Save to Verse List / Copy All) and **Bible Verse Search** (real-time Spotlight dropdown filtering books from the first letter, chapters, and verses, accepting any special-character divider, pasting up to 100 verse references separated by `;` or `,` with `:`/`.` dividers, `-` ranges, and whole-chapter lookups, displayed in parallel stacked order scrollable inside the Search panel with green valid and red invalid visual feedback). The same Spotlight dropdown is also active in the main Bible view reference bar.

### New in 0.6.144

- **Instant first file picker on Linux (0.6.144).** Set Linux startup defaults (`GIO_USE_VFS=local`, `GIO_USE_VOLUME_MONITOR=unix`, `NO_AT_BRIDGE=1`, and `GTK_USE_PORTAL=1`) before GTK3/WebKitGTK initializes when not already overridden in your environment, eliminating the slow first-instance Open/Save file dialog stall on Debian and KDE Plasma.

### New in 0.6.143

- **My Learnings is now My Topical Verses (0.6.143).** The name changed everywhere: the Library dictionary, the verse right-click menu (**Add to My Topical Verses**), My Study and the exported file. It is now a list of its own. Only the verses you add with **Add to My Topical Verses** go into it. Your notes in My Study (right-click, *Add a note…*) are plain notes again and no longer feed the dictionary: the Topic and Subtopic boxes are optional in them. The first time you start this version, the notes you already had with a topic are moved, once, into My Topical Verses, and the rest stay in My Study. Your study file as it was before is also kept next to it (*my-study-data.before-topical.json*). Your saved settings for the dictionary (which branches were open) carry over by themselves. Tested on Linux only; the move was tested with sample data.
- **The word item is gone (0.6.143).** The verse menu no longer has *Add “word” to My Topical Verses*. Word notes you already saved stay as they are and can still be edited. *Note on “word”…* is still in the menu for a plain note on a word.

### New in 0.6.142

- **Edit My Topical Verses on its own page (0.6.142).** Open *My Topical Verses* in the Library and every note on a page now has two small buttons: the pencil (**Edit**) opens the note window, where you can change the text, the verse, the topic and the subtopic (changing the topic or subtopic moves the note), and the bin (**Delete**) asks first and then removes the note. Each topic and subtopic heading has a pencil to **Rename** it: all its notes are renamed together, and if the new name already exists in the same place the two are merged (a message tells you how many notes were changed). The list and the page are made again at once, and the same notes change in the Bible view and in *My notes*.
- **Add to My Topical Verses in the verse menu (0.6.142).** Right-click a verse (on the phone, hold it) and choose **Add to My Topical Verses**. Your topics are listed A to Z; point at a topic (tap it on the phone) to see **Add here**, its subtopics (each with the same choices, as deep as they go) and **Add subtopic…**. **New topic…** is at the bottom. Your choice opens the note window already filled in with the topic, the subtopic and the verse, and you only write the explanation. **Add subtopic…** keeps the topic and puts the cursor in the Subtopic box, already inside the subtopic you chose. When you right-click a word, **Add “word” to My Topical Verses** does the same for a note on that word. If the verse already has a note with another topic, it opens that note with your choice put in, so you see it before you save.
- **Icon buttons in My Study (0.6.142).** The buttons in *Verse lists*, *Notes*, *Bookmarks* and *Reading* are now drawn icons instead of words, for example a ticket with a plus for a new list, a label for Rename, a bin for Delete, a bookmark with a plus for adding the current verse, and a calendar for the reading schedule. Point at an icon to see its name; on a phone, hold your finger on it for a moment and the name appears.
- **USFM and USFX Bibles bring their own book list (0.6.142).** The book picker and browser now follow the Bible itself: each book is found by its `\id` code, named with its own short name (`\toc2`, else `\h`), abbreviated with `\toc3`, and shown in the order the books have in the file. A book with a code Timotheos does not know (some LXX or Orthodox books) is kept under its own name instead of being dropped. *Options → Apocrypha placement → As in the Bible* is the new choice for this; any other placement still sorts the books its own way, and the Bible's own names stay. theWord and e-Sword Bibles have no such names inside and are unchanged. Search, cross-references and Parallel Bibles still match books by their code.
- **Apocrypha in the Old Testament for non-KJV Bibles (0.6.142).** A Bible that does not follow the KJV versification (an LXX/Rahlfs arrangement from The Bible Maker, or a SWORD module with another versification) lists its deuterocanonical books inside the Old Testament instead of a separate Apocrypha group. An Old Testament search covers them too.
- **"After Revelation" removed (0.6.142).** The Apocrypha placement *After Revelation* is gone; if you had it, Timotheos now uses *As in the Bible*. An Old Testament search always includes the Apocrypha.
- **My notes (0.6.142).** The Topic and Subtopic boxes take any words and characters, with no length limit. The note window has a new *Verse* section above the Explanation: it starts with the verse in the form *Wis 1:13 (AMB)* and its text, the Bible in brackets being the one you are reading. Type another reference there (one verse or a range such as Wis 1:13-15) or pick another Bible to bring in its text, or edit the text by hand; it is saved with the note, and *Refresh* brings back the verse as it reads now in that Bible. In the Bible text a note is only a ✎ mark (the note's text is no longer written out between the verses); click or tap the mark to read the whole note in a popup, with an Edit button. *Show → My notes* shows or hides the marks. The Topic and Subtopic boxes suggest only topics you already used that match what you type; a new word gets no list. The Verse section writes the book name in full (Wisdom of Solomon 1:13). In *My Topical Verses* each note shows its full citation, the reference with the Bible in brackets (tap it to open the verse) and the verse text. You can also put a note on a single word: right-click the word (on the phone, hold it) and choose *Note on “…”*. The word gets a dotted line and a small ✎, in the Bible where you made the note.
- **Pinch to zoom in more panels (0.6.142).** Two fingers on the text of Parallel Bibles, the Commentary and My notes now make the text bigger or smaller, as they already did in the Bible view and the Library. The size is remembered.
- **Topic lists are an outline (0.6.142).** In the Library, a dictionary or book whose topics have topics under them now shows them as an outline: a ▶ arrow before a topic that has more inside it (▼ when it is open), each level set further in, and the number of entries right under it in brackets, for example *Salvation [2]*. Click or tap the arrow to open or close that branch only; click or tap the name to open its page and its branch together. The topic you are reading is highlighted, and the branches above it open by themselves so you can see where it is. Timotheos remembers which branches you opened, separately for each module. Long titles are no longer cut off: the list scrolls sideways. A list with no topics inside topics (Strong's numbers, for example) stays a plain list with no arrows. On the computer, the Right and Left arrow keys open and close the branch of the highlighted topic.
- **Subtopics inside subtopics (0.6.142).** In the note window each Subtopic box has a list in front of it. Leave it on *Under the topic*, or choose *Inside: Grace* (any subtopic you used before under this topic, or typed in another box) to put the new subtopic inside it, as deep as you like: Topic, then Subtopic, then a Subtopic inside it, and so on, with your notes at each place. My Topical Verses shows them as an outline in the Library, each page shows the subtopics inside it with smaller headings, and *Export as a dictionary* keeps the nesting. *My notes → By topic* is now an outline too: tap a topic or subtopic to open or close it (it remembers what you opened); the filter opens everything that matches.
- **Compress works for book modules (0.6.142).** *Properties → File → Compress* on a book or dictionary (.gbk.twm, .dct.twm) now packs every topic, including topics stored in theWord's RichView format, which used to stop it with an error. The file gets smaller, a backup of the original is kept, and the book reads exactly as before, in Timotheos and in theWord.
- **Animated startup splash screen on the phone (0.6.142).** Opening Timotheos on Android now plays a 3.6-second startup animation matched to your active light or dark skin: an eagle swoops along a C-curve and transforms into a dove, hovers beneath *Timotheos* for three wingbeats, morphs into a sideways-open Bible silhouette, and finishes with curling smoke and rising dawn sunrays (Calligraphic Ink on Parchment with Solar Gold rays for light skins; Luminous Veil on Obsidian with Dawn Amber rays for dark skins). Tap anywhere to skip once the app is ready.

### New in 0.6.140

- **Fixed titlebar startup error (0.6.140).** Fixed a `ReferenceError` in `titlebar.js` during startup when wiring hover-leave menu dismissal.

### New in 0.6.139

- **Instant Import file picker, cleaner Bible view options & hover-leave popup menus (0.6.139).** Opening *Import modules* now launches the native file chooser directly without waiting on background worker queues or evaluating dozens of file-extension glob filters; removed the inline *Commentary links* and cross-reference *written out in the text* options; and updated all desktop popup menus to dismiss smoothly when you move the mouse away from them.

### New in 0.6.138

- **USFM & USFX first-line indent parity for indented paragraphs (0.6.138).** USFM `\pi`/`\pi1`-`\pi7`, `\pm`, and `\pmo` (and matching USFX tags) now emit `data-pf="1"` so indented quote paragraphs match theWord `<CM><PI1><PF>` first-line indentation, while `\mi` stays flush-left indented without first-line indent.

### New in 0.6.137

- **Instant single-pane Bible switching and warm module cache (0.6.137).** Switching a pane's Bible now re-renders only that pane instead of reloading every open view, runs navigation matrix updates asynchronously in the background only when the book/chapter list changes, and keeps up to 12 recently switched or preloaded Bibles warm in memory (with a 15-minute idle timeout) instead of immediately releasing transient loads.

### New in 0.6.136

- **Much faster Bible switching on tagged Bibles and large libraries (0.6.136).** Switching between Bibles on the same chapter no longer re-queries every commentary and cross-reference database or rewrites settings twice, skips interlinear gloss DOM scanning on non-Greek/Hebrew text, avoids redundant navigation tree rebuilds, and pauses background module preloading while a switch is in progress.

### New in 0.6.135

- **Faster USFM Bible loading and switching (0.6.135).** Large USFM 3.0 Bibles (especially Strong's, lemma, and morphology tagged modules) now parse verses lazily on demand with precompiled inline matchers and fast Strong's padding detection, making switching to and from USFM Bibles dramatically faster and lowering memory usage.

### New in 0.6.134

- **USFM & USFX paragraph, poetry & indentation parity with theWord (0.6.134).** USFM 3.0 and USFX Bibles now render paragraph breaks (`\p`), indented paragraphs (`\pi1`–`\pi3`, `\pm*`, `\mi`), tight no-gap breaks (`\m`), poetry and list indentation levels (`\q1`–`\q4`, `\li1`–`\li3`), mid-verse breaks, and section headings (`\s1`–`\s3`) identically to theWord (`.ont`/`.ot`/`.nt`) modules in both Single-View and Parallel-View.

### New in 0.6.133

- **LXX (Rahlfs) & The Bible Maker compatibility (0.6.133).** Added *Septuagint order (LXX Rahlfs)* under *Options → Modules → Place the Apocrypha* (with *1–4 Kingdoms*, *1–2 Paralipomenon*, and *1–2 Esdras*), Chapter 0 (*Sirach Prologue*, *Lamentations 0:1*) and lettered verses (such as `3 Kgdms 2:35a`) across USFM/USFX/e-Sword/MySword modules and `.order` files, auto-detection of The Bible Maker book numbers (67–87), and filtering of The Bible Maker app installers in *Download modules*.
- **Paragraph formatting per theWord rules (0.6.133).** Multi-verse indented passages (`<PI1>`–`<PI7>`) now stay together as one continuous indented block across verses without extra line breaks, trailing paragraph and indent tags at the end of a verse carry into the next verse, leading breaks no longer leave the verse number on the previous paragraph, `<CL>` line breaks keep the paragraph's left margin without double-indenting, first-line and left indent steps match theWord proportions, and right-to-left Bibles align and indent from the right.
- **Compact chapter footer & navigation links (0.6.133).** Removed the extra empty space below the last verse in desktop Bible views and added centered **<Previous Chapter** and **Next Chapter>** links at the end of each chapter.

### New in 0.6.55 – 0.6.131

- **Parallel Bibles: step buttons (0.6.132).** Beside the verse (Exodus 25:2 ▾) are the same buttons as in a Bible view: previous book, previous chapter, back, previous verse, next verse, forward, next chapter, next book and the recent-passages list. With *Follow* on they move the Bible views too; with Follow off they move only the Parallel Bibles panel, which keeps its own history. In a narrow panel the bar goes onto a second line.

- **Parallel Bibles: change and move columns (0.6.132).** Each column title has a small drop-down to choose another Bible for that column, and ◀ ▶ arrows (shown while the mouse is over the title) to move it one place. *⋯ → Auto save changes to the set* keeps every change in the set (the group name at the top left); with Auto save off the change is only for now, and a Save icon appears next to the set name to keep it. You can also drag a Bible's label (the column title, or the name before each verse in Stacked) onto another label to move it there; a line shows where it will land (Esc cancels).

- **Parallel Bibles: its own Show switches (0.6.132).** Under **⋯** in Parallel Bibles: Words of Jesus in red, Headings, Added words in italics, Verse numbers, Translator's notes and cross-references (point at a mark to read it), and Strong's and Morph. They belong to Parallel Bibles alone; the Bible views keep their own.

- **Tidier panel captions and side buttons (0.6.132).** A panel's caption shows only **⋯** and **×**; fonts and colours, A−/A+, Float, Maximize and Pop out are under ⋯. When a Bible view is too short for all its side buttons, a double arrow at the foot lists the ones that do not fit (no scroll bar). An empty space never lies over a panel any more.

- **Pop out a panel into its own window (0.6.132).** The new Pop out button on a panel's caption moves it into a real window you can put anywhere on the screen or on another monitor. Timotheos opens these windows again at the next start.

- **Floating windows stay put (0.6.132).** A floating panel moves by its caption at any time, can go partly past the window's edges and never docks while you drag it (use its Dock button). The place it left stays empty, so no other panel grows or shrinks, and Dock puts it back there.

- **Library groups (0.6.132).** The module list at the top of the Library is replaced by group tiles: click a tile to choose one of its modules. Make your own groups in *⋯ → Manage groups…* (phone: *Groups…*). The Library tools are now in the **⋯** menu, and the topic list always stays on the left.

- **Several downloads at once, popups that fit, one reading background (0.6.132).** In *Download modules* you can start many downloads together; each row has its own progress and Stop. Verse-link and footnote popups now fit their verse (and the window) and close quickly when the mouse leaves the link; word popups keep the size you gave them. Commentary, Library, Bible Search and Parallel Bibles use the Bible views' text background.

- **Find in this Bible (0.6.132).** Right-click a word → *Find “word” in this Bible* runs Bible Search in only that Bible (on the phone, in the first open Bible). Stacked Parallel Bibles show a small superscript verse number before each Bible's text, like Columns. Bible Search, Parallel Bibles and the Library now read on the same text background as a Bible view.

- **Click to look up, only with a Library open (0.6.131).** While a Library panel is open, a left click on a word, a Strong's word, a footnote or a cross-reference mark looks it up there. With no Library panel open, a click does nothing (right-click → Look up still asks where to put one). The right-click menu now says *Find “word” in Bible Search*, because it searches the Bible chosen in the Bible Search panel, not the Bible you clicked in.
- **Slimmer Parallel Bibles (0.6.131).** The panel has one slim bar: the set, the verse picker, **Columns / Stacked** and a **⋯** button. **Differences**, **Follow** and the text tools (font, colours, highlighter, alignment, line spacing) are now under **⋯**. Columns are named by the Bible's short name (hold the mouse on it for the full name), the verse number is a small superscript at the top left of each Bible's text (there is no verse column any more), and the current verse has a light tint.
- **Simpler panels (0.6.131). Edit Layout** now turns off by itself when you close the *Layout & Panels* window. Panels can be moved by their title bar only while Edit Layout is on, and the drag grip shows only then, the book lists no longer show how many chapters each book has, and the phone app no longer has the Clipboard monitor.
- **Add Panel / Split Space (0.6.131).** A closed panel leaves an empty space with two links: **Add Panel** (pick any panel to fill it) and **Split Space** (divide it; hidden when too small).
- **Sturdier downloads (0.6.131).** When a download of an update or a module stalls or fails, Timotheos tries again by itself with the computer's own downloader (curl, part of Linux and Windows 10/11). An update is still checked against GitHub's fingerprint before it is installed.
- **Look up by right-click; one panel per space (0.6.131).** A click in the Bible text no longer opens the Library: right-click a word → *Look up* (on a Strong's word with its Strong's entries; on a footnote or cross-reference mark: *Show … in the Library*). *Options → Click a word to look it up in the Library* (off at first) brings the click back. Panels are never tabs any more: each has its own space, and old tab groups are split apart. When a closed panel is needed, Timotheos asks first and shows a map of the window, suggesting to split the panel you are using; you choose the place and press **Add panel**. The *Compact* layout (all tabs) is gone.
- **Real-time Ang Malayang Biblia updates (0.6.131).** Updated the bundled *Ang Malayang Biblia* to the latest 2026.1 edition, and Timotheos now checks for live translation updates published from *Dark-Skinned iBiblia* on startup (both PC and Android) and updates your installed AMB Bible quietly in-place.
- **Closing a panel; today's builds (0.6.130).** Closing a panel (also a Bible view) never makes another panel grow, whether *Edit Layout* is on or off: its place stays an empty space, ready for another panel. A new version number is now released once a day at 12 am Manila time; the fixes of the day come at once as **builds** of the same version, offered by *Check for updates* and the start-up card. See *Updates*.
- **Tidier menus (0.6.129).** *Edit Layout* and *Reset Layout* are no longer separate View menu items: both are in the *View → Layout & Panels…* window, under *Arranging* (also in the popped-out window). Items of one kind in the *File* menu sit together in a submenu (▸): *Modules ▸* (New User Module, Import, Download, Where to Get Them, Add Folder, Show Imported Folder, Rescan), *My Study ▸* (Export Topics, Back Up, Restore) and *Print ▸* (This Window, Library Topic). Keyboard: → opens a submenu, ← goes back. The shortcuts are unchanged.
- **Parallel Bibles bar and icons (0.6.128).** The bar is one row with the Bible view's verse picker (no + Bible and no ‹ › arrows); the icons of a Bible view sit beside the text, with text alignment and line spacing. At start-up the panel shows its last text at once while the Bibles are read.
- **Faster start, F9, fewer chips (0.6.127).** The chapter you were reading shows at once when Timotheos starts (the freshly read text replaces it a moment later), and the other Bibles and library modules are read only after the text is on screen. *Copy verses* is now <kbd>F9</kbd> (was F5). Parallel Bibles no longer has the row of Bible chips: click a column title for the ★ Bible, and use + Bible for the order.
- **Parallel Bibles menu; old phone Parallel removed (0.6.126).** Right-clicking a verse in Parallel Bibles gives the same menu as in a Bible view. On the phone, the old two-Bible *Parallel* (one above the other) is gone from every screen; *Parallel* now opens Parallel Bibles.
- **Edit Layout (0.6.125).** *Detach adjacent edges* is now called **Edit Layout**. The undo / redo arrows moved into the *Layout & Panels* window and work only while it is open (up to 10 steps). Each block of empty places has its own **Change grid…**, which changes only that block, at once, with a live preview.
- **Split an empty space (0.6.124).** In Edit Layout mode an empty space has a **Split…** button that opens the grid picker and divides that space into empty places, as many as fit (up to 6 × 3). *Design your layout* also goes up to 6 × 3. See *Moving and arranging panels*.
- **Translation Accuracy Rating removed (0.6.123).** The TAR tool added in 0.6.121 is taken out again: the TAR button of Parallel Bibles, its View menu item, AI settings and the grades shown in the panel.
- **Closing panels in Edit Layout mode, undo and redo (0.6.122).** In Edit Layout mode a closed panel (also a Bible view) leaves an empty space and the other panels stay where they are. The **undo / redo arrows** beside the Help menu (<kbd>Ctrl+Alt+Z</kbd> / <kbd>Ctrl+Alt+Y</kbd>) undo and redo layout changes. See *Moving and arranging panels*.
- **Parallel Bibles panel (0.6.120).** A new panel in *View → Layout & Panels* (renamed from *Panels*) shows up to 8 Bibles verse by verse from saved parallel sets, in columns or stacked, with differences against a ★ Bible and Strong's words lit up across all Bibles. The first time, it asks you to set up a set. See *Parallel Bibles*.
- **eBible.org USFM rendering fix (0.6.119).** Fixed USFM 3.0 Bible rendering (such as eBible.org's *World English Bible Updated*) when nested word tags (`\+w ... \+w*`) appear inside Words of Jesus (`\wj`), book titles (`\bk`), or `\qs` so Strong's attributes no longer appear in the verse text; also prevented `//` line-break parsing from breaking `tw://` cross-reference links and cleanly formatted nested footnote tags.
- **PC config sync, Study Desk pill theme & Download modules fixes (0.6.118).** Fixed *Multi-Device PC Config Sync* failing with `os.hostname is not a function` by implementing `os.hostname()` in the Tauri host shim with a safe fallback; updated the *Study Desk* floating verse action pill to follow the active light or dark theme's colours; and fixed *Download modules* so **Check for updates** handles GitHub headers/ETag caching and rate limits reliably, **Add a repository…** accepts GitHub repository URLs directly, duplicate module rows are removed, and right-side horizontal clipping is eliminated.
- **Hover verse popups on Bible footnote links (0.6.117).** Resting the mouse over a Scripture link inside a Bible view's **Footnotes** section (such as OT references like *Isa. 40:3 (LXX)* in *amb+.nt*) now shows the verse preview popup on hover and automatically resolves OT/NT/Deuterocanon verses from an installed Bible that contains the book.
- **Safer empty-space panel dragging & tighter PC Bible view margins (0.6.116).** Fixed an issue in **Edit Layout** mode where releasing a dragged panel outside a highlighted empty space (or over the Panels dialog) could detach a Bible panel into a floating window and leave an empty space behind, and ensured hidden Bible views are cleanly restored when dragged back into an empty space. Also reduced desktop Bible view horizontal margins by three-quarters (24 px to 6 px in paragraph view; 14 px to 4 px in verse-by-verse view) for wider text.
- **Balanced main ribbon height (0.6.115).** Increased the desktop title/menu ribbon height by half (to 30 px on standard skins and 33 px on Firefox banner themes) with proportionally sized logo and menu spacing.
- **Half-height main ribbon & Skins under View menu (0.6.114).** Reduced the main desktop title/menu ribbon height by half (to 20 px on standard skins and 22 px on Firefox themes) with scaled icon and menu spacing, and added **Skins…** directly under the **View** main menu.
- **Fixed View menu when Edit Layout is active & slimmer panel captions (0.6.113).** Fixed a bug where enabling **Edit Layout** prevented the **View** main menu from opening (including after closing the popped-out Panels & Layouts window), and reduced desktop panel caption bar height by a quarter (from 31 px to 23 px) for more reading space.
- **Slimmer top ribbon, View menu controls & themed template input fields (0.6.112).** Removed the top-right ribbon buttons (*Import*, *Edit Layout*, *Panels*, *Skin*, *Options*) on desktop, cut the top ribbon height in half, and moved **Panels** and **Edit Layout** (with a live checkmark) into the **View** main menu. Also fixed the text and background colours inside Copy Verses **Templates** field boxes (and other untyped inputs) so they always follow the active skin theme.
- **Alphabetical Bible list in Bible view dropdown (0.6.111).** The *Bible of this view* dropdown menu now sorts your installed Bibles alphabetically (case-insensitive) by abbreviation and title for quicker selection.
- **Updated default settings template for new desktop Bible views (0.6.110).** Every new Bible view opened on PC now starts with Strong's & Morph off, Words of Jesus on, Translator's Notes on, Headings on, Verse numbers on, Left alignment, 1.25 line spacing, Lemmas off, Intralinear View off, Added words in italics on, Cross-references on (inline written-out off), Commentary links off, and Show the module's tags off.
- **Cleaner Download modules list & encrypted file filtering (0.6.109).** Removed the **theWord Official** repository from *Download modules* (keeping **SalitaNgDiyos Official**, **WordModules.com (theWord)**, **eBible.org**, and custom repositories) and filtered out encrypted or locked module files (such as `.ontx`, `.otx`, `.ntx`, and encrypted/locked catalog entries) across all repositories so only usable unencrypted modules are shown.
- **Multi-monitor Panels window & interactive Layout Designer (0.6.108).** The **Panels & Layouts** dialog now includes a pop-out window button so you can drag it anywhere on your screen or onto a second monitor. You can also close all panels (including the last Bible view, or via *Close all panels*) to reveal a centered **Design your layout** button with a Word-style animated 4×3 grid picker; confirming displays adjustable dotted blueprint lines where you can resize edges and drag panels in until every slot is filled.
- **theWord Official & WordModules.com repositories in Download modules (0.6.107).** Added **theWord Official** and **WordModules.com (theWord)** to the *Download modules* repository list, along with full support for theWord `.xml` repositories (filtering out paid items and `.exe` installers so every listed module downloads and imports directly).
- **Build fix for 0.6.103–0.6.105 release (0.6.106).** Fixed Rust compiler type inference in the IPv4/DoH network helper and restored the Android mobile entry-point attribute so Linux, Windows, and Android builds compile cleanly.
- **No accidental text selection while resizing panels (0.6.105).** Dragging panel dividers or corners on PC now disables text selection across all panels during the resize so Bible and commentary text never gets highlighted accidentally.
- **Android & VPN IPv4 network fix (0.6.104).** Fixed *Download modules* and *Check for updates* failing with `Network is unreachable (os error 101)` on Android phones and VPNs when system DNS returns IPv6 addresses without an IPv6 route; Timotheos now prefers IPv4 addresses first and falls back to DNS-over-HTTPS IPv4 resolution automatically.
- **Multi-device PC Config Sync (0.6.103).** Added *Options → Sync (PC)* to synchronize panel layouts, saved layouts, themes, fonts, colours, Bible View preferences, shortcuts, and all other portable settings across PCs via **Google Drive (Gmail)**, **Dropbox**, or **Microsoft OneDrive** (supporting both instant auto-detected cloud-synced folders and direct OAuth 2.0 browser account sign-in, with automatic startup and background sync).
- **Desktop Bible View header swap & new-view defaults (0.6.102).** On desktop, switched the Translation Name to the top panel caption bar and moved the Verse Picker together with the Bible navigation tools into the header bar directly below it. Every new desktop Bible View now defaults to Strong's & Morph off, Words of Jesus on, Translator's Notes on, Headings on, Verse numbers on, Left alignment, 1.35 line spacing, Lemmas off, and Intralinear View off.
- **Cleaned up Download modules repository list (0.6.101).** Removed the redundant legacy *Timotheos* catalog entry from *Download modules* so only **SalitaNgDiyos Official**, **eBible.org**, and any custom repositories you add appear.
- **SalitaNgDiyos Official repository & module update alerts on Android phone (0.6.100).** Enabled automatic **SalitaNgDiyos Official** module update notifications on Android phones as well as PC, and updated GitHub Actions so changes to *Download modules* build both PC and Android releases.
- **SalitaNgDiyos Official module repository, module update alerts & flush PC panels (0.6.99).** *Download modules* on PC now includes **SalitaNgDiyos Official** as the default repository combining all module releases published under the SalitaNgDiyos GitHub account, with automatic update detection and a choice to download or skip updates whenever newer versions of installed modules are published. Adjacent docked panels on PC now sit flush with zero gaps between them, and GitHub Actions skips Android builds for PC-only changes (and skips PC builds for Android-only changes).
- **Locate folder opens default file manager (0.6.98).** Clicking **Locate folder** in *Options → Modules* (or *Show Imported Modules Folder*) now opens your system's default file manager directly and highlights the module file (using Freedesktop `FileManager1` on Linux, Explorer on Windows, and Finder on macOS) instead of launching Disk Usage Analyzer (`baobab`). Also kept the **Delete file…** button on a single line.
- **Persistent Panels dialog & live empty-space updates (0.6.97).** Clicking **Panels** now opens a persistent, draggable floating dialog with an **×** close button that stays open until you close it, so you can resize panels and perform multiple click-hold-drag placements in a row without reopening the dialog. The no-space warning now disappears immediately as soon as you open an empty space (at least 1″ × 1″), unlocking all draggable panel kinds live.
- **Locate folder button & permanent module deletion fix (0.6.96).** In *Options → Modules* on desktop, every module row now includes a **Locate folder** button that opens the folder where the module file lives. **Delete file…** now removes the module file, any `.timotheos-link` or `.order` companion files, and marks its source archive as deleted, and **Rescan** no longer re-unpacks or restores modules you deleted from Timotheos's modules folder.
- **Click-hold-drag Panels menu & green empty-space highlighting (0.6.95).** The *Panels* menu now lists only draggable panel kinds (removing the list of already open Bible views) and uses click-hold-drag while keeping the menu on top. Available empty spaces at least 1″ × 1″ highlight with a green border (replacing the 4×3 snap grid flash), and a clear notice appears when no space is available yet (guiding you to enable *Edit Layout* and resize panels). Dragging a panel no longer splits empty spaces or moves other panels by themselves; only the dropped panel adjusts to fit its new space.
- **OT & NT footnote verse links on phone & desktop (0.6.94).** Tapping a named OT/NT verse link inside a footnote (such as `tw://bible.lxxe?id=...` or `tw://bible.akjvpce?id=...` in *AMB*) now always closes the footnote sheet on phone, honours your *Options → Modules → Verse links* preference first (falling back to the named module or any installed Bible that contains the book), and automatically switches away from an NT-only Bible so the target OT/NT verse opens cleanly.
- **USFM folders & ZIPs as one Bible with a common title (0.6.93).** Per-book USFM folders (including folders added directly under *Options → Modules → Module folders*) and USFM ZIP archives are now grouped as a single Bible module (OT, Deuterocanon, or NT) instead of individual book files, automatically displaying the common title shared in their `\id` headers (or the folder/ZIP name).
- **Deuterocanonical footnote links on phone & desktop (0.6.92).** Tapping a Deuterocanonical footnote link (including legacy `tw://bk.DeuteroKJV` references and chained references such as *Sirach 7:32, 29:11-13*) now switches directly to your installed e-Sword (`.bblx`/`.bbli`) or USFM Deuterocanon Bible module (honouring your *Deuterocanon / Apocrypha* verse-link order in *Options → Modules*) and closes the footnote sheet automatically.
- **Desktop Bible panel title (0.6.91).** Each desktop Bible view panel now shows the module's full title (instead of its filename or short abbreviation) on its top-left Bible label, with clean ellipsis truncation on narrow panels and custom rename support.
- **Phone UI cleanup (0.6.90).** Removed desktop mouse and keyboard instructions from the phone interface, including the mouse-wheel / Page Up / Page Down hint in Copy Verses, keyboard shortcut badges, right-click and Esc hints in the highlighter pen, bookmark shortcut text, and PC panel-dragging and module-folder instructions in Options.
- **Phone tight line-height highlight fix & desktop verse-link popup dictionary disable (0.6.89).** Fixed verse and text highlights on the phone app so wrapped lines at *Tight* line height no longer clip the bottom descenders of the line above (covering active verse colour, selected/read-aloud verses, and all highlighter pen colours without painting behind custom underlines). On desktop, hovering or clicking words inside a verse-link preview popup no longer opens a dictionary popup.
- **Phone startup splash & post-update freeze fix (0.6.88).** Removed the white flash/titlebar screen on Android startup so only the dark Timotheos splash screen appears from frame 0, and fixed a post-update startup freeze where the splash timed out onto an empty white screen (it now waits for initialization to complete and auto-recovers if a fresh post-update WebView stalls).
- **Phone Bible view tap behaviour (0.6.87).** Disabled tap-to-look-up word popups in the Bible view across all phone screens (Quiet Reader, Clear Tabs, Study Desk, and Classic) so tapping the text selects the verse or toggles controls without interrupting reading; word lookup remains available from the long-press verse menu.
- **Permanent module file deletion & parallel popup Bible ordering (0.6.86).** In *Options → Modules*, **Delete file…** now permanently deletes the module file (or per-book USFM folder) directly from your hard drive instead of relying on the system Trash, and each verse-link group (Old Testament, New Testament, Deuterocanon / Apocrypha) pins ticked Bibles at the top with **↑ / ↓** buttons so you can arrange their exact popup order.
- **Stacked multi-Bible verse popups (0.6.85).** Multi-Bible verse hover popups now stack each Bible one above another with its short name header and a divider, preventing horizontal clipping when two or more Bibles are shown.
- **Parallel multi-Bible verse popups for Deuterocanon, OT and NT (0.6.84).** *Options → Modules → Verse links (popups and previews)* now lets you tick multiple Bibles for **Old Testament**, **New Testament**, and a new **Deuterocanon / Apocrypha** group (showing only Bibles that contain Deuterocanon books). When two or more Bibles are ticked, hovering a verse link in books, dictionaries, commentaries or cross-references—including legacy theWord Deuterocanon book links such as `DeuteroKJV`—opens a side-by-side parallel popup with those Bibles.
- **Fix freeze while dragging panels (0.6.83).** Prevented panel dragging from freezing or leaving the drop overlay stuck on Linux/WebKitGTK when pointer events are cancelled or mouse-up occurs outside a target; cached drag target previews to eliminate per-pixel lag, and added <kbd>Escape</kbd> to cancel a drag cleanly.
- **Panel layout arranging, Edit Layout, fixed 4×3 snap grid & real layout thumbnails (0.6.82).** Added a **Edit Layout** toggle in the toolbar, *Panels* menu, and *Options → Layout & toolbar* so you can pull any panel edge inward without stretching its neighbour and keep emptied spots open while arranging. Dragging a panel now shows smart drop zones on every empty space you created plus *Left / Right / Top / Bottom / Tab* zones on panels and outer window edges (with an optional fixed **4×3 snap grid** toggle that accurately fills empty or partial cells and splits spanning panels). Both *Options → Layout & toolbar* and the *Panels* menu now draw an actual miniature SVG thumbnail for every preset and saved layout instead of a generic icon.
- **Archives in Module Folders on Rescan (0.6.81).** Clicking *Options → Modules → Rescan* (or adding a folder) now immediately checks archives inside your Module Folders and re-unpacks any archive whose unpacked module file is missing, without re-unpacking non-module backup archives. Removing a Module Folder clears its remembered archive list so re-adding the folder unpacks its archives again, failed unpacks are retried automatically instead of marked as seen, and an open *Options → Modules* list updates titles as modules are scanned.
- **Module folder links and sub-folders (0.6.80).** Linked sub-folders now also follow Windows Explorer shortcuts (`.lnk`) and relative `.timotheos-link` folders, enforce the `-` and `.` skip rule consistently on all linked folders, find archives inside linked sub-folders, ignore broken file links, raise the sub-folder depth safety limit to 256 levels, and group per-book USFM sub-folders saved with a UTF-8 BOM as one Bible.
- **Phone screen & import progress (0.6.79).** In the phone app's *Quiet Reader* screen, removed the floating bottom pill bar (shown only as a player while *Read aloud* is active) and kept the top-right settings menu button visible and tappable. During imports, the progress box now appears immediately after choosing files and tracks live reading, unpacking, checking and scanning progress.
- **Active verse colour & paragraph indents (0.6.78).** Fixed the phone app's *Active verse colour* picker so chosen colours override the screen default, and fixed `<PI?>` paragraph indent tags in Bible View so wrapped lines stay indented as a block alongside all three *Margins* levels (*Narrow*, *Normal*, *Wide*).
- **Large ZIP archives on phone and desktop (0.6.77).** Importing a large `.zip` or `.twzip` module archive (such as the 243 MB uncompressed *GBL-EPV* Greek Bible Lexicon) now streams directly to disk instead of unpacking the whole file into WebView memory, preventing crashes on Android phones and computers.
- **Full sub-folders support in Module Folders (0.6.76).** Module folders are now searched through every level of sub-folders (including linked sub-folders), while still skipping sub-folders whose name starts with `-` or `.` (a folder meant to be ignored). Archives placed inside sub-folders are unpacked automatically at start and when you add a folder or click *Rescan*. When a sub-folder holds separate single-file USFM Bibles, each one stays a separate Bible; when a sub-folder holds per-book USFM files of one Bible, they are grouped as one Bible while any deeper sub-folders inside it are still searched.
- **Verse links (0.6.75).** A dictionary or book whose links show the text **[vref]** (some exporters write that word instead of the reference) now shows the real reference, such as *Exod 4:14*, and the link still opens the verse. And *Module properties → Verse links* turns references written as plain text (John 3:16, Exo 4:14; 5:1, 1 Cor 13:4-7, Juan 3:16 …) into real theWord links in a theWord book, dictionary or commentary. See *Create verse links* under Module properties.
- **USFM Strong's G13970 (0.6.74).** A USFM file with ordinary 4-digit Strong's numbers and extended 5-digit ones (such as G13970) that all end in 0 lost the last digit and opened the wrong entry. A file with any Greek number shorter than 5 digits is now never treated as unfoldingWord-padded.
- **USFM Strong's numbers with 5 digits (0.6.73).** A number such as `G13970` in a USFM Bible was shown as `G1397`, because Timotheos took every 5-digit number ending in 0 for an unfoldingWord number with a 0 added. Now that is assumed only when all the 5-digit numbers in the file end in 0, and never for a file made by iBiblia 1.1.0.067 or later, which says so in each book.
- **Copy verses: empty "Each verse" copies no verse (0.6.72).** With *Custom…* and the *Each verse* field empty, the preview and the rich-text copy used to show the verse anyway. Now the verse text appears only where the template has `%T`.
- **e-Sword interlinear fixed for real (0.6.71).** Tested on the real LXX Brenton+ file: in Intralinear View each English gloss now sits in its word's column, level with the Strong's numbers and codes.
- **e-Sword interlinears in Intralinear View (0.6.70).** In an e-Sword interlinear whose English words are small raised runs, the English now joins the word's column (level with the Strong's numbers and codes) instead of floating between the columns.
- **Interlinear glosses (0.6.69).** In a Greek or Hebrew Bible that has the English after each word (an interlinear), the English is now shown small, raised and in its own colour. In *Intralinear View* (<kbd>Alt+I</kbd>) the gloss is a line of each word's column, level with the Strong's numbers and codes. Tick or untick *English gloss* under *Intralinear lines* in the view menu.
- **MySword files without .bbl in the name (0.6.68).** A file such as `LXXBrenton+mysword-interlinear.mybible` was refused as "personal notes". Timotheos now looks inside it and reads it as a Bible, commentary, dictionary or book. See *MySword modules*.
- **Your own order of books, chapters and verses (0.6.67).** A module that comes with an `.order` file (made by iBiblia 1.1.0.053 or later) shows the Bible books, chapters and verses in that arrangement in the Bible view and in the book and chapter lists. Import the `.order` file together with the module, or alone to add it to a module you already have. See *Modules*, *Rearranged Bibles*.
- **Import documents (0.6.66).** Word (`.docx`), LibreOffice (`.odt`), `.rtf` and plain `.txt` files can now be imported. Timotheos asks each time what the document should become: a **Library book**, a **Bible text**, or **notes in My Study**. See *Importing documents*.
- **SWORD commentaries, dictionaries and books (0.6.65).** The same CrossWire packages now also bring **commentaries**, **dictionaries and lexicons** (including Strong's Greek and Hebrew) and **general books**. They appear in the Library next to your other modules. Import them like the Bibles; see [Modules], *SWORD modules*.
- **SWORD Bibles (0.6.64).** Bibles from The SWORD Project (CrossWire) open in Timotheos: import the *Raw ZIP* package you download from crosswire.org, with Strong's numbers, morphology, footnotes, cross-references and the words of Jesus. Locked modules are skipped with a message. See [Modules], *SWORD modules*.
- **Morphology in e-Sword Bibles (0.6.63).** Bibles in the older e-Sword format (`.bblx`) that write the Strong's number and the morphology code after each word (for example the Septuagint deuterocanonical books, Tobit) now show the morphology: the **M** switch, the word pop-up and the Intralinear View recognise the codes, including Packard codes such as `N2-NSF` and `RA-GSM`.
- **Archives and compressed files (0.6.62).** `.7z`, `.rar`, `.tar`, `.tar.gz`/`.tgz`, `.tar.bz2`, `.tar.xz`, `.tar.zst` and single `.gz`, `.bz2`, `.xz`, `.zst` files open in Import (and by drag and drop), with a password box for protected ones, archives in your modules folders unpack at start, and a compressed study backup can be restored. See [Modules], *Archives and compressed files*.

- **Drag the text to scroll it (0.6.58, hand buttons 0.6.59).** Every text panel has its own **hand button**. It is off at first, so dragging selects text as usual.

  1. **Bible view:** the hand is in the left icon bar of the view, under the sync (chain) button.
  2. **Commentary and Library:** the hand is the last button at the far right of the panel's toolbar (in Library, the row with the back and forward arrows and the print and info buttons).
  3. **Bible search, Book search and My Study** have no toolbar, so they have a check box in *Options → Layout & toolbar*: *Drag to scroll: Bible search results*, *… Book search results* and *… My Study*.
  4. Click the hand (or tick the box): it lights up and the pointer over that panel's text becomes an open hand.
  5. Hold the left mouse button on the text and drag up or down (or sideways when the text is wider than the panel): the text follows your hand.
  6. Click the hand again to turn it off.

  - Each panel (and each Bible view) has its own hand, and each one remembers if it is on when you close Timotheos.
  - While a hand is on, hold <kbd>Shift</kbd> and drag to **select text** (to copy it). A plain click, a double-click on a word and a click on a link or button work as before.
  - The **middle mouse button** drags the text in every panel, even when its hand is off.
  - Dragging does not select a verse or follow a link; the click that ends a drag is ignored.
  - The Bible tree and the Options pages have no hand button.

- **Word pop-ups per Bible view (0.6.60).** Each Bible view has a **word pop-up button** (the Greek capital Ω with the Hebrew letter א) in its left icon bar, under the hand. It controls the pop-up that shows the morphology and the dictionary entry of a tagged word (a word with a Strong's number or a morphology code).

  1. **At first it is off.** Point at a word and nothing opens by itself.
  2. To see the pop-up once, **hold <kbd>Shift</kbd> and point at the word**. If the mouse is already resting on the word, press <kbd>Shift</kbd> and the pop-up opens.
  3. To have the pop-up open by itself in that view, click the button: it lights up. Click it again to turn it off.

  - Each view has its own button, and each remembers its setting when you close Timotheos.
  - The button's tooltip (rest the mouse on it) says whether it is on or off and how Shift works.
  - It controls only these word pop-ups. Footnote and cross-reference pop-ups and the verse-link previews open as before.

- **A click anywhere in a verse selects it (0.6.58).** Not only the words and the verse number: the blank space after a verse, the end of a short line and the gaps between lines choose the nearest verse of the same paragraph. Links, buttons and the next-chapter bar keep their own clicks.
- **Linux: sharp text while scrolling (0.6.57).** Text no longer turns blurry when you scroll a dictionary entry, a Bible view or a side panel. Timotheos now starts the Linux web engine with software compositing. To get the old way back, start it with `WEBKIT_DISABLE_COMPOSITING_MODE=0 timotheos`.
- **Firefox themes (0.6.56) and the guide (0.6.55).** See [Skins and Options].

### New in 0.6.41 – 0.6.54

These are the changes since 0.6.40, with the steps to use them.

- **Previous and next chapter buttons (0.6.47).** In the header of every Bible view, next to the previous/next book buttons, there are now *Previous chapter* and *Next chapter* buttons. Click one to move that view one chapter back or forward. At the first chapter of a book it goes to the last chapter of the book before it.
- **Book lists follow the Bible (0.6.47, 0.6.48).** If the active Bible is a New Testament only module, the Old Testament books no longer appear in the Bible tree, the book picker or when stepping between books; chapters follow the module too. Switch to a full Bible and they come back. Click the book name in a view's header (for example *Philippians 1:1*) to open the Book / Chapter / Verse picker.
- **Notes with Topic, Subtopics and Explanation, and My Topical Verses (0.6.51 – 0.6.53).** See [Study] for the steps.
- **Linux updates install and restart by themselves (0.6.54).** In *Help → Check for Updates…* click *Download and install*.

  - **.deb install:** Timotheos asks for your password in the system's own window, installs the new version and restarts. If you cancel the password window, nothing is changed.
  - **AppImage:** Timotheos replaces its own file and restarts. No password is needed.
  - If the system has no `pkexec` or `apt-get`, the folder with the downloaded file opens and you install it yourself (`sudo apt install ./Timotheos_….deb`).
  - This begins with the version after you have installed 0.6.54 by hand once.

- **Copy verses (0.6.45, 0.6.46).** In *Templates → Between verses*, `%v` (also `%c` and `%b`) now gives the verse that follows the separator, so ` %v` puts the verse number between the verses. The numbers are superscript in the preview and in a formatted copy; a plain-text paste cannot show superscript, so there they stay ordinary digits. On the phone the splitter between the settings and the preview is now a neutral line and handle.
- **Dictionary topic lists are alphabetical (0.6.44).** Capitals, accents and a leading apostrophe or hyphen are ignored when ordering, so *'Em* is under E. Strong's and other numbered lists keep the module's own order.
- **Typing in a dictionary's Filter box (0.6.50)** narrows an e-Sword dictionary (such as Webster's 1913) as you type; before, it did nothing.
- **MySword modules (0.6.41, 0.6.42).** See [Modules].
- **Phone:** background reading aloud (0.6.43) and the Next chapter card after the footnotes (0.6.49). See the phone guide.

### Firefox themes (added earlier, now in the guide)

- **Skin → Import themes from my Firefox…** copies your installed Firefox themes as skins. See [Options], *Importing a Firefox theme as a skin*.

### New in 0.6.40

- The bundled **Ang Malayang Biblia** is updated again (heading at Mateo 1:1, Mateo 1:17 corrected). Import or download it again to get it.

### New in 0.6.39

- The Bible that comes with Timotheos, **Ang Malayang Biblia**, is the new edition (ambv.1.1.0.7). An AMB you already have stays as it is: import or download it again to get the new one.

### New in 0.6.38

- **Import:** a window shows the progress while modules are imported, then the report in the same window. **Hide** puts it away while the import goes on.

### New in 0.6.37

- The book browser of a Bible view lists the book names of that view's own Bible.

### New in 0.6.36

- Downloads no longer fail with “Dns Failed” until Timotheos is restarted: when the phone cannot look up the site, Timotheos tries again and then asks a public DNS service (Cloudflare 1.1.1.1, then Google 8.8.8.8). Only the site's name is sent there.

### New in 0.6.35

- Each Bible view shows the book names in its own Bible's language (Tagalog or English); the chapter heading and book list follow the view you clicked last. The program language no longer decides the book names.

### New in 0.6.34

- With **Filipino** as the program language, every Bible shows Tagalog book names and testament names, and the book list groups are in Tagalog.

### New in 0.6.33

- Book names follow the Bible you are reading, even when an English Bible is open in another view.
- A Tagalog Bible shows **Bagong Testamento** and **Lumang Testamento**.

### New in 0.6.32

- A Bible whose language is `flo` (Filipino/Tagalog) shows Tagalog book names.

### New in 0.6.31

- **Library:** saving module details no longer shows "Could not save" when the file itself was saved.

### New in 0.6.30

- **Phone:** the large empty gap under the next-chapter card at the bottom of the Bible view is gone.

### New in 0.6.29

- **Library:** sub-topics are shown under their entry. In *Bible Greek Definitions* each Greek word lists its **G-numbers** beneath it. Long lists still come 500 entries at a time (*Show next 500*), and each entry brings its sub-topics with it.

### New in 0.6.28

- **New version at start-up:** when Timotheos starts it looks quietly for a newer version. If there is one, a card tells you what is new and offers **Download and install** or **Ignore** (Ignore: that version is not offered again; a newer one is). Nothing shows when there is nothing new or there is no connection. You can turn this off with *Look for a new version when Timotheos starts* in the *Check for updates* window.
- **Phone: next chapter.** At the end of every chapter there is a card to go on to the next chapter (with its first words), with the chapter before it and **All chapters** beneath.

### New in 0.6.27

- A **Tagalog Bible** shows **Tagalog book names** (Juan, Mga Awit, Pahayag, ...). An English Bible keeps the English names.

### New in 0.6.26

- **Library:** a big dictionary lists **all** its entries, in the module's own order (before, only the first 500 were listed, so entries like *Start here* in Bible Greek Definitions were missing).

### New in 0.6.25

- The phone's **app icon** has no dark border any more.

### New in 0.6.24

- A new **app icon**: the gold sword on blue scales, in a gold frame.

### New in 0.6.23

- The **Back** and **Forward** buttons at the top remember the **translation** as well as the verse.

### New in 0.6.22

- **Check for updates** now shows a **What is new** list for the update it finds.

### New in 0.6.21

- On the phone, the information about a Bible (name, version, language, file, what it contains) is one tap away: tap the **(i)** beside the Bible name in the reading options, or the **About this Bible** row at the top of the Bible list.

### New in 0.6.20

- **Word pop-up (phone):** the top line reads *word - from G3004, V-PAP-NSM*: the tapped words, the Strong's number they come from, and the morphology code. A word with no Strong's number shows only the word. When it does not fit beside the word, the “- from …” part goes onto a second line instead of being cut off.

### New in 0.6.16

- **Copy a word:** in a Bible, right-click (on the phone: hold a verse, then *More* or the tools sheet) and *Copy “word”* copies the word you selected, or else the word under the mouse. Several selected words are copied together.
- **Look up in other books:** in Library, Commentary and dictionary text, right-click a word (on the phone: hold it) for *Look up*, *Find* and *Copy*. A selected word comes first.
- **Long book names (phone):** when a book name is too long for the top bar, the Bible's name goes above it. *Options → Skin → Long book names* turns this off.
- **Bible list (computer):** the list of Bibles under a view's name scrolls when it is long, and closes as soon as the mouse leaves it.

### New in 0.6.15

- **Phone (the screen with the tab bar):** the Parallel button is gone from the top, so the book's full name and the Bible's name have the room. Parallel Bibles is under *Options → Layout* and under *More*.

### New in 0.6.14

- **Download and install an update:** when *Check for updates* finds a newer version, *Download and install* fetches the file for your system inside Timotheos, with a progress bar, checks it against the SHA-256 fingerprint GitHub lists for it, and hands it to the installer. On Windows the installer starts and Timotheos closes so it can be replaced. On Android, Android's own installer screen opens and you tap Install (the first time, Android asks you to allow Timotheos to install apps). On Linux the folder with the .deb opens. A file without a matching fingerprint is never installed. *Open the download page* is still there.
- **Phone:** the book name in the top strip is bigger and always whole (a long name goes onto two lines); the Bible's name gives way when there is no room.

### New in 0.6.13

- **Tap the icon:** a single tap on the Timotheos icon (the title bar, or the big one in *About*) shows the next of the seven icon colourings, round and round. Changing the skin brings back that skin's own icon.

### New in 0.6.12

- **Today's builds (0.6.130):** a new version number is released once a day, at **12 am Manila time**, and only on days with changes. Every fix made during the day is built at once with the same version number and a higher **build number** (for example *0.6.130 · build 812*), and *Check for updates* and the start-up card offer it right away, so you can update whenever you choose. *Include today's builds* in the *Check for updates* window is ticked by itself; untick it to get only the daily releases. *About* shows the build number of your copy. On Windows, installing a build of the same version may show the installer's choice to reinstall: choose to reinstall.

### New in 0.6.11

- **Check for updates:** *Help → Check for Updates…* (on the phone: *More → Help → Check for updates*, or the button in *About*) looks up the newest published release on GitHub and tells you if yours is older, with a button to its download page. It installs nothing by itself (since 0.6.28 it also looks quietly when Timotheos starts; see below).

### New in 0.6.10

- **Phone:** touch and hold anywhere on the screen to bring the bars back (the bottom dock or tab bar and the top buttons). Swipe up or down to send them away again. Holding a verse still opens that verse's tools.

### New in 0.6.9

- The Timotheos icon in the title bar and in *Help → About* now changes with your skin. There are seven colourings (green, red, pearl with gold, pearl with red, blue, pearl with green, and a glowing one for dark skins) and Timotheos picks the one that suits the skin you use. Skins you imported or made yourself get the icon nearest to their accent colour.
- A word's pop-up no longer shows the same dictionary twice (once for its Strong's number and again for the word).

### New in 0.6.8

- *File → Modules → Download…* fetches modules from inside Timotheos: Bibles from eBible.org, the Timotheos repository, and any repository you add. This is the only part of Timotheos that uses the internet.

### New in 0.6.7

- *File → Modules → Where to Get Them…* lists three sites with free theWord and e-Sword modules and explains how to import them. The same link is in the Commentary and Library panels while they are empty.

### New in 0.6.6

- Timotheos comes with one Bible, *Ang Malayang Biblia* (New Testament), put in on the first start when no Bible is there.
- *File → My Study → Back Up…* and *Restore My Study…* keep your notes, highlights, bookmarks, verse lists and reading plans as one file.
- Cross-references show as a small mark (†3) at the end of a verse; click the mark to list them.
- The panels reach the edges of the window. Drop-down lists follow the skin. In a narrow Library panel the topic list stays on the left, only narrower. Bible search gives its results the whole width of the panel.
- *Help → About → Copy problem report* puts the version, the device and the last errors on the clipboard, to paste when you report a problem.

### New in 0.6.5

- The file-type list of the Import dialog is a vertical list: one line each for theWord Bibles, theWord books, e-Sword Bibles, commentaries, dictionaries and so on, and All files.
- Every panel edge that has empty space beside it has a drag handle. Pull it out into the space (it snaps flush against the panel across the gap) or push it in.

### New in 0.6.4

- Each Bible view has the verse browser bar (book pill, step arrows, history) in its own header, right after the Bible drop-down. The Bible view's tab shows only its icon. The *Nav 1 · 2 · 3 · All* switch is gone.
- **Corner resize:** every Bible view has a handle on each of its four corners. Drag it to resize in both directions at once. The panels next to the edges (and the one across the corner) adjust, so nothing overlaps. Panels overlap only as floating windows.
- The *Bible Views* block (Side by side, One under another, Mark differences) is removed from the Panels menu. <kbd>Ctrl+H</kbd> and <kbd>Ctrl+J</kbd> still work.
- **Page Background Color** in a panel's palette menu now colours only the main text (verses, topic, results), not the panel's buttons and boxes.
- Greek that showed as strange Latin letters in some modules (for example Alford) is read as Greek.

### New in 0.6.3

- **Free dividers:** every line between two touching panels moves only those two panels. Make one panel taller or wider without changing the panels beside it. If a move would run into a third panel, that one is moved with it. Closing a panel lets its neighbours grow into the space.
- A panel's palette menu: *Background* is now **Page Background Color**; *Menu font* and *Label font* are gone. New colours: **Tab name**, **Headings & titles**, **Notes, hints & field labels**, **Verse numbers**.
- Turning the Topic list on or off puts it back to its default width. The Scripture verses in *About Timotheos* are larger. The blank space above verse 1 is gone.

### New in 0.6.2

- The 4 × 3 grid, Bible views as panels, Panels → Bible View, no Bibles drawer; the name menu of a view lists every Bible.
- Click anywhere in a verse to select it. **Copy Verse** is on each Bible view's icon bar. Back, Forward, View, Search and Print are no longer on the toolbar (<kbd>Alt+←</kbd>, <kbd>Alt+→</kbd>, <kbd>Ctrl+F</kbd>, <kbd>Ctrl+P</kbd> still work).
- Popups have A− / A+ (and Ctrl + mouse wheel). A panel's palette menu has *Menu font* and *Label font* colours and one *Default Colors* button. The Topic list can be dragged to the panel's edge.
- Every font list shows each font in its own face. The Compare panel is gone.

### New in 0.6.1

- **Bible names:** double-click the name in a view's caption to give that view its own name; hover or click it to choose another Bible. **☰** under the name opens that view's own settings.
- **Side icons** of a view: information, link, text size, text colour, verse background, highlighter and underline pens.
- The active verse is kept in the **centre** of every linked view (Options → Layout & toolbar → Centre the active verse switches it off).
- **Lookups** (a word, a Strong's number) now appear in the **Library** panel as a stack of dictionary cards; there is no separate Lookup panel.
- **Panel skins:** the paint-brush button in a panel's caption gives that panel its own colours. *Options → Reset panel skins* undoes them all.
- **One reference box** (e.g. *John 3:16*) replaces the book/chapter/verse boxes.
- **Options → Modules** lists every module: hide it, or delete its file (it goes to the Recycle Bin). The Modules panel is gone. The same page chooses the Old and New Testament Bibles for verse-link pop-ups.
- **Bible search** can look in all Bibles, the open ones, or Bibles you tick.
- The first start takes over your data from the old *Tanglaw Bible* folder.

### Reading aloud

- 🔊 in a Bible view's side bar reads the chapter from the selected verse, marking the verse being read, and goes on into the next chapter. Click again to stop.
- 🔊 on the Library bar reads the open topic.
- *View → Read Aloud: Voices…* chooses a voice for each language (a Bible or book is read in the voice of its language) and the speed. The voices are the ones Windows has; more can be added in Windows: Settings → Time & language → Speech.

### What to show

The **View** menu, and single keys while the Bible text has the focus. They change the **active view** (as its side bar does); highlighting, notes and commentary marks are for all views:

| Key | Shows or hides |
| --- | --- |
| <kbd>S</kbd> | Strong's numbers |
| <kbd>M</kbd> | Morphology codes |
| <kbd>F</kbd> | Footnotes |
| <kbd>H</kbd> | Headings |
| <kbd>J</kbd> | Words of Jesus in red |
| <kbd>I</kbd> | Added words in italics |
| <kbd>X</kbd> | Cross-reference marks at the end of the verses |
| <kbd>C</kbd> | Commentary marks ("c" beside verses that have a comment) |
| <kbd>U</kbd> | Your highlighting |
| <kbd>N</kbd> | Your notes under the verses |

The Bible text always flows in paragraphs. A new line or paragraph starts only where the Bible module puts one.

### Line spacing and alignment of one view

- **☰** under a view's name → *Line spacing*: **−** and **+** change the space between the lines of that view only; **Default** goes back to the spacing set in *Options → Fonts* (which is for all views).
- **☰** → *Align text*: left, centre, justified or right, for that view only.

### The Apocrypha

By default the Apocrypha sits between Malachi and Matthew, in the order and with the titles of the 1611 King James Bible:

- 1 Esdras
- 2 Esdras
- Tobit
- Judith
- The Rest of Esther
- Wisdom
- Ecclesiasticus
- Baruch
- Epistle of Jeremy
- Song of the Three Children
- Susanna
- Bel and the Dragon
- Prayer of Manasses
- 1 Maccabees
- 2 Maccabees

Books the 1611 KJV does not have follow in their own group. Use *Options → Modules → Order of Old Testament Books* to choose *Original KJV 1611*, *Deuterocanonical OT (Catholic)*, *Septuagint order (NETS)*, *Septuagint order (LXX Rahlfs)*, *Greek Orthodox*, or *As in the Bible* (the Bible's own order). Chapter 0 (such as *Sirach Prologue*) and lettered LXX verses (like `3 Kgdms 2:35a–o`) are supported automatically.


---

## Parallel Bibles

The **Parallel Bibles** panel shows up to **8 Bibles** verse by verse, from a **parallel set** you make. Open *View → Layout & Panels…* and drag *Parallel Bibles* onto an empty space (or onto the side of another panel, which then gives it half of its space).

- **The first time** it opens, it asks you to set up a set:

  1. What kind of Bibles you want to see, or a name for the set (optional). The buttons *Modern English*, *Old English*, *Tagalog*, *Original languages* and *Mixed languages* fill it in for you.
  2. Which Bibles (required, 2 to 8). Tick them; **▲ ▼** change the order (left to right).

- **Two or more saved sets:** each time the panel first opens, it asks which set to open. With one set, that set simply opens.
- The **★ set button** switches to another set, makes a new one, changes or deletes this one. **+ Bible** adds or removes Bibles.
- **★ Bible:** click a column title (or a Bible's name in *Stacked*) to make it the Bible the others are compared with. To add, remove or order the Bibles, use the **★ set button → Change this set…** (▲ ▼ and the tick boxes). If a Bible in the set was uninstalled or hidden, a compact notice bar lets you click **Remove from set** or **×** to dismiss it for the session.
- **The bar (0.6.128)** is one row: the ★ set, the **verse picker** (📜 book chapter:verse ▾, the same picker as in a Bible view), *Columns / Stacked*, *≠ Differences* and *Follow*. With Follow on, the picker moves the Bible views too; with Follow off, only this panel. In a narrow panel the words of Differences and Follow give way to their signs.
- **The icons beside the text (0.6.128)**, as in a Bible view: drag to scroll, word pop-ups (Ωא), text larger / smaller, font colour, font, headings, background of the current verse, highlighter, underline, and **text alignment** (left, centre, justified, right) and **line spacing**. They set the look of this panel only.
- **Columns** shows the Bibles side by side, a row per verse (scroll sideways when they do not fit). **Stacked** shows each verse with every Bible under it (the phone starts with this).
- **≠ Differences** marks the words that differ from the ★ Bible, and shows how many differ (in %). With two Bibles, both sides are marked. Any two Bibles can be compared; it is most useful between Bibles of the same language. While it is on, the text is shown plain (no formatting).
- **Follow** moves the panel with the main Bible view; switch it off to read on by itself (choose the place with the verse picker). Click a verse to make it the current verse.
- Rest the mouse on a tagged word: every word with the **same Strong's number** lights up in all the Bibles. **Ωא** turns the word pop-ups on (otherwise hold Shift). **A− / A+** or Ctrl + mouse wheel change the text size.
- **Right-click a verse** (0.6.126): the same menu as in a Bible view, for that Bible and verse: copy, Copy verses…, add to a verse list, bookmark, highlight (the verse, or the part you selected), my note, cross-references, commentaries, find and look up a word or Strong's number. Highlights show in the panel too.
- Verses are lined up **by their number**. A Bible that numbers verses differently (some LXX or Hebrew-based Bibles) may not line up; a missing verse shows *not in this Bible*.


---

## Text size

- **A− / A+** in the caption of each Bible view (only that view's text) and of the Commentary, Lookup, Library and search panels.
- <kbd>Ctrl</kbd> + **mouse wheel** over any of those panels: one notch makes its text one step bigger or smaller. Each panel keeps its own size.
- <kbd>Ctrl +</kbd> / <kbd>Ctrl −</kbd> change the text size of the active Bible view.
- *Options → Fonts* sets the fonts, line spacing, text width, and the size of menus and panel text. One view can have its own line spacing: **☰** → *Line spacing*.


---

## Copying verses

- <kbd>Ctrl+C</kbd> copies the current verse, or the text you selected.
- **Copy verses** window (<kbd>F9</kbd>, the copy icon on a Bible view's icon bar, or right-click a verse):

  - **Step 1**: the **From** and **To** buttons open a Book → Chapter → Verse picker. You can type the first letters of a book to find it.

    - The **mouse wheel** over a button, or <kbd>Page Up</kbd> / <kbd>Page Down</kbd>, moves that end one verse. Hold <kbd>Shift</kbd> to move a chapter at a time.
    - A range can cross chapters and books.
    - The verse count shows next to the range; **×** goes back to one verse.

  - **Step 2**: choose the Bible and the format. The preview on the right changes as you go.
  - Drag the window's bottom-right corner to resize it; the size is remembered.

- **Templates** (format *Custom…*):

  - `%r` range
  - `%t` Bible
  - `%b` book
  - `%c` chapter
  - `%v` verse
  - `%T` verse text
  - `%n` new line
 *Plain text only* drops italics and red letters. Your last format is used again next time and for <kbd>Ctrl+C</kbd>.
