# Release notes

## 5.1.0.1417

- **Fixed (SQL Server):** in an edit screen that uses transaction processing, a
  refused save could leave part of itself behind when it was the first save in the
  screen, or the first after **Apply**. It is now undone completely. MS Access and
  MySQL did not have this problem.
- **New:** the terms of use (`LICENSE.md`) are in the zip.
- **New installation:** follow [INSTALL_SINGLE_USER.md](INSTALL_SINGLE_USER.md) or
  [INSTALL_IIS.md](INSTALL_IIS.md).
- **Upgrading from 5.1.0.1410:** the database needs no script. Follow the upgrade
  part of the same instructions.
- **Coming from the Windows program?** Section 22 of the
  [manual](AppMaker_Web_Manual.md#22-differences-from-the-old-windows-program)
  lists what is different or missing in the web edition.

File: `AppMaker_5.1.0.1417.zip` (37.5 MB)

SHA-256: `C5EDE7E207AC33FD8A0F24660E33BB7E9E190F2C65AAB6702A8F54081A9C217D`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1417.zip).Hash
```

## 5.1.0.1410

The first release of the web edition.
