# Release notes

## 5.1.0.1710

If you come from a release before 5.1.0.1671, please also read the first notes of 5.1.0.1671, 5.1.0.1578 and 5.1.0.1513 below.

- **New: an upgrade can now replace the sample application too.** If you changed nothing in the catalogs of the Help Desk or the Northwind Sample, a second script brings in the ones of this release. Your Application data, users and groups stay. If you made changes of your own, leave that script out and nothing of yours is touched.
- **New: type dates the short way.** `1/2/27`, `jan 2 27` and `2027-01-02` all work, whatever way the field shows its dates: on edit screens, in lists, in filters and in the calendar window. The grey hint shows the short date of your region.
- **New: fields line up on edit screens.** Each page has four invisible columns, and the fields of different lines start under each other. Your screens need no changes.
- **New: Create SQL Script has more boxes.** The User Configuration, the System Configuration, and the groups, users and site can be ticked separately, so your catalogs can go from a test database to the live one without touching its users or data.
- **Changed: help messages.** A field with a fill code or a mask now shows its own help message when you point at it, not the name of the mask.
- **Changed: Cell Formats** has a clearer edit screen.
- **Changed: Run as User** is described as what it is: a tool for tests and for solving a problem, not a way to work.
- **Fixed: a date that does not exist** stays in the box with a message, so you can correct it.
- **Fixed: Run SQL Script** reads comments and quoted names with an apostrophe or a semicolon in them correctly. A script with a quote or a comment that is never closed is not run at all, and the message gives the line.
- **Fixed: scripts from Create SQL Script** leave out the blanks that the database adds to fill `char` and `nchar` columns.
- **Fixed (MySQL):** backslashes in the data are kept in the scripts.
- **Fixed: setup screens could keep an old sort order after an upgrade.** The upgrade now clears the filters, groups and sort orders that `system` used last. Those of other users stay.
- **Upgrading from an earlier 5.1 version:** make a backup first. Replace the `app` folder, and the `reports` folder too, if you use the reports. Then sign in as `system` and run the files for your kind of database from `databases\Upgrade`:

  | Database | 1. Always | 2. Only to replace the sample application |
  |---|---|---|
  | MS Access | `upgrade_access.sql` | `HelpDesk_user_config_access.sql` or `Sample1_user_config_access.sql` |
  | SQL Server | `upgrade_sqlserver.sql` | `HelpDesk_user_config_sqlserver.sql` or `Sample1_user_config_sqlserver.sql` |
  | MySQL | `upgrade_mysql.sql` | `HelpDesk_user_config_mysql.sql` or `Sample1_user_config_mysql.sql` |

  Then choose **Build Catalog Details** and sign out. The second script replaces every catalog, cell format, toolbar, event and report of your application, so leave it out if you made any of your own. Changes that you made to AppMaker's own setup screens are lost. A standard cell format that you deleted or renamed is added again. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

File: `AppMaker_5.1.0.1710.zip` (41.8 MB)

