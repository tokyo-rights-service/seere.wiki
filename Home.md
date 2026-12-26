# seere user guide

Use seere to inspect local CSV, TSV, delimited TXT and XLSX files, total a filtered column or compare two tables. The viewer opens source files read-only.

This guide uses the **English** interface in [Windows preview 0.1.5-preview.11](https://github.com/tokyo-rights-service/seere/releases/tag/v0.1.5-preview.11). The sample files keep their original Japanese column names. See [Installation](https://github.com/tokyo-rights-service/seere/wiki/Installation) to choose the x64 or ARM64 installer. Both installers are unsigned and require manual updates.

## Choose your language

seere follows your computer’s language by default. Click the settings gear at the top right, open **Language** and choose English, Japanese, Simplified Chinese or Korean. seere saves your preference. If you have tabs open, close them all or restart seere to apply the change. Select **System default** to follow your computer’s language again.

## Menus and windows

Press **F10** to open the menus. Use the arrow keys to choose a command, **Enter** to run it and **Esc** to close the menu. Press **Ctrl+Shift+P** to search for a command by name.

Use **Window → Open table in another window** (**Ctrl+Shift+N**) to try different filters on the same table side by side. Each window has its own tabs and selection. For **Data → Compare totals**, open both tables in the same window.

To close a background tab while keeping your current table in view, click the **×** next to that tab’s name. To close the active tab, press **Ctrl+W** or click the **×** at the far right of the tab bar.

The Windows preview remembers each window’s size, position, maximized state and [folder sidebar width](https://github.com/tokyo-rights-service/seere/wiki/Opening-files#choose-a-file-from-a-folder). When you restart seere, the main window returns to its saved position. Open a table in another window to reuse that window’s placement. Files and folders stay closed until you open them.

## Try a filtered total

1. Save [left.csv](https://github.com/tokyo-rights-service/seere/blob/main/examples/left.csv) using GitHub's **Download raw file** button. Drag the file into seere or use **File → Open files**. Choose UTF-8 if prompted.
2. Wait for all three rows to load. Under `数量` (units), the footer should show **Sum 9**. The `グループ` (group) column should still show `01`.
3. Select the `種別` (type) column. Choose **Equals**, enter `x` and press **Apply**. The two matching rows have quantities 2 and 3. The footer now shows **Sum 5**.
4. Select **Clear column filters** before [comparing both example files](https://github.com/tokyo-rights-service/seere/wiki/Comparing-tables).

## Find a task

- [Browse folders, open files in nisaba and correct import errors](https://github.com/tokyo-rights-service/seere/wiki/Opening-files)
- [Keep leading zeros, filter rows and inspect distinct values](https://github.com/tokyo-rights-service/seere/wiki/Working-with-columns)
- [Compare groups and trace a difference back to its rows](https://github.com/tokyo-rights-service/seere/wiki/Comparing-tables)
- [Copy a range or export all matches](https://github.com/tokyo-rights-service/seere/wiki/Copying-and-exporting)
- [Troubleshoot a result or a storage problem](https://github.com/tokyo-rights-service/seere/wiki/FAQ)

[Source repository](https://github.com/tokyo-rights-service/seere) · [Releases](https://github.com/tokyo-rights-service/seere/releases)
