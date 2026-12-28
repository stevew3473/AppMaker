# Release notes

## 5.1.0.1444

- **New: edit in the grid from cell to cell with the keyboard**, like a spreadsheet. **Enter** saves and goes one row down, **Shift+Enter** one row up, **Tab** and **Shift+Tab** to the next or previous cell, **Ctrl+Enter** saves and closes the cell, and **Esc** closes it without saving. The arrow keys go up and down in text and number cells.
- **New: pick lists work without a mouse.** The arrow and page keys move through the whole list, **Enter** or the space bar picks the row, **Tab** goes through the page buttons, and **Esc** closes the list and goes back to the field.
- **New: HTML text prints with its formatting.** In the PDF of an edit screen or a list, and in the preview row, you now also get tables, pictures placed in the text, numbered and check lists, quotes, code blocks, alignment and colors. The manual lists the few things that print more simply than on the screen.
- **Fixed: pasting a table into HTML text** keeps each heading in its own cell. Tables that are already saved are not changed.
- **Fixed: the preview of the Ticket Budget Report** keeps the paragraphs of the ticket text and the comments.
- **Upgrading from an earlier 5.1 version:** the database needs no script. Replace the `reports` folder too, if you use the reports. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

File: `AppMaker_5.1.0.1444.zip` (40.8 MB)

SHA-256: `C2A0431FBAFE25E8558362D57AA08667AFC33EAE8E1020024DD938FC9F1E5FD9`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1444.zip).Hash
```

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
