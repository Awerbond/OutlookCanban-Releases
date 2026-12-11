<p align="center"><img src="banner.png" alt="OutlookCanban" width="920"></p>

# OutlookCanban

[Русский](README.md) · **English**

Kanban boards and projects inside classic Outlook for Windows. Turn emails into tasks, add standalone cards, and manage work beside your inbox.

[![Latest release](https://img.shields.io/github/v/release/Awerbond/OutlookCanban-Releases?label=release)](https://github.com/Awerbond/OutlookCanban-Releases/releases/latest)
[![Windows x64](https://img.shields.io/badge/Windows-x64-0078d4)](#system-requirements)

**[Download OutlookCanban-Setup.exe](https://github.com/Awerbond/OutlookCanban-Releases/releases/latest/download/OutlookCanban-Setup.exe)** · [All releases](https://github.com/Awerbond/OutlookCanban-Releases/releases) · [Report an issue](https://github.com/Awerbond/OutlookCanban-Releases/issues)

[Requirements](#system-requirements) · [Installation](#installation) · [Quick start](#quick-start) · [Projects and boards](#projects-and-boards) · [Columns](#columns) · [Cards](#cards) · [Search](#search-and-filters) · [Settings](#settings) · [Export and import](#export-and-import) · [Backups](#backups) · [Updates](#updates) · [Troubleshooting](#troubleshooting)

> [!WARNING]
> Back up your Outlook data and any existing OutlookCanban boards before installing or updating. OutlookCanban is provided as is. The author disclaims liability for consequences of its use to the extent permitted by applicable law. See the [license](LICENSE.md).

![Kanban board with four columns, email cards, manual cards, colored tags, and attachment indicators](images/en/board.png)

The board and updated dialogs show version 0.6.4 with English demo data. The full Outlook view and some menu examples are from the previous version. The classic Outlook ribbon and folders follow the host Office language.

## New in 0.6.5

- Cards can be dragged into empty columns.
- Headings and buttons fit better on narrow panes. Compact cards enables the ☰ menu and hides column scrollbars.

## Features added in 0.6.4

- A workspace-wide card archive with search, filters, editing, batch restore, and batch deletion.
- Archive exchange in Excel and JSON, an adaptive toolbar, and a manual update check.

## Features added in 0.6.3

- Automatic workspace backups at Outlook startup with a configurable location and file limit.
- Field and column selection when exporting to Excel, plus a configurable double-click action for email cards.
- Updated dialog layouts, a destination menu on the ribbon, and an **About the add-in…** window.
- Overdue bars turn red, creation dates can be edited, and background checks repaint the board less often.

## System requirements

| Component | How to check and download |
| --- | --- |
| Windows 10 or 11, x64 | Check **Settings → System → About → System type**. [Windows 11 download](https://www.microsoft.com/software-download/windows11) · [Windows 10 download](https://www.microsoft.com/software-download/windows10) |
| Classic Outlook for Windows, 64-bit, version 16 or higher | Check **File → Office Account → About Outlook**. Outlook availability depends on your Office or Microsoft 365 license. [Download classic Outlook](https://support.microsoft.com/en-us/outlook/install-or-reinstall-classic-outlook-on-a-windows-pc) · [Install Office from your Microsoft account](https://support.microsoft.com/en-us/office/download-and-install-or-reinstall-microsoft-365-or-office-2024-on-a-pc-or-mac-4414eaaf-0478-48be-9c42-23adc4716658) |
| .NET Framework 4.8 or 4.8.1 | If prompted by setup, download the Microsoft runtime. Web and offline installers are available. [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) |

OutlookCanban has been tested with classic Outlook x64 build 14334.20468 using IMAP and a local PST. New Outlook, Outlook on the web, macOS, and 32-bit Outlook are outside the current support scope. The installer bundles the add-in and its graphics. Downloads and automatic updates require access to GitHub.

## Installation

1. Download **OutlookCanban-Setup.exe** from the release assets.
2. Close all Outlook windows and run the installer. Setup installs the add-in for your Windows user.
3. Open classic Outlook and switch to **Mail**. Select **Home → Kanban** (shown as **Главная → Канбан** in Russian).
4. The board opens on the right. Use the same ribbon button or the pane’s close button to hide it. Drag the divider to resize it.

The installer does not carry a Windows Authenticode signature. Compare the downloaded file with the SHA-256 in the release notes using `Get-FileHash .\OutlookCanban-Setup.exe -Algorithm SHA256` from its folder in PowerShell. The add-in uses a separate signature check for automatic updates.

![Classic Outlook with demo emails on the left, an open message in the center, and Kanban on the right](images/en/outlook.png)

## Quick start

1. Select one or more emails and choose **Home → Add to Kanban** (**Добавить в Канбан**) and select the destination project, board, and column from the menu.
2. Drag a card to **In progress**. The insertion line previews where the card will land. The same gesture reorders cards within a column.
3. Right-click a card and open **Card properties…** to add an emoji, tag, marker, or comment.
4. Double-click empty space in a column to create a standalone task.
5. Drag a finished task to **Done**. Moving a card changes its position on the board while the email stays in its Outlook folder.

Dragging selected emails from Outlook to a board column is available when the current Outlook window supports the drag format. Use the **Add to Kanban** ribbon menu if Outlook does not accept the gesture. The board keeps one card per email.

To send an email straight to a board, right-click it and select **Add to Kanban → project → board → column**. The destination board opens.

![Choosing a project, board, and column in the email context menu](images/en/mail-menu.png)

## Projects and boards

Open **Projects and boards…** above the board. Select a project on the left and one of its boards on the right.

- **New project** opens a form for the name, description, and optional emoji. Edit these in **Properties**. Deleting a project moves its boards to **No project**.
- **New board** lets you choose a name, project, and optional emoji. The default is **No project**. Boards carried over from earlier versions also appear there.
- In **Board properties**, change the name or emoji, move the board to a different project, or confirm its deletion.
- The selector above the pane switches the active board. Each board has its own columns, cards, and tag catalog. You can add a message to several boards once per board.

![Projects and boards management window](images/en/projects.png)

## Columns

The initial columns are **New**, **In progress**, **Waiting**, and **Done**. Customize their names, colors, and order.

| Control | Action |
| --- | --- |
| **Add column** | Enter a name for a new column. |
| Column heading | The count in parentheses shows the number of cards. When searching or filtering, it shows the visible and total counts. |
| Drag a heading | Reorder the columns. |
| Right-click a heading | Create a card in the column, collapse or expand it, rename it, change its color, move it left or right, or delete it. |
| Collapsed heading | Click the narrow heading to expand it. |
| **Delete column** | If the column contains cards, choose whether to move them to another column or remove them from the board. |
| Horizontal scrollbar | Scroll to columns that extend beyond the width of the pane. |

### Column properties

Right-click a column heading and select **Column properties…**. Use the **Column** tab to change the name, color, and card count. **Reset header** restores the default color and enables the count while keeping the name.

Use **New card appearance** to set default tags, emoji, background, and marker color for new cards. **Reset card appearance** clears the column template and field text settings. Select **Save** to apply the changes. **Apply to existing cards** also replaces their appearance and tags while preserving card content and comments.

![Column name, heading color, and card count settings](images/en/column.png)

<details>
<summary>New card template and column field text</summary>

![Default tags, emoji, marker, and background for new cards](images/en/column-defaults.png)

![Per-field color, weight, and visibility for the column](images/en/column-field-text.png)

</details>

## Cards

### Email cards and manual cards

| | Email card | Manual card |
| --- | --- | --- |
| **Create** | Use the ribbon or message context menu, or drag from the Outlook message list | Choose **Create card…**, open a column’s context menu, or double-click empty space in a column |
| **Fields** | Sender, subject, date or time, email preview, and paperclip if the message has an attachment | Task, subject, date and time, and multiline description |
| **Appearance** | Styled like the Outlook message list | Light gray by default, with the task and subject in bold. Change the background in settings. |
| **Double-click** | Open the original by default or choose card properties in settings | Open card properties |

When creating a card from the toolbar, choose a destination column. Opening the dialog from a column preselects it. The properties window identifies a standalone task as a **Manual card**. Fill in **Task** or **Subject** to save. Descriptions and comments support line breaks. Use **Cancel** to close.

![Manual card properties with subject, author, date, and description](images/en/card.png)

### Working with cards

| Action | Control |
| --- | --- |
| Move or reorder | Drag the card and follow the insertion line. |
| Edit properties | Right-click and choose **Card properties…**. |
| Remove a card | Choose **Remove from board** or press **Delete** while the card is focused. |
| Restore the last removed card | Select **Undo deletion** when it appears above the board. |
| Read comments | Hover over a card with comments or open its properties. |

When Outlook reports a move, the add-in updates the card’s link. When Outlook confirms deletion, including a move to **Deleted Items**, the add-in converts the card to a manual card or removes it, depending on your settings. Outlook may omit move notifications during synchronization, AutoArchive, and changes made by another client. If the original becomes unavailable, the add-in displays a message when you try to open it.

### Appearance and tags

![Appearance tab with emoji, marker color, and tag options](images/en/appearance.png)

- **Emoji** chooses a symbol. Select **No emoji** to remove it.
- **Marker color…** sets a separate visual marker. **Remove marker** clears it.
- **Card tags** lists the board’s shared tags. Check the tags to assign. Tags use contrasting text and display the full name when it fits.
- **Create tag** sets a name and color. **Edit tag** changes the tag on all cards that use it.
- **Delete tag from catalog** removes the tag from the board after confirmation. To remove it from one card, uncheck it in that card’s properties.
- **Save** applies the changes.

### Field text

Open **Field text** in column or card properties to set the color, weight, and visibility of sender, subject, date, preview, tags, and comment count. A checked box shows the field, an empty box hides it, and a square uses the default. A card can override the column settings.

![Field text and visibility settings for an individual card](images/en/field-text.png)

### Deadlines and creation dates

Open **Deadline** in card properties and enable the date picker. The deadline runs through the end of the selected day in local time. Days remaining appear on the left above the bar and the due date on the right. Each label has its own visibility setting. Choose a bar color on the same tab.

The bar is full with up to 24 hours left, 90% with up to two days left, then 10 percentage points lower per additional day. At 11 days or more the bar shows a small fill. At the deadline the bar turns red and the remaining time shows zero days.

The add-in records when new cards are created. View or edit the timestamp on the **Deadline** tab. Excel exports include creation dates and deadlines.

![Deadline and creation date settings](images/en/deadline.png)

### Moving or copying cards between boards

In the card menu, choose **Move to another board** or **Copy to another board**, then select a project, board, and column. A move keeps the creation timestamp. A copy gets a new timestamp. Tags are matched by name.

### Comments

![Comments tab showing a dated entry and comment actions](images/en/comments.png)

In the **Comments** tab, select **Add comment**, **Edit**, or **Delete**. Comments display their creation dates. The board shows a comment count and a hover preview. Open card properties to read the full list.

## Archive

Select **Archive** to the right of **Projects and boards…**. The table shows when cards were archived, their original project, board and column, contents, tags, and comments. Search, filter by project, board or card type, and select column headers to sort. Choose **Back to board** to return.

- Choose **Move to archive** in the card menu. Removing a card from the board also offers a choice between archiving and permanent deletion. Outlook retains the original email.
- Select one or more rows with Ctrl or Shift to restore or delete them. Restore returns the selected cards to one column. If a duplicate exists, the entire restore is cancelled. Select one row to edit it.
- **Export archive** exports all entries to Excel or JSON. **Import from JSON…** adds entries from an archive export and skips duplicates. A full workspace backup includes the archive.

![Archive table with filters and actions](images/en/archive.png)

## Compact layout

Enable **Settings → Display → Compact cards** to show the **☰** menu and hide column scrollbars. Mouse-wheel scrolling remains available. In regular mode toolbar buttons wrap onto additional rows. Card heights follow their contents. Compact cards show one preview line. Open card properties to read the full text.

![Compact board with command menu](images/en/compact.png)

## Search and filters

Search matches the subject, sender or task, tags, comments, and manual card descriptions. **Esc** clears text in the search box. **Reset** clears the query and filters.

![Filters for column, mailbox, marker color, date range, and tags](images/en/filters.png)

| Filter | Effect |
| --- | --- |
| **Column** | Show one or all columns. |
| **Mailbox** | Show email cards from the selected Outlook store. |
| **Color marker** | Show a specific marker color or cards without a marker. |
| **Email date** | Set either boundary of an inclusive date range. |
| **All selected tags** | Show cards with every checked tag. |

Choose **Apply** to combine the selected conditions or **Cancel** to close the dialog. The number next to **Filters** counts active conditions. Hidden cards stay on the board.

## Settings

Select **Settings…** just before **About the add-in…** on the board toolbar. Choose **General**, **Display**, or **Backup** in the sidebar. **About the add-in…** shows the installed version and links to the author, project, and releases.

![General settings and left-hand navigation](images/en/settings.png)

| Control | Effect |
| --- | --- |
| **Board width** | Set the pane width from 360 to 1600 pixels. You can also use Outlook’s pane divider. |
| **Compact cards** | Reduce card height. |
| **Install updates automatically** | Check for and install new releases. Enabled by default. |
| **Manual card background…** | Set the background of manual cards. |
| **Optional card fields** | Show or hide date and time, preview, paperclip, emoji, marker, tags, and comment count and tooltip. |
| **Save to JSON…** and **Load from JSON…** | Export and restore board data. |
| **When an email is deleted** | Choose to convert the card to a manual card or remove it from every board when Outlook confirms deletion. |
| **Language (after restart)** | Choose System language, Russian, or English. Automatic mode uses English for an English system language and Russian otherwise. Restart Outlook after changing it. Saved names stay as entered. |
| **Double-click an email card** | Opens the original email or card properties. If set to card properties, choose **Open email** in the card menu. Enter opens the original email for an email card and properties for a manual card. |
| **Restore defaults** | Reset add-in settings. |
| **Apply** and **Cancel** | Save or discard settings changes. Restoring from JSON requires separate confirmation. |

![About the add-in dialog](images/en/about.png)

## Export and import

- Use **Export** next to **Projects and boards…** for the current board, or use it in the column header’s context menu for one column. Choose **To Excel…** or **To JSON…**.
- When exporting a board to Excel, choose which columns to include. Each selected column gets a worksheet. When exporting one column, choose which card fields to include. All choices are selected by default. The export includes cards hidden by search or filters. The suggested file name includes project, board, selected column if applicable, and the local timestamp. Example — `Project_Board_Column_20261129_200000.xlsx`.
- **Import from JSON…** on the board toolbar replaces the board’s columns, cards, and tag catalog after confirmation. Create a separate board first if you want a separate register.
- **Import from JSON…** in a column header’s menu appends cards to that column. It keeps the column’s settings and existing cards. A manual card already in another column is copied once into the destination column.

![Selecting card fields for Excel export](images/en/excel.png)

The import progress bar shows how many message links have been checked. OutlookCanban updates links to matching emails. Missing or ambiguous matches become manual cards.

Use an OutlookCanban export or a simple UTF‑8 JSON file. For a column, use `{"cards":[{"task":"Review document","description":"File: example.pdf"}]}`. For a board, use `{"columns":[{"name":"To review","cards":[{"task":"Review document"}]}]}`. Each card needs a **Task** (`task`) or **Subject** (`subject`).

> [!IMPORTANT]
> For powers of attorney and other confidential documents, use local AI where possible. Verify that it processes the files on your computer and sends no documents, extracted data, or prompts to external services.

[Copy-ready prompts for column and board imports](JSON-import-prompts.en.txt)

## Backups

1. Select **Settings… → Backup → Save to JSON…**.
2. Choose a file location. The backup includes all projects, boards, cards, and shared settings.
3. To restore, select **Load from JSON…**, choose the file, and confirm replacement.

For automatic backups, select **Save a backup when Outlook starts**. Each startup creates a timestamped JSON file. The default folder is **Documents → OutlookCanban**. Use **Choose folder…** to change it. To limit disk usage, select **Keep at most**, enter a file count, and click **Apply**. The oldest automatic copies are removed after the new backup has been saved. Manual exports are outside this limit.

![Automatic backup and retention settings](images/en/backup.png)

Board data lives in `%LOCALAPPDATA%\OutlookCanban\board.json`. The previous saved state is stored in `board.json.bak`. A JSON backup can include email subjects, sender names, previews, descriptions, and comments. Keep it in a location with appropriate access. Outlook keeps the original emails and attachments. Manual cards transfer with the backup. Email cards can open the original on another computer only if Outlook can resolve the stored reference.

## Updates

Keep a separate JSON backup when upgrading from 0.5.5. Changes to the project and board structure are saved in a format that requires OutlookCanban 0.6.0 or later.

- With automatic updates enabled, OutlookCanban checks [GitHub Releases](https://github.com/Awerbond/OutlookCanban-Releases/releases/latest) when Outlook starts. It downloads the installer and verifies the release signature, size, and SHA-256.
- Installation starts after you close Outlook normally. Wait for it to finish, then reopen Outlook. Turn off automatic updates and click **Apply** to cancel a pending update before installation starts.
- To check now, go to **Settings… → Backup → Check for updates**. If a new release is available, confirm the download and installation. OutlookCanban verifies the installer and closes Outlook before installing.
- To update manually, close Outlook and run the [latest installer](https://github.com/Awerbond/OutlookCanban-Releases/releases/latest/download/OutlookCanban-Setup.exe). Setup preserves your board.
- Upgrading from 0.5.0 or earlier requires a manual install the first time.

## Uninstall

Close Outlook and open **Windows Settings → Apps → Installed apps**. Find **OutlookCanban** and select **Uninstall**. The board and backup stay on disk by default. The wizard offers a separate confirmation for deleting them. Emails remain in Outlook.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Ribbon button is missing** | Open **Mail** in classic Outlook x64. Check **File → Options → Add-ins → Manage COM Add-ins → Go**. If Outlook disabled the add-in, check **Disabled Items** and restart Outlook. |
| **Setup says Outlook is open** | Close Outlook and any separate message windows. Wait for the process to exit and rerun setup. |
| **Setup requires .NET Framework** | Install the **Runtime** and rerun setup. [Microsoft .NET downloads](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) |
| **Email drag and drop does not work** | Select the email and choose **Add to Kanban** and select the destination column. |
| **Cards are missing** | Check the search query, filters, and collapsed columns. **Reset** clears the search and filters. |
| **The original email does not open** | Check access to its Outlook folder, mailbox, or archive. Card properties still open from the context menu. |
| **An update did not install** | Check access to GitHub and the automatic update setting, and close Outlook normally. If necessary, [download the latest installer](https://github.com/Awerbond/OutlookCanban-Releases/releases/latest). |

When reporting an issue, include your OutlookCanban version, Outlook version and bitness, Windows version, steps to reproduce, and the error message. Use sample data in any screenshots. [Report an issue](https://github.com/Awerbond/OutlookCanban-Releases/issues)

## License

OutlookCanban binaries are distributed under the [PolyForm Strict License 1.0.0](LICENSE.md). The license permits free use for its stated purposes, including personal noncommercial use. It grants no right to modify or redistribute the program. Share the [official release link](https://github.com/Awerbond/OutlookCanban-Releases/releases/latest).

## Credits

The bundled [Twemoji](https://github.com/jdecked/twemoji) graphics have their own [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). Attribution is included in the installer.
