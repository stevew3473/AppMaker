# Release notes

## 5.1.0.1426

- **New: names for browsers.** When you approve a browser on the login page, you can give it a name, such as *Office PC*. **My Browsers** shows the names, and its **Name** button adds or changes one. This helps when all your computers show the same address.
- **Try AppMaker.cmd also checks for the Access database driver.** It lists the three things that AppMaker needs from Microsoft, says which are missing, and offers to open only those download pages. Microsoft Office is not needed: the free Microsoft 365 Access Runtime (64-bit) has the driver.
- **Changed:** when a database driver is missing, the password and setup code commands say so in plain words.
- **Upgrading from an earlier 5.1 version:** the database needs no script. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

File: `AppMaker_5.1.0.1426.zip` (40.7 MB)

SHA-256: `BCE43B2D907E22B0FDABA076D496F7C53C12CC9FD4E7889F48753D140CE73F25`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1426.zip).Hash
```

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