SHA-256: `48D46EF8C48238549CD6C9AA95D2C9F3C0DE699D4CB04FC5B85879F59006B16C`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1710.zip).Hash
```

## 5.1.0.1671

**Please read this first if you upgrade.** **Fixed:** the user **system** could open your application and change its records. That was a mistake in the web edition: `system` is only for setting up AppMaker, and now works on the setup screens only. If somebody did daily work as `system`, give them a user of their own before you upgrade. A person who also looks after the application keeps their own user, with **May Use System** ticked on the **Users** screen. To see the application as somebody else does, system can click the name at the top right and choose **Run as User**. If you come from a release before 5.1.0.1578, please also read the first notes of 5.1.0.1578 and 5.1.0.1513 in [RELEASE_NOTES.md](RELEASE_NOTES.md).

- **New: sensitive fields.** Tick **Sensitive** in a cell format, and lists, searches, prints and exports show only dots and the last three characters. In the edit screen, **Show** gives the value of one field, and the **Sensitive Values Log** keeps who looked at what. There are ready formats for a social insurance number and a bank account number.
- **New: lists that only find a record.** Two boxes of a generator: **No Print\Export** for the list, and **Only Grid Columns**, so that columns that are not shown cannot be searched, filtered or exported either. One open record can still be printed.
- **New: number formats with check boxes** in place of masks: **Thousands Separator**, **No Negatives** and **Blank Zero**. The upgrade turns your old masks into the boxes that say the same.
- **New: numbers are checked against their column.** A number that is too large, or has decimals in a whole-number column, is refused with a message that says why.
- **New: the calculator** is on every number field. Decimals stay exact from the screen to the database.
- **New: Record Heading.** A line under the title of an edit screen says which record it is, also on the screens opened from it.
- **New: Export Catalogs** can also save a script of the tables that the catalogs use, with their rows.
- **New: a toolbar Edit button can open a pick list** to choose the record.
- **New: the browser asks** before you leave a page with unsaved changes.
- **Changed: printing an open record** has only the fields of its edit screen, and the tabs follow each other without page breaks.
- **Changed: Min Rows** also works on screens opened from another screen. An older record that was already short can still be saved.
- **Changed: a display-only list** no longer offers Delete, and the delete question says when a delete can still be undone with Cancel.
- **Changed: the sample reports** leave a zero in a detail line blank. Totals still show it.
- **Fixed: a number typed with its thousands comma** was saved as 0 or blank in Firefox. Text that is not a number, such as `12x3`, is now refused.
- **Fixed: percent.** 6 typed in a list is 6%, as in the edit screen.
- **Fixed (MySQL):** records of tables with a `float` column can be changed and deleted again.
- **Fixed: Enforce Validation** refused every value of a new record when the pick list depends on another field.
- **Upgrading from an earlier 5.1 version:** make a backup first. Replace the `app` folder, and the `reports` folder too, if you use the reports. Then sign in as `system`, run the file for your kind of database from `databases\Upgrade`, and choose **Build Catalog Details**:

  | Database | File |
  |---|---|
  | MS Access | `upgrade_access.sql` |
  | SQL Server | `upgrade_sqlserver.sql` |
  | MySQL | `upgrade_mysql.sql` |

  Changes that you made to AppMaker's own setup screens are lost. A standard cell format that you deleted or renamed is added again. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

File: `AppMaker_5.1.0.1671.zip` (41.2 MB)

SHA-256: `C612E1F4E090C2799274484AABB532789F00E246E18062CB9823479CF7E4AEC3`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1671.zip).Hash
```

## 5.1.0.1578

**Please read this first if you upgrade.** Two or more check boxes of a catalog that have the **same cell format** are now one choice: ticking one clears the others. If you have check boxes that share a format and should stay independent, clear their **Cell Format**, or give each its own, before your users start. If you come from a release before 5.1.0.1513 and use SQL Server, please also read the first note of 5.1.0.1513 in [RELEASE_NOTES.md](RELEASE_NOTES.md).

- **New: one script upgrades your database**, from any earlier 5.1 release. It replaces AppMaker's own setup screens and adds the columns and standard cell formats that you do not have. Your data, catalogs, users and own cell formats stay as they are; only the new **Type Numeric** box is ticked on your number formats. You can run it again at any time.
- **New: groups of check boxes.** Check boxes that share a cell format are shown in a frame, as a list to choose one from. The Cell Formats screen uses it for the field type.
- **New: a Refresh button** above every list. It reads the list again and sorts changed rows into place. The page, sorts, filters and ticked rows stay.
- **New: Type Numeric** in the cell formats makes a field a number, also a calculated one.
- **New: the dictionary** also keeps **Enable If**, **Disable If** and **Must Input If Field Set**, and you can choose the **Defining Catalog** in the list.
- **Faster: Find in all columns, filters and searching in pick lists**, when the text matches many rows of a pick list. In our test with 10,600 contacts, a search went from 11 seconds to under 2 on MS Access, and from 19 seconds to half a second on SQL Server.
- **Fixed: sorting.** The second to fourth sort of a list now also go by the text that a pick list column shows, not by its code. On MS Access, sorting by some calculated columns no longer gives an error.
- **Fixed: Transaction Processing.** A screen that you keep as read-only is locked completely; before, its tabs, **Apply**, **Delete** and the toolbar could still change data. Two people who both work as `system` can no longer take over each other's screens.
- **Changed:** when somebody else has changed a record since you opened it, the message names the catalog and the record, and says what to do.
- **Upgrading from an earlier 5.1 version:** make a backup first. Replace the `app` folder, and the `reports` folder too, if you use the reports. Then sign in as `system`, run the file for your kind of database from `databases\Upgrade`, and choose **Build Catalog Details**:

  | Database | File |
  |---|---|
  | MS Access | `upgrade_access.sql` |
  | SQL Server | `upgrade_sqlserver.sql` |
  | MySQL | `upgrade_mysql.sql` |

  Changes that you made to AppMaker's own setup screens are lost. A standard cell format that you deleted or renamed is added again. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

