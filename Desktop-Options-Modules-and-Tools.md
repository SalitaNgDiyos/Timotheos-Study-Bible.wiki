# Desktop — Options, Modules, Shortcuts & Tools

## Skins and Options

![Timotheos Dark Ink Skin](https://raw.githubusercontent.com/wiki/SalitaNgDiyos/Timotheos-Study-Bible/images/shot-workspace-ink.webp)
*Dark Ink Splatter theme: full multi-panel study workspace with high-contrast dark surfaces.*

![Timotheos Light Paper Skin](https://raw.githubusercontent.com/wiki/SalitaNgDiyos/Timotheos-Study-Bible/images/shot-workspace-light.webp)
*Light Paper skin: bright, crisp daytime typography across all Bible, Library, Commentary, and Parallel panels.*

**Skin** on the toolbar switches between eight skins: Parchment, Office Blue, Sampaguita, Narra, Sepia, and the dark Slate, Midnight and Dusk. The title bar, menus and panel captions take the skin's colours.

### Importing a Firefox theme as a skin

If you use Firefox on this computer, Timotheos can copy the themes you installed there and offer them as skins. The theme gives the window frame, toolbar, pop-up and field colours, and its header picture.

  - Install the theme in Firefox first (from `addons.mozilla.org`), if you have not already.

  - In Timotheos click **Skin** on the toolbar and choose **Import themes from my Firefox…**. (The same button is in *Options → Appearance*, under the skin pictures.)

  - Timotheos looks in the Firefox profiles on this computer (Windows, Linux including Snap and Flatpak, and macOS) and copies every installed theme. A window tells you how many it found and their names.

  - Open the **Skin** menu again: the themes are under **My Firefox themes**. Click one to use it. In *Options* they show as skin pictures marked *Firefox*.

> 💡 **Good to know.** Firefox's own built-in themes (System, Light, Dark, Alpenglow) live inside Firefox and cannot be copied; only themes you added are found. The copies stay on this computer and keep their authors' terms. If Firefox has no installed themes, or no profile is found, the window says so and nothing changes. Run the import again after you install a new theme. This is for the computer version; the phone has no Firefox profile to copy from.

**Options** (`Ctrl+,`). Changes apply at once and are saved.

  - **Skin & colours**:
    

      - The background behind the Bible text (the skin's or your own colour).

      - A paper, linen or soft-edge texture.

      - Your own colours for the words of Jesus, verse numbers, Strong's numbers and the selected verse.

      - Coloured or plain panel captions.

    

  - **Fonts**:
    

      - Bible font, size, line spacing and text width.

      - Separate Greek and Hebrew fonts.

      - Menu font and size; panel text size.

      - Whether to use a Bible module's own font.

    

    Five fonts come with Timotheos and work on any computer: Gentium Plus, Literata, Source Serif 4, Inter and Noto Serif Hebrew. The fonts installed on your computer are listed too.

  - **Verse numbers**:
    

      - Where: in the text, or hidden.

      - Style: normal, raised, bold or in a circle.

      - Their size.

      - A large chapter number at verse 1.

      - **Old Testament quotes (`<FO>`)**: choose *Default* (small caps), *Block* (double line break before the quote, whole quote indented with first-line double indent), or *Inline* (no indents), plus independent **Bold** and **Italic** toggles.

    

  - **Layout & toolbar**:
    

      - Layouts and saved layouts (with optional auto-save when switching custom layouts).

      - Toolbar icons with or without words, compact spacing, status bar, rounded desktop window corners, and **Use native Linux window decorations** (automatically hides the duplicate in-app title).

      - **Book Module panels**: open unlimited standalone Book Module panels alongside Library; clicking or looking up a word, Strong’s number, or lemma automatically syncs every open Book Module panel as well as the Library lookup feed.

    

  - **Modules**:
    

      - Where the Apocrypha goes.

      - The Strong's and morphology dictionaries.

      - **Verse links (popups and previews)**: tick one or more Bibles for Old Testament, New Testament, and Deuterocanon / Apocrypha (showing only Bibles with Deuterocanon books) to preview hovered links in a parallel popup.

      - Working modules directory (change where imported, downloaded, and user modules are stored, or reset to default) and additional Module folders (add, remove, rescan).

    

### Modular Add-ons, Privacy & PC Config Sync

  - **Add-ons (Options → Add-ons):** Extend Timotheos with free community packs: zero-JS `.tmskin` themes/phone presets/icon packs, zero-JS `.tmfont` script font packs, `.tmx` extensions, and `.tmpkg` bundles. Install via **Install add-on…** or drag and drop directly onto the window.

  - **Internet & Privacy (offline by default):** All network activity (update checks, online module downloads, cloud sync) stays completely disabled until you explicitly enable Internet access in *Options → Internet & Privacy*.

  - **PC Config Sync (Options → Sync):** Synchronize panel layouts, skins, fonts, colours, and preferences across computers via Google Drive, Dropbox, or OneDrive without blocking the interface.

  - **Backup & Restore (Options → Backup & Restore):** Back up and restore your settings, study data, selected Bibles, My User Modules, and Add-ons locally or to cloud folders with live size estimates and one-click backup deletion.

  - **Crash Report Tracker (Help → About):** Records diagnostic reports locally to help troubleshoot issues; nothing is ever sent automatically.

## Modules Timotheos reads

### Download modules inside Timotheos

*File → Modules → Download…* lists modules you can fetch without leaving the program. Choose a **repository** at the top:

  - **Timotheos**: modules offered by the author of Timotheos.

  - **eBible.org**: Bibles in very many languages that their publishers allow to be shared. Type a language or a title to find one.

  - **Add a repository…**: paste the address of a catalog that another site publishes for Timotheos. *Remove this one* takes it out of the list again.

Click **Download** beside a module. Timotheos fetches it, imports it and says when it is in your library. In this window Timotheos uses the internet only when you ask. (The only other time is the look for a new version of Timotheos itself, see *Check for updates*.) Nothing about you or your study is sent.

**Making a catalog.** A catalog is a small text file (JSON) on a web site with an `https` address: `{ "name": "…", "about": "…", "modules": [ { "title": "…", "url": "https://…/module.ont", "language": "…", "kind": "Bible", "description": "…", "licence": "…", "size": 1234567 } ] }`. Only `title` and `url` are needed. List only modules you have the right to share.

### Where to get modules

*File → Modules → Where to Get Them…* opens this list with links you can click:

  - `wordmodules.com`: theWord modules (Bibles, commentaries, dictionaries, books, devotionals).

  - `biblesupport.com`: e-Sword modules (MySword .mybible files work too).

  - `ebible.org`: Bibles in very many languages. Download a translation as USFM (the `_usfm.zip` file) or USFX and import it as it is; Timotheos reads both. It has no theWord or e-Sword files.

  - Download the module to your computer. Do not run it and do not unzip it.

  - In Timotheos click **Import** (`Ctrl+I`) and choose the files, or drag them onto the window.

  - The report says what was imported. Bibles appear in the list of Bibles of each view, commentaries in the Commentary panel, dictionaries and books in the Library.

A module that comes as a program (`.exe`) cannot be imported. A site may ask for a free account. Timotheos is not connected with these sites.

| Program | Kind | Files |
| --- | --- | --- |
| theWord | Bibles | `.ont` `.ot` `.nt` |
| theWord | Commentaries, dictionaries, books, maps, devotionals | `.cmt.twm` `.dct.twm` `.gbk.twm` `.map.twm` `.dev.twm` |
| theWord | Cross-reference sets | `.xrefs.twm` |
| e-Sword | Bibles | `.bblx` `.bbli` |
| MySword | Bibles, commentaries, dictionaries, books, journals (read only) | `.bbl.mybible` `.cmt.mybible` `.dct.mybible` `.bok.mybible` `.jor.mybible` |
| e-Sword | Commentaries | `.cmtx` `.cmti` |
| e-Sword | Dictionaries and lexicons | `.dctx` `.dcti` `.lexx` `.lexi` |
| e-Sword | Topic notes, reference books, devotionals | `.topx` `.topi` `.refx` `.refi` `.devx` `.devi` |

theWord books written with **RichView** (many user-made commentaries and books) are shown with their formatting: bold and italic, colours, centred paragraphs, links, pictures and tables. They are read only.

**Encrypted or locked modules are not opened.** This covers theWord `.ontx`/`.otx`/`.ntx`, locked `.twm` modules and encrypted e-Sword modules. Their licences forbid getting around that protection, so Timotheos names them and skips them.

Not supported yet: e-Sword harmonies, graphics and notes files, and theWord reading-plan modules.

### Archives and compressed files

Modules often come packed. Timotheos opens these directly, so you do not need to unpack anything first:

  - **Archives:** `.zip`, `.twzip`, `.7z`, `.rar`, `.tar`, and tar files compressed with gzip, bzip2, xz or zstd (`.tar.gz` or `.tgz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`).

  - **One compressed file:** `.gz`, `.bz2`, `.xz`, `.zst` (for example `MyBible.bbl.mybible.gz`).

  - Timotheos looks at what is inside the file, not only at its name, so a file with the wrong ending still opens if it really is an archive.

  - Use *File → Modules → Import…* (`Ctrl+I`) and choose the archive (the file chooser has an *Archives and compressed files* line), or drag the archive onto the window.

  - Timotheos opens it, finds the theWord, e-Sword, MySword, USFM and USFX modules inside (an archive inside an archive is opened too, up to 3 levels), and imports them. The results window lists what was added and what was skipped, and why.

  - **Protected archives:** a box *Password needed* appears. Type the password and click **Open**. If it is wrong the box comes back (3 tries); **Skip this archive** leaves it out. The password is used once and is not saved.

  - **Archives in a modules folder:** an archive that you leave in one of your modules folders — or in any sub-folder inside it — is unpacked by itself a few seconds after Timotheos starts (and immediately when you add a folder or click *Rescan*), and a short message tells you how many modules it added. Sub-folders and links whose name or target starts with `-` or `.` are skipped. Clicking *Rescan* (or removing and re-adding the folder) re-unpacks any module archive whose unpacked file is missing, while failed unpacks are retried automatically. A protected archive is not opened this way: import it with *Import* to type its password.

  - Your archive is never changed or deleted: Timotheos copies the modules out of it.

**Study backup.** *File → My Study → Restore…* also accepts a backup that you compressed (for example `.zip` or `.gz`): it uses the `.json` backup inside.

> 💡 **Limits.** An archive may unpack to at most about 800 MB. Standard `.zip` and `.twzip` archives stream straight to disk with minimal memory so large dictionaries import cleanly; other formats (such as `.7z` or `.rar`) unpack in memory and can be slower when very large. RAR files are read only (Timotheos cannot make them). Archives that contain no module Timotheos can read are listed as *Not imported*.

### Rearranged Bibles (.order file)

iBiblia can rearrange the books, chapters and verses of a Bible and export it with a small companion file named like the module, ending in `.order`. Choose both files in *File > Import Modules* (or drop them on the window): Timotheos copies the order file next to the module and the Bible view then follows that order, including the book list and the previous/next chapter buttons. The verse numbers are not changed, only where they appear. Importing a newer module without its order file removes the old arrangement. Programs that do not know the file, such as theWord, simply show the normal order. Searches and links still go by the original reference, so they may not land on a moved verse.

### Importing documents (.txt .rtf .docx .odt)

Use *File → Modules → Import…* (`Ctrl+I`) or drag the file onto the window, exactly as for a module. When the file is a document, Timotheos asks what it should become:

  - **Library book.** The document is split into sections by its **headings** (Heading 1, Heading 2 … in Word or LibreOffice; in a `.txt` or `.rtf`, lines that look like titles: *Chapter 1*, an ALL-CAPS line, a `#` line, or a short bold or big line). Sections nest by heading level. A document with no headings becomes one section. **Bold, italic, underline, paragraphs, lists, tables and pictures** are kept. You find it in the Library under its name and can search it like any book. It is saved as a theWord book (`.gbk.twm`).

  - **Bible text.** For a Bible, or some books of one, typed in a document: a line with the book name (*Genesis*), chapter lines (*Chapter 2*, or *Genesis 2*), and verse numbers at the start of each verse (*3 And God said…*). Several verses in one paragraph work when the numbers count up (1, 2, 3). Lines like *John 3:16 For God so loved…* work too. If Timotheos finds no verses it tells you and nothing is added. It becomes a USFM Bible in the Bible list.

  - **Notes in My Study.** Each paragraph that starts with a verse reference (*John 3:16 …*, *Rom 8:28-30*) becomes your note on that verse, together with the paragraphs after it, up to the next reference. If the verse already has a note, the new text is added below it. Importing the same file twice adds nothing the second time.

Pick *Do the same for the other documents* in the window when you import several at once. *Skip this file* leaves a file out.

> 💡 **Limits.** Footnotes, headers, text boxes and tracked changes in Word files are not imported. In an `.rtf`, tables arrive as lines with tab spaces, not as a table (Word, `.odt` files keep their tables). Pictures that a browser cannot show (`.emf`, `.wmf`) are left out, and the result window says how many. Edit a book with pictures or tables carefully: the book editor saves text, lists and emphasis, and may drop tables and pictures of the section you edit. Importing the same title again makes a second copy, *Title (2)*, and never overwrites the first. This was tested on Linux with files from Word-compatible programs (LibreOffice, pandoc, python-docx), not with Microsoft Word itself.

### SWORD modules (CrossWire)

The SWORD Project (`crosswire.org/sword`) publishes hundreds of free Bibles. Timotheos reads **Bibles**, **commentaries**, **dictionaries and lexicons** (Strong's Greek and Hebrew too) and **general books**, compressed with zlib, bzip2 or xz.

  - On the CrossWire module page choose a Bible and download its **Raw ZIP** package (a `.zip` file). Do not choose the installer or the SWORD folder.

  - Use *File → Modules → Import…* (`Ctrl+I`) and choose the `.zip` (or drag it onto the window). Timotheos unpacks it into its own `SWORD` folder. You can import several packages at once.

  - A Bible appears in the Bible list, marked *SWORD*, with Strong's numbers, morphology, footnotes (f), cross-references (x) and the words of Jesus where the module has them. A commentary, dictionary or general book appears in the Library list, and the Commentary panel shows the commentaries for the verse you are reading. A Strong's dictionary is used by the word pop-up like any other Strong's dictionary.

  - **Locked modules** (those that need an unlock key from the publisher) are skipped, and the import window says so. Timotheos does not open them.

  - **Verse numbering.** Some Bibles number their verses differently from the King James Bible (for example the Vulgate or Luther Bible in the Psalms). Timotheos shows every verse under the module's own number. When the numbering differs, a note appears under the module list (*Options → Modules*) while that Bible is open, and a verse can then sit a number or two away from the same verse in a King James-numbered Bible when you compare them side by side. Timotheos does not move verses between numbering systems.

  - Very old modules with the LZSS compression are not read; the import window tells you.

> 💡 This was tested with test packages made for Timotheos and not yet with every module on the CrossWire list. If a Bible shows wrong text, send the problem report from *Help* and name the module.

### MySword modules

Modules from MySword (`mysword.info`) are read directly: Bibles (with Strong's numbers, footnotes and verse rules), commentaries, dictionaries (including Strong's dictionaries), books and journals. They are shown read-only; Timotheos never changes a `.mybible` file.

  - Open *Options → Modules* and click **Add folder…** (`Ctrl+O`), then choose the folder that holds your MySword files (for example `mysword/bibles`), or drag the files onto the window (File → Modules → Import…, `Ctrl+I`) to copy them in.

  - The modules appear in the Library and the Bible list. A MySword book shows its chapters in the book's own order and with its own styling (raised small verse numbers); entries the module marks as hidden are left out.

> 💡 MySword's dictionaries, books and journals have no published layout, so Timotheos finds their columns by name. If one of yours shows as unreadable, send the problem report from *Help*.

**Files without `.bbl` in the name.** A file called just `Something.mybible` is no longer taken for MySword's personal notes: Timotheos looks inside and reads it as a Bible, commentary, dictionary or book, on import and in a module folder. Imported, it is kept as `Something.bbl.mybible` (or `.cmt`, `.dct`, `.bok`). Only a real notes file is refused.

### Module properties

Open a module's properties with **ⓘ** on the Library bar, or with the small **ⓘ** that appears when you rest the mouse on a module in the **Bibles** or **Modules** panel.

  - **About**: the module's description shown as a formatted page. **Edit** lets you change it, with bold, italic, underline and lists. Timotheos saves it in the form the module's program reads: RTF for theWord and e-Sword 9/10, HTML for e-Sword 11.

  - **Details**: title, abbreviation, description, author, version, publisher and so on.

  - **All settings**: every other setting stored in the module. Settings that belong to the program that made the module are shown greyed out and are not changed.

  - **File & size**: where the file is and how big it is.
    

      - **Make smaller** compacts the file. This removes unused space; nothing in the module changes.

      - For theWord books you can also compress the text. Timotheos reads compressed books, but it has not yet been checked whether theWord reads books compressed by Timotheos, so test it in theWord first.

    

  - **Verse links** (theWord books, dictionaries and commentaries): see *Create verse links* below.

Before the first change, Timotheos keeps a copy of the original file next to it (`…timotheos-backup`). **Put the original file back** undoes all changes. Locked (encrypted) modules cannot be changed.

### Create verse links

A book, dictionary or commentary often mentions verses as plain text. *Module properties → Verse links* finds them and makes them links that open the verse, (`tw://bible…`), so the module also works in theWord. Links that are already in the module are never changed, except that the placeholder text **[vref]** is replaced by the real reference.

  - Open the module's properties (**ⓘ**) and choose **Verse links**.

  - Choose what to link:
    

      - **Tagalog book names** (Juan, Mga Awit, Roma …) are known as well as the English names and abbreviations (John, Jn, 1 Cor, I Cor, 1st John, Php …).

      - **References that follow** a book name: *Exo 4:14; 5:1, 8 and 9* become three links. A range such as *Rom 8:28-30* or *Gen 1:1-2:3* is one link.

      - **A bare 3:16** after a book name in the same paragraph. This is off at first because it can also catch times such as 10:30.

      - **[vref]** links show the real reference.

    

  - Choose the **link text**: as written (kept), or the standard way with English or Tagalog abbreviations.

  - Choose **where**: in the module itself (the original file is kept; *File & size → Put the original file back* undoes it) or in a new copy next to it called *… (verse links)*.

  - Click **Preview** to see how many links would be made and some examples; nothing changes. Then **Create the links**.

> 💡 Links are made in theWord modules (.twm) only, and not in modules whose text is compressed or holds pictures-and-text entries. A reference across two books is never one link (theWord does not allow it). Please test in theWord a module you changed; Timotheos has only been tested reading these links back.

**[vref] in a link.** If the text of a link shows **[vref]** (the AnalyticalConcordance module does), the link points to the right verse but the exporter never wrote the reference. Timotheos shows the real reference for it when it displays the entry, in every module, without changing the file. *Verse links* can also write the reference into the module itself. theWord shows the text exactly as it is in the file.

To remove an imported module, rest the mouse on it in the **Modules** panel and click **×**. The copy goes to the Recycle Bin. Modules read from your own folders are never deleted.

## Keyboard shortcuts

| Keys | Does |
| --- | --- |
| `←` `→` / `Ctrl+←` `Ctrl+→` | Previous / next chapter / book |
| `↑` `↓` | Previous / next verse |
| a number (`Shift`+number) | Go to that verse (chapter) |
| `Alt+←` `Alt+→`, `Backspace` | Back / forward |
| `Ctrl+G` | Go to a reference |
| `Ctrl+F` | Word Search (Bibles) |
| `Ctrl+Shift+F` | Bible Verse Search |
| `Ctrl+Alt+F` | Word Search (Books & Modules) |
| `Ctrl+C` / `F9` | Copy the current verse / Copy verses window |
| `Ctrl+L` | Add the current verse to the verse list |
| `Ctrl+Shift+1`…`0` / `Ctrl+1`…`0` | Set / go to a bookmark |
| `S M F H J I X C U N` | Show or hide Strong's, morphology, footnotes, headings, red letters, italics, cross-references, commentary marks, highlighting, notes |
| `Ctrl+H` / `Ctrl+J` | Bible views side by side / one under another |
| `L` / `Alt+I` | lemmas / intralinear view in the active view |
| `Ctrl +` `Ctrl −`, `Ctrl`+wheel | Text size |
| `F11` | Reading focus |
| `Ctrl+,` | Options |
| `Ctrl+I` / `Ctrl+O` | Import modules / add a module folder |
| `Ctrl+Shift+F5` | Rescan modules |
| `Ctrl+P` | Print the chapter |
| `Alt+F` `Alt+V` `Alt+H` | Open the File / View / Help menu |
| `F1` | This guide |
| `Esc` | Close menus, popups and windows |

## Tools

![Timotheos Present to Smart TV and Projector](https://raw.githubusercontent.com/wiki/SalitaNgDiyos/Timotheos-Study-Bible/images/shot-smart-tv.webp)
*Present to Smart TV / Projector: 6 built-in slide templates, custom background image picker, 1–3 verses per slide, text scaling, verse numbers, and TV Read Aloud — 100% offline over Wi-Fi.*

  - **Present to Smart TV / Projector**: broadcast the active Bible verse or Library book topic to any Smart TV or projector on the same Wi-Fi with zero TV app needed — choose from 6 templates or your own background image, 1–3 verses per slide, text size, verse numbers, and Read Aloud on TV speakers.

  - **Pictures** in commentaries, dictionaries and books (RTF and RichView) are shown in the text. Click one to open the **picture viewer**: the mouse wheel zooms, drag to move, ← → for the other pictures of the entry, `Esc` closes.

  - **Bible references in entries** (“John 3:16”, “1 Cor. 13:4-7”, e-Sword's “Php_1:17”) are links; rest the mouse on one to read the verse, click to go there.

  - **Your own marks in books**: select words in a commentary, dictionary or book topic and a small bar appears – highlight in a colour, bold, underline, or ⌫ to remove. The module is not changed; the marks are kept in your study data and come back whenever the topic is shown.

  - **Clipboard monitor** (computer only, *View → Clipboard Monitor*; the phone app no longer has it): while it is on, copy text with Bible references in any program (an e-mail, a web page) and a small window lists the references with their text. Click one to go there; *+ List* adds them all to your verse list; *to front* brings Timotheos forward when references are copied.

  - **Export topics** (the export button on the Library bar, or *File → My Study → Export Topics…*): the open topic or all topics of a module as a Word document (.docx), Rich Text (.rtf), a web page (.html) or plain text (.txt). Locked modules are never read, so they cannot be exported.

  - **Print** the open Library topic with the print button on the Library bar; `Ctrl+P` prints the Bible chapter.

## Where your things are kept

On Windows, all in `%APPDATA%\Timotheos` (paste that into the Explorer address bar). *Help → About Timotheos* shows the folder on any computer.

  - `modules\`: the modules you imported (*File → Modules → Show Imported Folder*).

  - `my-study-data.json`: your highlights, notes, bookmarks, verse lists and reading plans. A backup is kept for each of the last 7 days.

  - `My cross-references.xrefs.twm`: the cross-references you added, in theWord's format.

  - `settings.json`: options, skin, layout and folders.

> 💡 **Back up your study.** *File → My Study → Back Up…* saves your notes, highlights, bookmarks, verse lists and reading plans as one file. *File → My Study → Restore…* reads such a file, on this computer or another one, or on the phone: it can add to what is there or replace it, and it first sets a copy of what is there aside.

## About

Timotheos is an independent program. It is not made by, or affiliated with, the authors of theWord or e-Sword, and it contains none of their program files or modules. It reads module files that you already have.

The bundled fonts are under the SIL Open Font License.
