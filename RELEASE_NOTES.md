# Release notes

## 5.1.0.1424

- **New: Try AppMaker.cmd.** Double-click it and choose one of the three Access databases. It needs no settings, and tells you when something from Microsoft is missing.
- **New: scripts for MySQL and Access.** The zip now has the Empty, HelpDesk and Sample1 databases as scripts for SQL Server, MySQL and Access.
- **Shorter instructions.** [INSTALL.md](INSTALL.md) has three steps: try it, add it to your own database, put it on a web server. [INSTALL_IIS.md](INSTALL_IIS.md) is now one page, for somebody who knows IIS.
- **Changed:** the three databases have plain titles, without "MS Access". Databases that you already use keep their titles.
- **Upgrading from an earlier 5.1 version:** the database needs no script. See *Upgrading* in [INSTALL.md](INSTALL.md#upgrading), or on a server in [INSTALL_IIS.md](INSTALL_IIS.md#upgrading).

File: `AppMaker_5.1.0.1424.zip` (40.7 MB)

SHA-256: `5B248357E47102D78BBC5320FE0473998D5B9855BCDF3178DA8C68EFE5F7AE3C`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1424.zip).Hash
```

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