File: `AppMaker_5.1.0.1578.zip` (41.0 MB)

SHA-256: `D43A02F0FFD2974B91F9CCE13CE04AFC68299E38E993B9E4B15B84F84D28ADE9`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1578.zip).Hash
```

## 5.1.0.1513

**Please read this first if you use SQL Server.** Screens with **Transaction Processing**, the Catalogs screens included, now need the database setting `READ_COMMITTED_SNAPSHOT`. It is off in a new SQL Server database. While it is off, AppMaker ignores the Transaction Processing check box: every save is final at once, and Cancel does not undo it. AppMaker never changes the setting. Ask your database administrator, because it applies to every program that uses the database. The manual has the command, under *Transaction processing*. MySQL and MS Access need no setting.

- **Fixed (SQL Server): lists no longer hang** while somebody has saved, but not yet committed, changes in an open Transaction Processing screen. This is why the setting is needed. A save or delete now waits for such a change to the same record, so it is never overwritten. When the database does not answer in time, the message says what may be the cause.
- **New: add a record from a pick list.** A pick catalog can have a **New** button that opens the edit screen of another catalog. The saved record's value goes into the field.
- **New: Must Input If Field Set.** A field can be required only while a condition is true.
- **New: a warning instead of a block.** When the message of a validation event starts with `WARN:`, the user is asked whether to continue.
- **New: more ways to type values.** Two new input masks fill a value on the left, up to the length of the field: `LFB` with blanks and `LFZ` with zeros. **Type Time Text** is for times that are kept as digits in a text field, such as `0830`.
- **Changed: the input mask `Y`** fills a number with blanks on the left, no longer with zeros. If you use it and want zeros, use `LFZ`.
- **Changed: the dictionary.** The **Defining Catalog** alone decides where an entry's settings come from, and **Override** is no longer used. An entry without a Defining Catalog gives its settings to the next new field with that name.
- **Changed: Build.** It ticks **Must Input** only for primary keys and for required columns without a default value. It no longer puts fields on a tab that has a sub catalog. It warns about an event command that uses a text field without quotes.
- **Changed: edit screens.** A box is wide enough for its **Show Characters**, and **Tab** goes to a field that was enabled by what you just typed.
- **Changed: check boxes that you cannot change** are grey in a list, and no longer react to a click.
- **Fixed: missing records.** Exports and lists could leave out records of tables with several key fields, or with hyphens or apostrophes in the key. A grouped list could leave out records when a group column held both empty text and no value.
- **Fixed: case-sensitive SQL Server databases.** Signing in, filters, searching in pick lists and groups ignore capital letters. Two users whose names differ only in capital letters are refused, on every database.
- **Fixed: fixed-length text columns** (`char`, `nchar`) no longer show the blanks that the database adds at the end.
- **Fixed: the script tool** accepts `GO` lines in a pasted script.
- **Upgrading from an earlier 5.1 version:** make a backup first. Replace the `reports` folder too, if you use the reports. Then run two scripts for your kind of database from `databases\Upgrade`:
  - `three_columns_…` adds the columns for the **New** button, Must Input If Field Set and Type Time Text. If you run it again, it reports an error for each column that is already there. Those errors do no harm.
  - `dictionary_owner_…` updates the Dictionary screen.

  AppMaker works without the scripts, but then without those three new features, and with the old Dictionary screen. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

## 5.1.0.1444

- **New: edit in the grid from cell to cell with the keyboard**, like a spreadsheet. **Enter** saves and goes one row down, **Shift+Enter** one row up, **Tab** and **Shift+Tab** to the next or previous cell, **Ctrl+Enter** saves and closes the cell, and **Esc** closes it without saving. The arrow keys go up and down in text and number cells.
- **New: pick lists work without a mouse.** The arrow and page keys move through the whole list, **Enter** or the space bar picks the row, **Tab** goes through the page buttons, and **Esc** closes the list and goes back to the field.
- **New: HTML text prints with its formatting.** In the PDF of an edit screen or a list, and in the preview row, you now also get tables, pictures placed in the text, numbered and check lists, quotes, code blocks, alignment and colors. The manual lists the few things that print more simply than on the screen.
- **Fixed: pasting a table into HTML text** keeps each heading in its own cell. Tables that are already saved are not changed.
- **Fixed: the preview of the Ticket Budget Report** keeps the paragraphs of the ticket text and the comments.
- **Upgrading from an earlier 5.1 version:** the database needs no script. Replace the `reports` folder too, if you use the reports. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

## 5.1.0.1441

- **HelpDesk comes with its starting data.** The lists of the HelpDesk database, such as statuses, priorities and activity rates, are filled in, in the Access database and in the three scripts. A rate's description must now be filled in. Databases that you already use are not changed.
- **Fixed: long ticket titles in the reports.** In the Activity Detail Report, a long title no longer pushes the preview off the page: the rest of it goes on its own lines, across the full width. The Ticket Budget Report no longer stops with an error when a ticket is longer than a page.
- **Fixed: a check box in a list** goes back when its change could not be saved, and a message says why.
- **Fixed: sorting, grouping and filtering** on a text field that picks from a numbered list, such as a contact's Manager, no longer gives an error.
- **Fixed (MS Access):** sorting on some pick columns, such as Pick Group, showed the column blank.
- **Changed: columns in pick lists** are no longer as wide as their longest text. They follow **Show Characters**, or **Grid Width** when **Override Grid Width** is ticked. Hold the mouse over a shortened text to read all of it.
- **Changed: sorting on long text.** A memo shown as ordinary text (**Type Text**) sorts correctly on every page. Other memo, HTML and picture fields can no longer be sorted.
- **Changed: the question before a delete** names what you are deleting, and looks the same in a list and in an edit window.
- **Changed:** the login page opens with the cursor in the **User** box, and the **Filter** window marks the field of the preview row.
- **Upgrading from an earlier 5.1 version:** the database needs no script. Replace the `reports` folder too, if you use the reports. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

## 5.1.0.1426

- **New: names for browsers.** When you approve a browser on the login page, you can give it a name, such as *Office PC*. **My Browsers** shows the names, and its **Name** button adds or changes one. This helps when all your computers show the same address.
- **Try AppMaker.cmd also checks for the Access database driver.** It lists the three things that AppMaker needs from Microsoft, says which are missing, and offers to open only those download pages. Microsoft Office is not needed: the free Microsoft 365 Access Runtime (64-bit) has the driver.
- **Changed:** when a database driver is missing, the password and setup code commands say so in plain words.
- **Upgrading from an earlier 5.1 version:** the database needs no script. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

## 5.1.0.1424

- **New: Try AppMaker.cmd.** Double-click it and choose one of the three Access databases. It needs no settings, and tells you when .NET is missing.
- **New: scripts for MySQL and Access.** The zip now has the Empty, HelpDesk and Sample1 databases as scripts for SQL Server, MySQL and Access.
- **Shorter instructions.** [INSTALL.md](INSTALL.md) has three steps: try it, add it to your own database, put it on a web server. [INSTALL_IIS.md](INSTALL_IIS.md) is now one page, for somebody who knows IIS.
- **Changed:** the three databases have plain titles, without "MS Access". Databases that you already use keep their titles.
- **Upgrading from an earlier 5.1 version:** the database needs no script. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

## 5.1.0.1420

- **Changed:** AppMaker makes its sign-in key (`whauth.key`) when it starts, no longer at the first sign-in. If it may not write in its `site` folder, the server's log says so.

## 5.1.0.1417

- **Fixed (SQL Server):** in an edit screen that uses transaction processing, a
  refused save could leave part of itself behind when it was the first save in the
  screen, or the first after **Apply**. It is now undone completely. MS Access and
  MySQL did not have this problem.
- **New:** the terms of use (`LICENSE.md`) are in the zip.

## 5.1.0.1410

The first release of the web edition.
